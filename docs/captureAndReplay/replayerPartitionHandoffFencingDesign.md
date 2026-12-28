# Partition Handoff Fencing

Status: draft. Extends
[Replayer Processing and Commit Architecture](replayerProcessingAndCommitArchitecture.md) §9.2 and
[Kafka Source and Intake LLD](replayerKafkaSourceAndIntakeLowLevelDesign.md) §5, §15.

**In brief:** when a Kafka partition moves from one replayer process to another, the old owner may
still have requests in flight to the target after the new owner starts replaying, so the target
can apply an old request after newer ones. Proposal: decide at handoff time whether the old owner
provably finished (**clean**) or not (**dirty**); after a clean handoff the successor starts
immediately, after a dirty or lost one it waits out the old owner's longest possible in-flight
request; a write lease stops a process that hasn't noticed it lost ownership; the one race that
remains is alerted when the zombie survives to report it.

## Problem

The replayer scales out as a Kafka consumer group: each process owns some partitions of the
capture topic and replays their recorded requests against the target cluster. Users who need
related requests replayed in order — for example, successive updates to the same document — route
them to the same partition at capture time, so that one owner replays them sequentially.

Partition ownership moves: scale-out, scale-in, rolling restarts, process failure. The defect
window is the move itself:

1. Process A owns partition P and has fully written request U3 to a target socket. No response
   yet — U3's bytes may be in a socket buffer, in the target's kernel, or already executing.
2. P is reassigned to process B. B resumes from P's last committed offset and replays U4, U5, …
3. The target executes U3 *after* U5. For a document-update stream, the oldest update now wins.

```mermaid
sequenceDiagram
    participant A as Process A - old owner of P
    participant K as Kafka
    participant B as Process B - new owner of P
    participant T as Target

    A->>T: U3 - fully written, response pending
    Note over A,K: A stalls or is partitioned - its session expires
    K->>B: P reassigned - resume at last committed offset
    B->>T: U4
    B->>T: U5
    Note over T: U3 executes last - the oldest update wins
```

Once a request's bytes are handed to the TCP stack they cannot be recalled, and closing the
socket does not stop the target from executing a request it has already received in full. The
only levers are therefore: don't let B start until A's in-flight requests have provably finished;
or make sure A has nothing in flight when B starts; plus detection for whatever cannot be
guaranteed.

How ownership moves matters:

- **Graceful revocation.** Kafka tells A first: its `onPartitionsRevoked` callback runs, and P
  cannot be assigned to anyone else until that callback returns and A rejoins the group. A can
  drain or cancel its in-flight work inside the callback. This is the easy case.
- **Lost.** A connection to Kafka has been compromised. The broker expires A's session and
  reassigns P without A's participation. If A is still alive, it may not learn it lost P for a
  long time, and meanwhile it keeps replaying records it had already fetched. This "zombie" is
  the hard case.

Kafka's own fencing protects only *offset commits*: the broker validates the member's group
membership on every commit, so a zombie's commits are rejected. It says nothing about the
zombie's HTTP requests to the target, which is where the reordering happens.

## Already in place

- **Graceful path, partial.** `onPartitionsRevoked` immediately cancels every request not yet
  fully written to the target. Fully-written requests may finish during a short fixed grace
  interval (default 1 s, configurable). But the callback returns when the interval expires whether
  or not the responses arrived, and nothing records whether the drain finished — so a successor
  cannot distinguish a complete handoff from an incomplete one.
- **Commit fencing.** Each ownership span of a partition on a process is a local **generation**
  (distinct from Kafka's group-wide generation). A retired generation's staged commit state is
  discarded, never inherited, and the broker rejects commits from a fenced member. Commits are
  fenced; target writes are not.
- **Same-process pause only.** When a partition comes back to the *same* process, the new
  generation waits for the old generation's cleanup to finish before reading. No such gate exists
  when the partition moves to a different process.
- **Quiet-window assignor.** The replayer's custom partition assignor defers voluntary partition
  movement until group membership is stable, so handoffs — and the costs below — are rare.

Today's graceful handoff, end to end:

```mermaid
flowchart LR
    R["revocation begins:<br/>cancel all work not<br/>fully written to target"]
    G["grace interval (1 s):<br/>fully-sent requests<br/>may finish"]
    D["deadline: callback returns<br/>drained or not —<br/>nothing recorded"]
    S["successor starts immediately,<br/>cannot tell a complete handoff<br/>from an incomplete one"]
    R --> G --> D --> S
```

The gaps: handoff completeness is never classified or recorded, nothing gates a different
process's first target write, and the lost path has no guard at all.

## Proposal

Five pieces. All time quantities are durations measured on a local monotonic clock; margins must
absorb clock-*rate* differences between hosts, but no absolute cross-host clock comparison is
needed. One bound is used throughout: **T_inflight**, the longest a fully-sent request can take to
finish at the target, sized from the replayer's existing `--target-response-timeout` option. That
option is a response-*inactivity* timeout (reset by every byte received), not a cap on a
request's total lifetime, and no client-side timeout can force the target to finish — so
T_inflight is an *assumption*: it holds only if the target completes or abandons work within that
budget after a disconnect or quiet period (see Non-goals and item 7 of Low-level changes).

1. **Classify each graceful handoff clean or dirty.** During the existing grace interval, track
   the fully-sent requests of the revoked generation. If every one receives its response before
   the deadline, the handoff is **clean** — and because the partition cannot be reassigned until
   the callback returns, the successor needs no further delay: nothing is left in flight to race
   with. If the deadline passes with any request unanswered, or any connection closes without a
   response (the target may still execute a request it received before the close), the handoff is
   **dirty**.
2. **Record the result where the successor can read it.** The commit authority — the single
   component that issues a partition's offset commits, which already attach metadata — writes a
   clean marker as the final act of a successful drain, before the callback returns. The marker
   is metadata attached to the predecessor's final offset commit for the partition — the commit
   covering the work that completed during the drain. If the drain completed no new work
   (everything was already committed), the predecessor re-commits the partition's current offset
   solely to carry the marker. Every successor, clean or not,
   writes a **claim commit** (same offset, metadata naming its own generation) and may begin
   target writes only after that claim is *acknowledged* — so one handoff's clean marker cannot
   outlive the handoff it certified, even if a successor crashes right after taking over.
3. **Quarantine after dirty or lost handoffs.** A successor assigned a partition without a clean
   marker waits `N` after assignment (`onPartitionsAssigned`) before its first target write for
   that partition. `N` is derived from `L` (item 4's lease length) and `T_inflight`:
   `N ≥ L + T_inflight + margin`.
4. **Write lease on the owner (the zombie guard).** Before each target write, the owner compares
   the current monotonic time against its newest proof of group membership; if the gap exceeds
   `L`, it refuses the write and closes its target connections. The comparison is an in-memory
   clock read on the event loop, placed immediately before the channel write-and-flush — no I/O
   of its own — so the only unchecked gap is between that comparison and the socket write itself.
   Enforcement needs no stop signal: writing, not stopping, is what requires evidence, and the
   evidence ages out on its own. Every byte to the target passes this one gate, so retries and
   timer-driven work cannot bypass it, and a process that never hears it was fenced still stops
   within `L` of its last ack. A request cut off mid-body is safe to abandon — the target cannot
   execute an incompletely framed request; only a completed final flush is dangerous, and that is
   what the gate guards.

   The proof must be coordinator-validated: an **acknowledged offset commit**. The broker checks
   the member's group membership and generation on every commit request — though not partition
   ownership — so an ack proves exactly one thing: this process was in the group's current
   generation when the broker processed the commit. That member-level proof suffices because a
   partition can leave an owner in only two ways, and each is covered by a different mechanism:
   *with* the owner's participation, via its own `onPartitionsRevoked`, which runs on the same
   thread and itself drains or cancels that partition's work — leaving nothing for the lease to
   bless; or *without* it, which requires the group's generation to advance past the owner, after
   which every commit (keepalive or real) is rejected, no ack arrives, and the lease expires for
   all partitions at once. An acked commit while holding P therefore means either P is still ours,
   or P's departure already ran through our own callback. The one window left open — a rebalance
   completing just after the last ack — is exactly what `L` bounds and the successor's `N`
   outwaits.

   Ordinary commits supply proof as a side effect; an owner with nothing to commit issues a
   keepalive — re-committing one currently-owned partition's offset; which partition does not
   matter, since validation is member-level — at a cadence comfortably shorter than `L`. A
   successful `poll()` is **not** proof: under the classic consumer protocol, fetching records
   never validates membership, so a zombie partitioned from the coordinator keeps polling
   cleanly.

   The gate is process-wide and purely time-based, never sticky: every write attempt re-checks,
   so all writes resume the moment any commit is acknowledged. The fail-safe direction does have
   a liveness cost — commits and heartbeats travel separate paths, so a commit-only degradation
   leaves the member holding its partitions (heartbeats healthy, no rebalance coming) while the
   expired lease refuses every write. To keep that limbo from lasting forever, a lease expired
   well past `L` escalates: the process exits fatally, converting the stall into an ordinary lost
   handoff that the quarantine machinery already covers.

   Why the sizing works — worked timeline for the lost case:
   - `t0` = zombie's last acknowledged commit (its last valid proof of membership).
   - Reassignment may happen as early as ~`t0`: session timeout and rebalance time are treated as
     extra safety the sizing does not rely on, because reassignment can follow the last
     acknowledged commit almost immediately (e.g., the client itself leaves the group when
     `max.poll.interval.ms` expires).
   - The successor's quarantine — item 3's wait, of duration `N` — starts at assignment, so its
     first write is at ≥ `t0 + N`.
   - The zombie initiates no write after `t0 + L`, so its last write lands by
     `t0 + L + T_inflight`.
   - `N ≥ L + T_inflight + margin` therefore puts every successor write after the zombie's last
     possible landing. `margin` must absorb clock-rate skew and the ack's one-way network delay
     (the owner measures `L` from ack receipt, slightly after the broker validated it).

   The client-internal assumptions here (fetch-path membership, LeaveGroup timing) should be
   verified against kafka-clients 4.2.0 before implementation.
5. **Alert on the race that remains.** The lease has a check-then-act hole: an owner validates
   its lease, stalls (GC pause, SIGSTOP) in the gap before the syscall for longer than the
   successor's quarantine, and the write escapes when it resumes. That cannot be prevented
   client-side. A surviving zombie discovers the fence at its next coordinator contact (heartbeat
   error, rejected commit, `onPartitionsLost`), knows which requests it flushed after its last
   proof of membership, and alerts with the partition, local generation, and offset range for
   manual reconciliation. A zombie that crashes after its late flush never reports, and nothing
   on the successor side can observe the write; that narrow case is accepted, detectable only by
   target-side means (see Non-goals).

The proposal's two paths, side by side — graceful (items 1–2):

```mermaid
flowchart LR
    R["revocation begins:<br/>cancel unsent work"]
    G["grace: track every<br/>fully-sent request"]
    C{"all responses in<br/>before the deadline?"}
    CM["CLEAN marker on the<br/>final commit;<br/>callback returns"]
    DM["no marker (DIRTY);<br/>callback returns"]
    CC["successor stages its claim commit<br/>(same offset, own ownerToken, dirty)<br/>and awaits the ACK"]
    S1["readable: first write<br/>immediately — no wait"]
    S2["readable only after N:<br/>first write at assignment + N"]
    R --> G --> C
    C -- yes --> CM --> CC
    C -- "no, or a connection<br/>closed response-less" --> DM --> CC
    CC -- "clean marker<br/>was found" --> S1
    CC -- "no clean marker" --> S2
```

and lost (items 3–5), as a timeline:

```mermaid
flowchart LR
    T0["t0: zombie's last<br/>acknowledged commit"]
    RA["reassignment may follow<br/>almost immediately (~t0)"]
    CC["successor's claim commit ACKed<br/>(overwrites any stale marker);<br/>no clean marker, so quarantine runs"]
    Z["zombie's write gate refuses<br/>every write after t0 + L"]
    LW["zombie's last write lands<br/>by t0 + L + T_inflight"]
    N["successor's first write at<br/>≥ t0 + N, with<br/>N ≥ L + T_inflight + margin"]
    T0 --> RA --> CC --> Z --> LW --> N
```

**Resulting guarantee:** with item 4's sizing and the T_inflight assumption, every successor
write comes after the predecessor's last possible landing — on the clean, dirty, and lost paths
alike. The residual stall race of item 5 is alerted whenever the zombie survives to report it;
only a zombie that crashes after its escaped write goes unreported.

## Low-level changes

All paths are under `TrafficCapture/trafficReplayer/src/main/java/org/opensearch/migrations/replay/`.

**Lease state (new, small).** A `MembershipLease` object holding a `volatile long
lastProofNanos` (monotonic). `KafkaSourceOwner` writes it whenever a commit operation resolves
**acknowledged**; Netty event loops only read it. One instance per process, created in
`TrafficReplayerTopLevel` and handed to both the Kafka source and the connection layer. It starts
**expired**: a fresh process may not write to the target until its first acknowledged commit.

1. **Write gate** — `datahandlers/NettyPacketToHttpConsumer`, whose `writeAndFlush` (~line 784)
   is the single network-write site for target request bytes (it is the only production
   `TargetChannelPort`; retries and timer-paced packets re-enter it). Immediately before each
   write-and-flush: if `now − lastProofNanos > L`, fail the write locally with a new
   `LeaseExpiredException` — it must subclass `IOException`, because the existing transport-failure
   path (`settleTransportFailure`, ~line 819) closes the connection only for
   `IOException`/`ReadTimeoutException` and treats anything else as fatal. The failed attempt
   follows the normal retry path; retries re-enter the gate, so no bytes escape while fenced
   (each fenced retry does open and strand a fresh connection). A gate refusal must not consume
   the request's retry budget: fenced attempts park and requeue until the lease refreshes, so a
   commit-path stall cannot convert into spurious permanent request failures. Connection closing
   is thereby
   *lazy* — each connection closes when its next write is refused, and an idle connection that
   attempts no write simply stays open: it sends nothing new, and its already-sent tail is
   covered by `T_inflight` regardless. No proactive close-all sweep is needed. New counter
   `leaseExpiredWriteRefusals`. No I/O in the check.
2. **Keepalive commits** — `kafkasource/KafkaSourceOwner`. The owner loop iterates at least about
   once per second (poll is capped at the configured poll timeout even when idle); on each
   iteration: if no commit has been acknowledged within `L/3` and the consumer owns a partition,
   stage a re-commit of one owned partition's current committed position, reusing its exact
   committed timestamp (`laterCommitPoint` rejects a same-position merge with a different one).
   It flows through normal `KafkaConsumerSourcePort` submission and respects the one-in-flight
   commit slot (LLD §5.7). A pending unresolved commit suppresses the keepalive trigger but is
   **not** proof — only an acknowledgement refreshes the lease. No new thread is involved:
   `KafkaConsumer` is single-threaded, and keepalive staging runs on the same owner loop as the
   rebalance callbacks, so the owned set it selects from cannot race a revocation, and the slot
   means it never overlaps a real commit. Nor can a stale in-flight keepalive clobber a
   successor's claim commit: the coordinator serializes group operations, so the keepalive is
   either processed before the generation bump that moved the partition (and the successor's
   later claim overwrites it) or after it (and is rejected as stale-generation). Sizing
   constraint: `L` must sit comfortably above the shared commit-retry backoff ceiling (4–5 s at
   the defaults), or transient commit failures would fence a healthy owner. Liveness watchdog:
   commits and heartbeats are separate paths, so a commit-only stall keeps the member's
   partitions assigned while the lease stays expired — writes refused, no rebalance coming, and
   requests parked indefinitely. If the lease remains expired for `K × L` (a fixed multiple, not
   a new knob), exit fatally: session expiry then hands the partitions over through the normal
   lost path and its quarantine. Expose the lease's age as a gauge (`membershipLeaseAgeSeconds`)
   so the stall is visible before the watchdog fires.
3. **Drain classification** — `intake/ReplayIntakeOwner` + `lifecycle/RequestReplayOwner` +
   `lifecycle/TargetConnectionOwner`. The graceful-cancellation path already lets fully-sent
   requests (`finalWriteAttempt != 0`, response pending) finish during grace, and intake already
   returns `GenerationCleanupFinished` on a queue with two properties this design needs:
   submissions are *required-acceptance* — the queue accepts the message or the process exits
   (kafkaLLD §4.1, `submitRequired`/`RequiredSubmissionRejected`), so the clean signal can never
   be silently dropped — and the Kafka thread drains it even while blocked in the revocation
   grace wait, so a message sent mid-callback arrives before the callback returns.
   `GenerationDrainClean(generation)` rides that same channel; with dirty-by-default, every
   delivery failure mode lands on dirty, never on a wrongly-recorded clean.
   What is missing is the data: today's `RequestLifecycleInput` carries neither fully-sent nor
   response-obtained, and the fully-sent flag lives per-request in `TargetConnectionOwner` on the
   event loops. Either extend those inputs or compute the per-generation verdict in
   `TargetConnectionOwner` and forward only the result. Force-cancellation arriving first, or
   any response-less close, means no message: dirty is the default, never a message that could
   be lost.
4. **Clean marker and claim commit** — `kafkasource/KafkaConsumerSourcePort.toOffsets` (~line
   358), which today encodes metadata as `Long.toString(replayedThroughLogAppendTimeMillis)`.
   Extend to `"<millis>|v1|<ownerToken>|<clean|dirty>"`, parsing the bare-long form as dirty
   (old committers made no drain claim). On `GenerationDrainClean`, the terminal revocation
   commit carries `clean`; the marker exists only if that commit is acknowledged. The assertion
   also requires standing: a generation that never became **readable** (its quarantine never
   cleared) must not claim clean — its drain is vacuously complete at zero requests, but it
   cannot vouch for its predecessor's still-live tail, so its terminal commit stays dirty.
   Readable-then-idle is fine: readability itself proved the predecessor's tail was resolved.
   Two safe degradations to note: an unacknowledged terminal commit, and `onPartitionsRevoked`
   firing while an ordinary async commit is still unresolved — the one-in-flight rule suppresses
   the terminal attempt rather than overlapping it (`submitRevocationCommit`), so even a perfect
   drain records no marker. Both simply yield dirty — correctness holds, but the clean path's
   hit rate shrinks. On assignment the
   successor stages a same-offset claim commit (its own `ownerToken`, `dirty`), and the partition
   becomes readable only after that claim is **acknowledged** — staging is not enough: a
   successor that fully sends a request and crashes before its claim lands would leave the
   predecessor's clean marker in place for the next successor to trust while the crashed one's
   request is still in flight. Cost: one commit round-trip of startup latency, material only on
   the clean path (quarantine dominates it on the dirty path). One existing metadata reader must
   learn the piped format: `KafkaConsumerGroupProgress.parseReplayWatermark`
   (`libraries/kafkaUtils`) `Long.parseLong`s the whole string today, and without a fix the
   console's replay-watermark output silently degrades.
5. **Quarantine** — `kafkasource/KafkaSourceOwner.onPartitionsAssigned` (~line 1260). The read
   gate is `PartitionSourceState.isReadable()`, a conjunction of independent pause reasons of
   which `priorGenerationCleanupPending` is one; add a handoff reason beside it. Ordering is the
   critical detail: a freshly assigned partition is otherwise readable immediately, so install
   the reason **pessimistically in `beginGeneration`** (inside the callback) and lift it only
   after the owner loop reads `consumer.committed()` (bounded; the port's `committedPosition`
   API must be extended to return metadata, which it currently discards) and the partition's own
   claim commit is **acknowledged** — plus, when no clean marker was found, the quarantine
   deadline `N` has passed. The claim-ack requirement applies on both paths: on the clean path it
   is what invalidates the marker for any later successor, and on the dirty path it doubles as
   the fresh process's first lease proof (the lease is born expired, so the write gate would
   refuse until some commit is acknowledged anyway). Installing the reason after the callback
   would leave a one-iteration window in which a batch could be fetched, delivered, and written. Gating reads gates first writes: the whole assignment is
   paused inside the callback before any poll can return, and records are generation-stamped at
   delivery, so new-generation writes require new-generation reads. New `quarantinedPartitions`
   gauge.
6. **Zombie alert** — `kafkasource/KafkaSourceOwner`, where commit classification already yields
   GENERATION_STALE (`KafkaConsumerSourcePort.classifyAsync`) and `onPartitionsLost`
   (~line 1923) fires. On either, log at ERROR the partitions, local generations, and the offset range
   of records whose final write happened after `lastProofNanos`; new counter
   `zombieLateWritesPossible`. The final-write timestamps need a new concurrent structure —
   written by event loops, read by the Kafka thread — that deliberately **survives generation
   retirement** with its own cleanup: today `retireGeneration` purges per-record state at
   exactly the moment the alert would need it.
7. **Configuration** — `TrafficReplayer` (JCommander `Parameters`): new `--handoffLeaseMs` (`L`);
   `N` is computed as `L + T_inflight + margin`, with `T_inflight` taken from the existing
   `--targetServerResponseTimeoutSeconds` (default 150 s) and `margin` a fixed constant — no new
   knob for `N`. Two notes: that timeout is a Netty read-*inactivity* timeout armed after the
   final write and reset by every received byte, so a trickling target can extend a request past
   it — consistent with T_inflight being an assumption, but worth knowing when sizing; and at
   the defaults a dirty/lost quarantine is ≈ 2.5 minutes, which operators should expect to see
   after an unclean handoff.
8. **Tests** — deterministic: gate refusal at `L` (fake clock) and at process start (lease born
   expired), clean marker only after full drain, bare-long metadata parsed as dirty, readability
   gated on the *acknowledged* claim (successor crash between staging and ack ⇒ next successor
   quarantines), pessimistic quarantine install (no pre-quarantine batch delivery), quarantine
   expiry, and a never-readable generation revoked mid-quarantine ⇒ terminal commit stays dirty
   (no vacuous clean). Real-rebalance (the existing embedded-Kafka harness): clean handoff ⇒ successor
   starts after one claim round-trip; killed `-9` owner ⇒ no marker ⇒ quarantine; paused
   (SIGSTOP) owner ⇒ resumed writes refused by the gate and the alert fires.
9. **Optional, EKS deployments: group voluntary node disruption for the replayer pool.** The
   mechanisms above make handoffs *safe*; this makes them *rare*, complementing the quiet-window
   assignor (which minimizes partition movement per rebalance) by minimizing rebalances
   themselves — every voluntary node replacement is a consumer leave/join, and any dirty one
   costs a ≈ `N` quarantine. The chart's NodePool template already passes a per-pool
   `disruption` block through to the `karpenter.sh/v1` resource, so this is a pure values
   override on the existing `replayer-work-pool`
   (`deployment/k8s/charts/aggregates/migrationAssistantWithArgo/values.yaml`):

   ```yaml
   workloadsNodePool:
     dedicatedPools:
       replayer:
         disruption:
           consolidationPolicy: WhenEmpty
           consolidateAfter: 0s
           budgets:
             - nodes: "10%"
             - nodes: "0"
               reasons: [Drifted]
               schedule: "0 8 * * 6"
               duration: 164h
   ```

   `WhenEmpty`/`0s` (already the chart default, restated so the override is self-contained)
   means Karpenter never evicts a running replayer to bin-pack — only empty nodes are reclaimed.
   The budgets cap simultaneous disruption at 10% of the pool and block drift-driven replacement
   for 164 of each week's 168 hours, confining node refreshes (AMI/NodeClass drift) to a ~4-hour
   weekly window starting 164 h after Saturday 08:00 — one predictable rebalance period per week
   instead of churn at arbitrary times. Involuntary disruption (Spot is already excluded for this
   pool, node failure) is unaffected, which is exactly what the dirty/lost path exists to cover.

Target-side fencing — writes carrying a version or epoch that the target rejects when stale — is
the only airtight fence, and the only way to catch item 5's crashed-zombie case or a target that
outlives T_inflight. The replayer cannot assume its users issue versioned writes, so it remains
an option at the user's layer on top of this design.
