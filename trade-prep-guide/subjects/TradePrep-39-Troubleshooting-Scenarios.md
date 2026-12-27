# TradePrep  /  Production Troubleshooting Scenarios

Subject 39  •  11 lessons  •  26 December 2026

Unnumbered lists in Subjects 31, 32, 33, 36 and 38 have study IDs in syllabus order. The trading problems, seven introductions and investigation method each have a dedicated lesson. Subject 39 includes 141 independent fictional cases. Find the case ID in the website or evidence.tsv. Treat all personal examples as rehearsal prompts and use only verified experience. Use authorized training environments and fictional inputs.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [39.01  FIX Scenarios](#ch-39-01)

  - [39.01.01  FIX session down](#case-39-01-01)
  - [39.01.02  TCP connected but FIX logon failing](#case-39-01-02)
  - [39.01.03  Missing heartbeat](#case-39-01-03)
  - [39.01.04  Incorrect CompID](#case-39-01-04)
  - [39.01.05  Sequence number too high](#case-39-01-05)
  - [39.01.06  Sequence number too low](#case-39-01-06)
  - [39.01.07  Repeated resend requests](#case-39-01-07)
  - [39.01.08  Incorrect gap fill](#case-39-01-08)
  - [39.01.09  Duplicate execution](#case-39-01-09)
  - [39.01.10  Missing execution](#case-39-01-10)
  - [39.01.11  Incorrect checksum](#case-39-01-11)
  - [39.01.12  Incorrect BodyLength](#case-39-01-12)
  - [39.01.13  Invalid FIX tag](#case-39-01-13)
  - [39.01.14  Invalid repeating group](#case-39-01-14)
  - [39.01.15  Order rejected by counterparty](#case-39-01-15)
  - [39.01.16  Session disconnect during trading](#case-39-01-16)
  - [39.01.17  Unexpected sequence reset](#case-39-01-17)
  - [39.01.18  Session recovery after failover](#case-39-01-18)

- [39.02  Order and Trading Scenarios](#ch-39-02)

  - [39.02.01  Order not reaching broker](#case-39-02-01)
  - [39.02.02  Order accepted but missing from blotter](#case-39-02-02)
  - [39.02.03  Order stuck in Pending New](#case-39-02-03)
  - [39.02.04  Order stuck in Pending Cancel](#case-39-02-04)
  - [39.02.05  Order stuck in Pending Replace](#case-39-02-05)
  - [39.02.06  Partial fill missing](#case-39-02-06)
  - [39.02.07  Incorrect average price](#case-39-02-07)
  - [39.02.08  Duplicate order](#case-39-02-08)
  - [39.02.09  Overfilled order](#case-39-02-09)
  - [39.02.10  Parent and child mismatch](#case-39-02-10)
  - [39.02.11  Broker shows Filled while OMS shows New](#case-39-02-11)
  - [39.02.12  Incorrect order routing](#case-39-02-12)
  - [39.02.13  Incorrect account](#case-39-02-13)
  - [39.02.14  Incorrect broker selection](#case-39-02-14)
  - [39.02.15  Missing allocations](#case-39-02-15)
  - [39.02.16  Incorrect position](#case-39-02-16)
  - [39.02.17  Incorrect P&L](#case-39-02-17)
  - [39.02.18  Trade reconciliation break](#case-39-02-18)

- [39.03  Market Data Scenarios](#ch-39-03)

  - [39.03.01  Stale market data](#case-39-03-01)
  - [39.03.02  Missing instrument prices](#case-39-03-02)
  - [39.03.03  Market data delay](#case-39-03-03)
  - [39.03.04  Incorrect bid or ask](#case-39-03-04)
  - [39.03.05  Crossed market](#case-39-03-05)
  - [39.03.06  Sequence gap](#case-39-03-06)
  - [39.03.07  Packet loss](#case-39-03-07)
  - [39.03.08  Feed handler failure](#case-39-03-08)
  - [39.03.09  Missing subscription](#case-39-03-09)
  - [39.03.10  Incorrect symbol mapping](#case-39-03-10)
  - [39.03.11  Market data entitlement issue](#case-39-03-11)
  - [39.03.12  Incorrect corporate action adjustment](#case-39-03-12)

- [39.04  Linux Scenarios](#ch-39-04)

  - [39.04.01  High CPU](#case-39-04-01)
  - [39.04.02  High memory](#case-39-04-02)
  - [39.04.03  Memory leak](#case-39-04-03)
  - [39.04.04  Disk full](#case-39-04-04)
  - [39.04.05  Inode exhaustion](#case-39-04-05)
  - [39.04.06  High I/O wait](#case-39-04-06)
  - [39.04.07  File descriptor exhaustion](#case-39-04-07)
  - [39.04.08  Application not starting](#case-39-04-08)
  - [39.04.09  Application crash](#case-39-04-09)
  - [39.04.10  Application hang](#case-39-04-10)
  - [39.04.11  Zombie processes](#case-39-04-11)
  - [39.04.12  Permission denied](#case-39-04-12)
  - [39.04.13  Port already in use](#case-39-04-13)
  - [39.04.14  Missing shared library](#case-39-04-14)
  - [39.04.15  OOM killer](#case-39-04-15)
  - [39.04.16  Core dump generated](#case-39-04-16)

- [39.05  Database Scenarios](#ch-39-05)

  - [39.05.01  Slow queries](#case-39-05-01)
  - [39.05.02  Deadlocks](#case-39-05-02)
  - [39.05.03  Lock wait timeout](#case-39-05-03)
  - [39.05.04  Connection exhaustion](#case-39-05-04)
  - [39.05.05  Database unavailable](#case-39-05-05)
  - [39.05.06  Replication lag](#case-39-05-06)
  - [39.05.07  Missing records](#case-39-05-07)
  - [39.05.08  Duplicate records](#case-39-05-08)
  - [39.05.09  Incorrect joins](#case-39-05-09)
  - [39.05.10  Index performance degradation](#case-39-05-10)
  - [39.05.11  Database disk full](#case-39-05-11)
  - [39.05.12  Data inconsistency](#case-39-05-12)
  - [39.05.13  MongoDB primary unavailable](#case-39-05-13)

- [39.06  Networking Scenarios](#ch-39-06)

  - [39.06.01  Connection refused](#case-39-06-01)
  - [39.06.02  Connection timeout](#case-39-06-02)
  - [39.06.03  Connection reset](#case-39-06-03)
  - [39.06.04  Broken pipe](#case-39-06-04)
  - [39.06.05  DNS resolution failure](#case-39-06-05)
  - [39.06.06  Firewall configuration issue](#case-39-06-06)
  - [39.06.07  VPN failure](#case-39-06-07)
  - [39.06.08  TLS certificate expiry](#case-39-06-08)
  - [39.06.09  Certificate chain error](#case-39-06-09)
  - [39.06.10  High latency](#case-39-06-10)
  - [39.06.11  Packet loss](#case-39-06-11)
  - [39.06.12  Intermittent connectivity](#case-39-06-12)
  - [39.06.13  Load balancer issue](#case-39-06-13)

- [39.07  API Scenarios](#ch-39-07)

  - [39.07.01  HTTP 400](#case-39-07-01)
  - [39.07.02  HTTP 401](#case-39-07-02)
  - [39.07.03  HTTP 403](#case-39-07-03)
  - [39.07.04  HTTP 404](#case-39-07-04)
  - [39.07.05  HTTP 409](#case-39-07-05)
  - [39.07.06  HTTP 429](#case-39-07-06)
  - [39.07.07  HTTP 500](#case-39-07-07)
  - [39.07.08  HTTP 502](#case-39-07-08)
  - [39.07.09  HTTP 503](#case-39-07-09)
  - [39.07.10  HTTP 504](#case-39-07-10)
  - [39.07.11  Request timeout](#case-39-07-11)
  - [39.07.12  Duplicate request](#case-39-07-12)
  - [39.07.13  Missing webhook](#case-39-07-13)
  - [39.07.14  WebSocket disconnect](#case-39-07-14)
  - [39.07.15  Authentication token expiry](#case-39-07-15)
  - [39.07.16  Incorrect request payload](#case-39-07-16)

- [39.08  Deployment Scenarios](#ch-39-08)

  - [39.08.01  Application fails after release](#case-39-08-01)
  - [39.08.02  Incorrect configuration deployed](#case-39-08-02)
  - [39.08.03  Database migration failure](#case-39-08-03)
  - [39.08.04  Missing dependency](#case-39-08-04)
  - [39.08.05  Backward compatibility issue](#case-39-08-05)
  - [39.08.06  Performance degradation after release](#case-39-08-06)
  - [39.08.07  Rollback failure](#case-39-08-07)
  - [39.08.08  Environment-specific issue](#case-39-08-08)
  - [39.08.09  UAT passed but production failed](#case-39-08-09)
  - [39.08.10  Trading session affected after deployment](#case-39-08-10)

- [39.09  Multi-Asset Scenarios](#ch-39-09)

  - [39.09.01  Incorrect futures multiplier](#case-39-09-01)
  - [39.09.02  Incorrect margin calculation](#case-39-09-02)
  - [39.09.03  Futures rollover issue](#case-39-09-03)
  - [39.09.04  Expired contract trading](#case-39-09-04)
  - [39.09.05  Incorrect option strike mapping](#case-39-09-05)
  - [39.09.06  Option expiry issue](#case-39-09-06)
  - [39.09.07  Incorrect bond accrued interest](#case-39-09-07)
  - [39.09.08  Clean and dirty price mismatch](#case-39-09-08)
  - [39.09.09  Incorrect FX value date](#case-39-09-09)
  - [39.09.10  Incorrect currency conversion](#case-39-09-10)
  - [39.09.11  Incorrect crypto funding payment](#case-39-09-11)
  - [39.09.12  Crypto liquidation dispute](#case-39-09-12)
  - [39.09.13  Delayed blockchain deposit](#case-39-09-13)
  - [39.09.14  ETF NAV discrepancy](#case-39-09-14)
  - [39.09.15  Incorrect stock borrowing fee](#case-39-09-15)

- [39.10  Major Incident Simulations](#ch-39-10)

  - [39.10.01  Complete trading platform outage](#case-39-10-01)
  - [39.10.02  Multiple clients unable to trade](#case-39-10-02)
  - [39.10.03  Exchange connectivity outage](#case-39-10-03)
  - [39.10.04  Market-wide volatility incident](#case-39-10-04)
  - [39.10.05  Market data provider outage](#case-39-10-05)
  - [39.10.06  Database primary failure](#case-39-10-06)
  - [39.10.07  Data center failover](#case-39-10-07)
  - [39.10.08  Unreconciled executions after recovery](#case-39-10-08)
  - [39.10.09  Production release failure before market open](#case-39-10-09)
  - [39.10.10  Critical incident involving multiple vendors](#case-39-10-10)

- [39.lab  How to investigate an unfamiliar incident](#ch-39-lab)

---

<a id="ch-39-01"></a>

## 39.01  FIX Scenarios

Protect live instructions while establishing the last agreed session state. Compare directions and epochs before acting on a sequence number. Compare receipt and dispatch journals by sender, target, session epoch and sequence. A wire event and its economic result need separate proof. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-01-01"></a>

### 39.01.01 · FIX session down — what would you check and do next?

**Syllabus**  FIX session down

**Initial report**  The desk cannot route through session S1 at the open.

**First question**  Did the process start, the scheduled connection open or the peer reject Logon?

~~~text
grep -F '39.01.01' evidence.tsv
schedule=08:00Z now=07:05Z expected_open=07:00Z attempts=0
~~~

> Interview opening • I would separate a scheduling error from a refused connection. A missing attempt at the intended open puts the local calendar first.

**Diagnosis in this case**  The configured UTC window missed the venue’s seasonal shift. No connection was attempted.

**Immediate response**  Use an approved alternative for eligible new work. Avoid a second unscheduled session.

**Correction and validation**  Version calendars by venue timezone. Test both seasonal boundaries and verify one Logon plus a business response.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The route missed its scheduled start. We’re verifying the correct opening time and available alternatives. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Why not start with a firewall change?

There is no attempted connection to filter. Confirm scheduling and process ownership first.

<a id="case-39-01-02"></a>

### 39.01.02 · TCP connected but FIX logon failing — what would you check and do next?

**Syllabus**  TCP connected but FIX logon failing

**Initial report**  The socket connects and immediately closes during onboarding.

**First question**  Was a valid Logon sent, and what did the peer return?

~~~text
grep -F '39.01.02' evidence.tsv
TCP established → 35=A → 35=5 58=Unsupported application version
~~~

> Interview opening • I would distinguish a transport failure from a profile mismatch. A version-specific Logout proves we reached a responding FIX peer.

**Diagnosis in this case**  The peer rejected the negotiated application profile after transport succeeded.

**Immediate response**  Keep flow disabled. Compare the agreed FIXT application version and both dictionaries before reconnecting.

**Correction and validation**  Certify the correct profile and test Logon plus a representative application message.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The link opened, but the two systems did not agree on the message version. Certification remains on hold. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does a successful heartbeat certify the version?

It exercises session traffic. Business messages require independent dictionary and workflow validation.

<a id="case-39-01-03"></a>

### 39.01.03 · Missing heartbeat — what would you check and do next?

**Syllabus**  Missing heartbeat

**Initial report**  A quiet session receives a missed-heartbeat alarm.

**First question**  Was the connection idle or carrying other inbound traffic? Did a TestRequest get a matching response?

~~~text
grep -F '39.01.03' evidence.tsv
108=30 last_rx_age=2s 35=8 count=19 heartbeat_count=0
~~~

> Interview opening • I would check the last valid message before calling this a dead session. Recent fills contradict a sustained loss of inbound traffic.

**Diagnosis in this case**  The monitor counted only explicit heartbeats despite continuous traffic. The fictional profile allows ordinary messages to satisfy activity.

**Immediate response**  Confirm inbound progress and negotiated behavior before suppressing the false alarm. Avoid disconnecting an active order path.

**Correction and validation**  Track last received activity, outstanding TestReqID and timeout policy. Test quiet and busy intervals.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’re receiving activity and checking whether the alert reflects a genuine interruption. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  What if an actual TestRequest is outstanding?

Check for the matching heartbeat carrying its identifier under the session rules. Ordinary traffic alone may not satisfy that request.

<a id="case-39-01-04"></a>

### 39.01.04 · Incorrect CompID — what would you check and do next?

**Syllabus**  Incorrect CompID

**Initial report**  An approved new gateway receives a CompID rejection.

**First question**  Which sender and target did the peer provision for this direction?

~~~text
grep -F '39.01.04' evidence.tsv
out 49=ALDER_TEST 56=BRK expected_sender=ALDER_LIVE
~~~

> Interview opening • I would compare the identity actually sent with the approved pair. A test sender on a live profile is stronger evidence than a generic access error.

**Diagnosis in this case**  A certification override supplied the wrong sender identity in the live profile.

**Immediate response**  Keep the route isolated. Confirm counterpart assignment and no competing login before correcting configuration.

**Correction and validation**  Validate environment-specific identity pairs at startup and confirm both directions with the peer.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The new connection used an unexpected session identity. We’re keeping it isolated until both sides verify the change. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Could you simply swap 49 and 56?

They are direction-specific registered identities. A blind swap can address the wrong session.

<a id="case-39-01-05"></a>

### 39.01.05 · Sequence number too high — what would you check and do next?

**Syllabus**  Sequence number too high

**Initial report**  An inbound report jumps several sequence positions.

**First question**  Is this a missing inbound range or a new agreed session epoch?

~~~text
grep -F '39.01.05' evidence.tsv
next_in=101 received=105 same_epoch=true peer_journal=101..105
~~~

> Interview opening • I would check for a new session epoch before declaring messages lost. In this epoch the journal shows four earlier records we still need.

**Diagnosis in this case**  Four earlier inbound messages are unaccounted for. The peer journal has them.

**Immediate response**  Hold dependent processing and request the missing range under the profile. Avoid applying 105 ahead of its predecessors.

**Correction and validation**  Restore contiguous replay, record the checkpoint durably and compare fills through 105. Alarm on unresolved gap age.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • Four messages need reconciliation. We’re checking which instructions they affect. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  What range is missing?

101 through 104 inclusive. The observed 105 is already present but may require ordered release.

<a id="case-39-01-06"></a>

### 39.01.06 · Sequence number too low — what would you check and do next?

**Syllabus**  Sequence number too low

**Initial report**  After restart the peer disconnects on the first application message.

**First question**  Is the lower number a legitimate replay or an outbound store regression?

~~~text
grep -F '39.01.06' evidence.tsv
peer_next=412 outbound_34=390 43=absent restored_store=old
~~~

> Interview opening • I would distinguish an intentional replay from an old checkpoint. The peer has already accepted later sequences and this send lacks replay context.

**Diagnosis in this case**  The restored sender store predates the peer’s accepted history. This is not a flagged resend.

**Immediate response**  Stop new flow and establish the epoch and authoritative history with the peer. Do not force either sequence counter.

**Correction and validation**  Restore the matched store, reconcile 390–411 and test restart persistence before one controlled Logon.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’re reconciling the last accepted message before reconnecting the route. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Can you add PossDupFlag to make the message acceptable?

No. Replay flags describe actual resend semantics. They cannot repair an inconsistent original journal.

<a id="case-39-01-07"></a>

### 39.01.07 · Repeated resend requests — what would you check and do next?

**Syllabus**  Repeated resend requests

**Initial report**  Both gateways keep requesting the same missing sequence range.

**First question**  Is recovery traffic absent, rejected or accepted but never checkpointed?

~~~text
grep -F '39.01.07' evidence.tsv
request=71..73 replay_received=3 next_in=71 journal_write=failed
~~~

> Interview opening • I would trace a single resend through receipt and commit. Seeing the replies arrive shifts attention from the peer to local persistence.

**Diagnosis in this case**  Replay arrives but the receiver cannot persist the new checkpoint, so every cycle rediscovers the gap.

**Immediate response**  Contain the loop and preserve session evidence. Check whether executions were already posted before restarting.

**Correction and validation**  Restore durable journal writes and atomic receipt tracking. Verify next expected 74 and no duplicate economic effects.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We received the requested records, but recovery has not yet saved its progress. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Would increasing the heartbeat interval help?

It changes liveness timing, not the failed checkpoint.

<a id="case-39-01-08"></a>

### 39.01.08 · Incorrect gap fill — what would you check and do next?

**Syllabus**  Incorrect gap fill

**Initial report**  A counterparty proposes a gap fill across an execution.

**First question**  Which missing positions are administrative and which carried business effects?

~~~text
grep -F '39.01.08' evidence.tsv
35=4 123=Y 34=80 36=84 peer_record_82=Trade local_E82=absent
~~~

> Interview opening • I would ask whether these are only administrative messages. A known trade inside the proposed skip range rules out advancing without recovery.

**Diagnosis in this case**  Advancing to 84 would skip positions 80–83 including an unrecovered trade in this exercise.

**Immediate response**  Escalate to the session owners. Recover the business event through an approved path before certifying state.

**Correction and validation**  Compare skipped ranges with the external ledger and add a recovery test containing mixed message types.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The proposed recovery would skip a trade. We’re holding it until the trade is accounted for. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does tag 36 mean the last skipped number?

It identifies the new next sequence. Here 83 is the last skipped position.

<a id="case-39-01-09"></a>

### 39.01.09 · Duplicate execution — what would you check and do next?

**Syllabus**  Duplicate execution

**Initial report**  A trader sees two fills after a reconnect.

**First question**  Are there two broker execution identities, two observations or two durable effects?

~~~text
grep -F '39.01.09' evidence.tsv
17=E7 32=40 seen_twice second_43=Y broker_fills=1 ledger_postings=2
~~~

> Interview opening • I would compare broker fills with postings. One external execution and two durable effects distinguish a booking defect from a duplicate screen row.

**Diagnosis in this case**  The receiver reapplied one execution during replay. The duplicate changed the ledger.

**Immediate response**  Hold further inconsistent downstream publication. Verify the broker result and correct the extra posting through an approved adjustment.

**Correction and validation**  Persist the scoped execution identity atomically with the effect. Replay twice and verify one 40-share position increase.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’ve identified an extra internal posting and are reconciling it against the broker’s single fill. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Should every report with 43=Y be discarded?

No. The original may never have reached this receiver. Check durable identity and correction semantics.

<a id="case-39-01-10"></a>

### 39.01.10 · Missing execution — what would you check and do next?

**Syllabus**  Missing execution

**Initial report**  A broker confirms a trade absent from positions.

**First question**  Was the report missed on the wire or rejected after receipt?

~~~text
grep -F '39.01.10' evidence.tsv
inbound 35=8 17=E9 150=F parser=OK account_lookup=unmapped queue=quarantine
~~~

> Interview opening • I would distinguish non-receipt from booking failure. The gateway has the fill, so I would follow its account conversion and rejection path.

**Diagnosis in this case**  The gateway received the execution but an unknown account alias prevented booking.

**Immediate response**  Treat exposure as real. Protect risk decisions, verify the account with operations and retain the original event.

**Correction and validation**  Correct the approved mapping and reprocess once. Match E9, cash, position and quarantine depth.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’ve located the execution and are checking the account mapping before updating positions. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Why not ask for a new order?

The existing order already traded. Another order adds exposure and does not repair booking.

<a id="case-39-01-11"></a>

### 39.01.11 · Incorrect checksum — what would you check and do next?

**Syllabus**  Incorrect checksum

**Initial report**  Only messages with a free-text field fail checksum validation.

**First question**  Do raw bytes match the bytes used to compute the trailer?

~~~text
grep -F '39.01.11' evidence.tsv
sender_before_rewrite=pass archived_wire=fail text_changed_after_encode=true
~~~

> Interview opening • I would check bytes at successive boundaries. A difference already present after local formatting points away from transport damage.

**Diagnosis in this case**  An outbound formatting hook changed the encoded payload after the checksum was produced.

**Immediate response**  Isolate the affected build. Preserve a sanitized byte-level fixture and establish which messages the peer accepted.

**Correction and validation**  Finalize encoding before framing. Recheck modulo-256 byte sum through the delimiter before tag 10 and verify parser acceptance.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • A formatting error is preventing acceptance of affected messages. We’re checking each outstanding reference. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Can the pretty-printed log reproduce the result?

Only if exact original bytes and delimiters are restored. Display characters and redaction may change the sum.

<a id="case-39-01-12"></a>

### 39.01.12 · Incorrect BodyLength — what would you check and do next?

**Syllabus**  Incorrect BodyLength

**Initial report**  A decoder rejects certain messages before reading their fields.

**First question**  Does the declared body count match transmitted bytes rather than displayed characters?

~~~text
grep -F '39.01.12' evidence.tsv
9=74 measured_body_bytes=75 text_characters=74
~~~

> Interview opening • I would compare wire bytes with character count before suspecting truncation. The discrepancy follows the multibyte field.

**Diagnosis in this case**  The encoder counted characters under a permitted multibyte text profile. BodyLength was short by one byte.

**Immediate response**  Hold that payload type. Compare the negotiated encoding and exact boundaries. Avoid ad hoc live frame edits.

**Correction and validation**  Use encoded bytes from after the tag 9 delimiter through the delimiter before tag 10. Add multibyte and empty-field tests.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’ve isolated a message-length issue affecting certain text fields. We’re validating a correction. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does BodyLength include the checksum field?

No. It excludes the tag 10 field while including the preceding delimiter.

<a id="case-39-01-13"></a>

### 39.01.13 · Invalid FIX tag — what would you check and do next?

**Syllabus**  Invalid FIX tag

**Initial report**  A new venue attribute generates a session reject.

**First question**  Is the field forbidden for this message or missing in the selected dictionary?

~~~text
grep -F '39.01.13' evidence.tsv
35=3 371=9001 profile=base agreed_extension=9001
~~~

> Interview opening • I would distinguish a genuinely unsupported field from a missing dictionary extension. The agreed profile decides which side to correct.

**Diagnosis in this case**  The receiver loaded the base dictionary instead of the certified extension.

**Immediate response**  Hold affected requests and confirm original order state. Compare tag meaning, type and message placement with the peer.

**Correction and validation**  Deploy matched versioned dictionaries and test valid and invalid contexts without disabling validation.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • A certified field is being rejected. We’re comparing the active configuration with the agreed specification. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does a numeric custom tag guarantee agreement?

No. Both parties must agree on its semantics, type, allowed message and version.

<a id="case-39-01-14"></a>

### 39.01.14 · Invalid repeating group — what would you check and do next?

**Syllabus**  Invalid repeating group

**Initial report**  Only orders with two parties fail parsing.

**First question**  Is the declared count correct and does each group entry start with the expected delimiter field?

~~~text
grep -F '39.01.14' evidence.tsv
453=2 group1=448,447,452 group2=447,452
~~~

> Interview opening • I would check both the declared count and the first field of each entry. A correct count still cannot identify an entry with a missing delimiter field.

**Diagnosis in this case**  The second party lacks its leading PartyID in this FIX profile, so the parser cannot establish the second boundary.

**Immediate response**  Hold malformed submissions. Reconstruct the intended two parties from the approved source. Do not drop an identity to pass validation.

**Correction and validation**  Generate groups from typed entries and test zero, one and multiple parties with the actual dictionary.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The receiving system cannot read one party entry. We’re validating the affected instructions. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Would changing 453 to 1 fix it?

It would misstate the intended parties and leave extra fields. Repair the source mapping.

<a id="case-39-01-15"></a>

### 39.01.15 · Order rejected by counterparty — what would you check and do next?

**Syllabus**  Order rejected by counterparty

**Initial report**  A new order is rejected while other traffic remains healthy.

**First question**  Did the session reject the message or did the broker reject the business instruction?

~~~text
grep -F '39.01.15' evidence.tsv
35=8 150=8 39=8 58=Quantity not round lot qty=125 lot=100
~~~

> Interview opening • I would first establish whether the session or the business request failed. The rejection identifies the route’s permitted quantity increment.

**Diagnosis in this case**  The counterparty processed the request and rejected its quantity under the fictional route’s lot rule.

**Immediate response**  Report the rejection. Obtain client instructions before changing economic terms. Avoid resending unchanged.

**Correction and validation**  Synchronize the eligible lot table and verify both allowed and prohibited quantities in certification.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The broker declined the requested quantity. We’re confirming the permitted increment with the desk. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Is the FIX session down?

The correlated business rejection indicates a working response path for this request.

<a id="case-39-01-16"></a>

### 39.01.16 · Session disconnect during trading — what would you check and do next?

**Syllabus**  Session disconnect during trading

**Initial report**  The session drops after sending three orders during trading.

**First question**  Which orders crossed the external boundary and how can the desk manage cancels?

~~~text
grep -F '39.01.16' evidence.tsv
out=Q1,Q2,Q3 peer=Q1 working,Q2 filled,Q3 unknown link=down
~~~

> Interview opening • I would separate loss of confirmations from order rejection. Without independent status, Q3 may already be working at the broker.

**Diagnosis in this case**  A transport interruption severed confirmations. The outcome of Q3 remains uncertain even though the other two are known.

**Immediate response**  Use the approved contingency desk for exposure and status. Hold blind retries and record each order separately.

**Correction and validation**  Recover session continuity, reconcile all three including Q3 and test disconnect-after-send handling.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • Confirmations were interrupted. Q3 may remain active and we’re requesting broker confirmation. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does logout cancel Q1?

Only a confirmed venue-specific cancellation mechanism could establish that. Verify the live order directly.

<a id="case-39-01-17"></a>

### 39.01.17 · Unexpected sequence reset — what would you check and do next?

**Syllabus**  Unexpected sequence reset

**Initial report**  Sequence numbers unexpectedly return to one at midday.

**First question**  Was a bilateral reset agreed for this epoch or did a deployment change startup behavior?

~~~text
grep -F '39.01.17' evidence.tsv
logon 141=Y outbound=1 approved_reset=false new_profile=reset_on_logon
~~~

> Interview opening • I would ask whether both sides agreed to start a new sequence. A local startup flag alone cannot establish a safe reset boundary.

**Diagnosis in this case**  An unintended startup option requested a new sequence epoch during the trading day.

**Immediate response**  Stop automated reconnects. Preserve both journals and agree on the recovery boundary with the counterparty.

**Correction and validation**  Remove the unapproved setting, test the schedule and reconcile old and new business references without merging epochs.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • An unexpected session restart interrupted continuity. We’re comparing both message histories. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Can low numbers alone identify duplicates?

No. Sequence identities are scoped to direction and epoch. Compare business event identities independently.

<a id="case-39-01-18"></a>

### 39.01.18 · Session recovery after failover — what would you check and do next?

**Syllabus**  Session recovery after failover

**Initial report**  The recovery site logs on, but the old site also reconnects.

**First question**  Which instance owns the session and where are the latest checkpoints?

~~~text
grep -F '39.01.18' evidence.tsv
site_A=connected site_B=disconnect duplicate_sender=true A_store=901 B_store=895
~~~

> Interview opening • I would check for two active writers before treating this as ordinary replay lag. The unfenced site makes reconnecting the standby unsafe.

**Diagnosis in this case**  The old site was never fenced and the standby had an older journal. A successful Logon did not prove safe ownership.

**Immediate response**  Suspend duplicate ownership through the approved failover control. Preserve both stores before reconciling.

**Correction and validation**  Enforce a single outbound owner, restore the authoritative checkpoint and validate replay plus broker order state.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’re confirming that only one route can send and reconciling activity across both sites. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Why not pick the higher number automatically?

A higher cursor can include unsent or divergent history. Verify peer acceptance and durable message contents.

### Quick revision

Compare receipt and dispatch journals by sender, target, session epoch and sequence. A wire event and its economic result need separate proof.

### Solved practice

**The desk cannot route through session S1 at the open. Did the process start, the scheduled connection open or the peer reject Logon?**

Hint — schedule=08:00Z now=07:05Z expected_open=07:00Z attempts=0

**Solution**  The configured UTC window missed the venue’s seasonal shift. No connection was attempted. Use an approved alternative for eligible new work. Avoid a second unscheduled session. Version calendars by venue timezone. Test both seasonal boundaries and verify one Logon plus a business response.

**The recovery site logs on, but the old site also reconnects. Which instance owns the session and where are the latest checkpoints?**

Hint — site_A=connected site_B=disconnect duplicate_sender=true A_store=901 B_store=895

**Solution**  The old site was never fenced and the standby had an older journal. A successful Logon did not prove safe ownership. Suspend duplicate ownership through the approved failover control. Preserve both stores before reconciling. Enforce a single outbound owner, restore the authoritative checkpoint and validate replay plus broker order state.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)

---

<a id="ch-39-02"></a>

## 39.02  Order and Trading Scenarios

Follow one instruction from original intent through execution, allocation and the user view. Confirm working quantity independently of local presentation. Join the intent, accepted amendments, executions and broker state. Compare the authoritative journal with the component serving the reported value. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-02-01"></a>

### 39.02.01 · Order not reaching broker — what would you check and do next?

**Syllabus**  Order not reaching broker

**Initial report**  The user has a receipt but the broker sees no order.

**First question**  Did the instruction leave the OMS or only enter its journal?

~~~text
grep -F '39.02.01' evidence.tsv
Q1 state=ACCEPTED outbox=READY consumer=paused outbound_count=0
~~~

> Interview opening • I would separate broker silence from an unsent request. An unclaimed relay record and no outbound event point to dispatch.

**Diagnosis in this case**  A paused relay left the command durable but unsent.

**Immediate response**  Verify all outbound paths and any expiry before resuming. Do not submit a fresh order for the same intent.

**Correction and validation**  Monitor oldest unpublished intent and restore the relay with idempotent dispatch. Verify broker receipt once.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The instruction is queued internally. We’re confirming whether it is still valid for release. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  What if the price is now stale?

Ask the desk to revalidate intent and time in force before releasing delayed work.

<a id="case-39-02-02"></a>

### 39.02.02 · Order accepted but missing from blotter — what would you check and do next?

**Syllabus**  Order accepted but missing from blotter

**Initial report**  A broker acknowledgement exists but the dealer’s blotter is empty.

**First question**  Is the durable state missing or has the display projection fallen behind?

~~~text
grep -F '39.02.02' evidence.tsv
order=Q2 ledger_version=9 view_version=6 view_worker=stopped
~~~

> Interview opening • I would compare the accepted version with the screen’s last applied version. That tests a stale view without creating another order.

**Diagnosis in this case**  The read model stopped consuming at version 6. The accepted order still exists.

**Immediate response**  Provide the verified state through the approved desk channel. Prevent resubmission while visibility is impaired.

**Correction and validation**  Resume from the durable checkpoint. Compare view and ledger at version 9 and add a projection-age alarm.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We found the accepted instruction. The order screen is behind and we’re confirming its current status. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Why avoid deleting the order cache first?

A cache refill from the same stale projection cannot restore missing events.

<a id="case-39-02-03"></a>

### 39.02.03 · Order stuck in Pending New — what would you check and do next?

**Syllabus**  Order stuck in Pending New

**Initial report**  Pending New persists beyond the route deadline.

**First question**  Is the broker undecided or is a valid reply waiting for correlation?

~~~text
grep -F '39.02.03' evidence.tsv
out 11=00073 peer 11=00073 local_lookup=73 unmatched_ack=1
~~~

> Interview opening • I would compare raw identifiers before assuming the broker missed the order. Removing zeros can orphan a valid reply.

**Diagnosis in this case**  Numeric conversion removed leading zeros from a string identifier.

**Immediate response**  Treat the broker-confirmed order as live. Hold resubmission and link the original records under review.

**Correction and validation**  Keep identifier strings exact and replay the unmatched acknowledgement once. Test padded and case-sensitive IDs.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • A response could not be matched automatically. We’re checking it against the original order reference. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Could 73 and 00073 refer to different orders?

Yes. Follow the agreed identifier scope and never merge them on appearance.

<a id="case-39-02-04"></a>

### 39.02.04 · Order stuck in Pending Cancel — what would you check and do next?

**Syllabus**  Order stuck in Pending Cancel

**Initial report**  A cancellation has been pending for 40 seconds.

**First question**  Was cancel acceptance final or did the venue reject it after a fill?

~~~text
grep -F '39.02.04' evidence.tsv
35=9 original=Q4 reason=too_late external_status=Filled local_cancel=PENDING
~~~

> Interview opening • I would verify both the order and the cancel. A rejected cancel can coexist with a fully executed order, making another cancel ineffective.

**Diagnosis in this case**  The cancel-reject handler failed to update the local pending state. The original order completed.

**Immediate response**  Confirm executions and stop repeat cancels. Preserve the original order and rejection chain.

**Correction and validation**  Apply the authoritative terminal state and test fill-before-cancel-reject ordering. Verify zero working quantity.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The original order completed. We’re correcting the outstanding cancel display and checking the trade details. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Does a cancel reject imply the original order was rejected?

No. It describes the cancellation request. Determine the original order’s state separately.

<a id="case-39-02-05"></a>

### 39.02.05 · Order stuck in Pending Replace — what would you check and do next?

**Syllabus**  Order stuck in Pending Replace

**Initial report**  A price change remains Pending Replace after a broker reply.

**First question**  Does the replacement link to the most recent accepted identifier?

~~~text
grep -F '39.02.05' evidence.tsv
accepted=K2 replace=K3 41=K1 peer=unknown_original
~~~

> Interview opening • I would test delayed acceptance against rejection of an obsolete reference. The accepted chain head determines which terms remain live.

**Diagnosis in this case**  The adapter referenced the old chain head. The broker did not accept the requested amendment.

**Immediate response**  Show the verified working terms for K2. Prevent trading as if K3 were active.

**Correction and validation**  Build references from the accepted chain under the bilateral profile. Test consecutive replaces and rejection recovery.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The requested change was not accepted. We’re confirming the terms still in force. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  What if a fill arrived against K2?

Apply it to the live order lineage before assessing remaining replaceable quantity.

<a id="case-39-02-06"></a>

### 39.02.06 · Partial fill missing — what would you check and do next?

**Syllabus**  Partial fill missing

**Initial report**  The first of two partial fills is absent from the execution list.

**First question**  Did a later cumulative report overwrite the earlier execution?

~~~text
grep -F '39.02.06' evidence.tsv
broker=E1:30,E2:20 ledger=E2:20 key=order_id
~~~

> Interview opening • I would match individual fills before blaming a feed gap. Two distinct receipts collapsing onto one order key points to storage.

**Diagnosis in this case**  The writer keyed a fill row only by order, so the second fill replaced the first.

**Immediate response**  Verify both broker executions and account for 50 shares. Hold dependent allocations until repaired.

**Correction and validation**  Store immutable execution identities and rebuild the derived order totals. Reconcile both rows and late corrections.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We’re reconstructing the fill breakdown from broker records and checking the resulting position. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Why not insert 50 as another fill?

The existing 20 would be double counted. Preserve distinct economic events.

<a id="case-39-02-07"></a>

### 39.02.07 · Incorrect average price — what would you check and do next?

**Syllabus**  Incorrect average price

**Initial report**  The displayed average price is 11 for unequal fills.

**First question**  Was the average weighted by quantity and were costs included?

~~~text
grep -F '39.02.07' evidence.tsv
100@10 300@12 ui=11 fees=excluded
~~~

> Interview opening • I would recalculate from quantities and prices before testing fees. An equal-weight mean explains the difference in this gross display.

**Diagnosis in this case**  The display averaged two prices equally. Gross consideration 4,600 divided by 400 gives 11.50.

**Immediate response**  Communicate the verified weighted price and isolate incorrect reporting. Do not alter actual fills.

**Correction and validation**  Compute sums of quantity times price over valid fills divided by net applicable quantity. Test busts and zero quantity.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The quantity-weighted price is 11.50. We’re checking other affected averages before correcting the display. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Should a commission change this average?

Only if the displayed metric explicitly includes costs. Label gross fill price separately from net cost.

<a id="case-39-02-08"></a>

### 39.02.08 · Duplicate order — what would you check and do next?

**Syllabus**  Duplicate order

**Initial report**  A timeout is followed by two broker orders.

**First question**  Are these duplicate displays or two independent live instructions?

~~~text
grep -F '39.02.08' evidence.tsv
intent=I8 attempts=2 client_ids=A8,B8 broker_ids=71,72
~~~

> Interview opening • I would distinguish one displayed twice from two accepted instructions. Independent broker order IDs increase real exposure.

**Diagnosis in this case**  The retry allocated a fresh business identity after an uncertain outcome. Both orders were accepted.

**Immediate response**  Escalate the combined exposure and obtain authority for any cancellation. Check fills on both before acting.

**Correction and validation**  Reuse a durable intent key and look up status after timeout. Simulate response loss and verify one broker order.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • Two orders were accepted. The desk is reviewing live exposure and any required cancellations. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Why not remove the second row locally?

The external order can remain live. A local deletion also destroys recovery evidence.

<a id="case-39-02-09"></a>

### 39.02.09 · Overfilled order — what would you check and do next?

**Syllabus**  Overfilled order

**Initial report**  A parent of 1,000 shows 1,050 executed.

**First question**  Is this a repeated execution or real overfill across routes?

~~~text
grep -F '39.02.09' evidence.tsv
distinct_fills=A:600,B:450 previous_cancel_A=pending
~~~

> Interview opening • I would compare late executions with child cancellation times. A second valid fill during reallocation differs from a duplicated report.

**Diagnosis in this case**  Quantity was reallocated before cancellation was final. A late A fill pushed total execution 50 above the parent.

**Immediate response**  Stop further children, confirm all live exposure and escalate the 50-share excess to trading control. Do not place an offset without authority.

**Correction and validation**  Reserve pending-cancel quantities until terminal confirmation. Test simultaneous cross-route fills.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • Confirmed executions exceed the target by 50 units. The desk is managing the excess exposure. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Can the parent total simply be capped at 1,000?

No. Report actual executions and resolve any excess through authorized processes.

<a id="case-39-02-10"></a>

### 39.02.10 · Parent and child mismatch — what would you check and do next?

**Syllabus**  Parent and child mismatch

**Initial report**  The parent shows 200 filled while children show 350.

**First question**  Are all children linked to the active parent version?

~~~text
grep -F '39.02.10' evidence.tsv
A=200 B=150 B.parent=prior_version rollup=current_only
~~~

> Interview opening • I would rebuild all child links across amendments. A missing predecessor can make a correct broker total appear too large.

**Diagnosis in this case**  The aggregation excluded a valid child created before amendment.

**Immediate response**  Verify the stable parent lineage and prevent additional slicing on the understated total.

**Correction and validation**  Aggregate by durable lineage across versions. Test amendment with live children and confirm 350 counted once.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We’re checking the parent total against all child activity, including earlier versions. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Do cancelled children contribute fills?

Their confirmed historical executions still contribute even when no leaves remain.

<a id="case-39-02-11"></a>

### 39.02.11 · Broker shows Filled while OMS shows New — what would you check and do next?

**Syllabus**  Broker shows Filled while OMS shows New

**Initial report**  The broker reports Filled but the OMS still shows New.

**First question**  Did a stale status arrive after the fill or is the execution absent?

~~~text
grep -F '39.02.11' evidence.tsv
event_21=Filled event_20=New arrival_order=21,20 ledger_fill=100
~~~

> Interview opening • I would check for an absent fill and then a state regression. A recorded fill followed by an older version points to the display update order.

**Diagnosis in this case**  A late lower-version update regressed the local display after a complete fill.

**Immediate response**  Protect against rerouting and confirm final quantity and position independently.

**Correction and validation**  Apply version-aware transitions with explicit correction events. Replay both arrival orders and compare final state.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The broker reports a fill. We’re reconciling it and correcting the outdated order view. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Should all terminal states be immutable?

A legitimate bust or correction can change economics. Handle that through an authorized explicit transition.

<a id="case-39-02-12"></a>

### 39.02.12 · Incorrect order routing — what would you check and do next?

**Syllabus**  Incorrect order routing

**Initial report**  A limit order reaches venue Y instead of restricted venue X.

**First question**  Was the constraint lost before route evaluation or ignored by the rule?

~~~text
grep -F '39.02.12' evidence.tsv
intent.allowed=X normalized.allowed=empty rule=default_Y
~~~

> Interview opening • I would compare the original venue restriction with the final serialized order. A missing restriction changes the investigation from venue choice to control failure.

**Diagnosis in this case**  The adapter dropped the venue restriction and treated missing eligibility as unrestricted.

**Immediate response**  Isolate the mapping and obtain broker status for affected live orders. Alert trading and control owners.

**Correction and validation**  Require explicit eligible venues and fail closed on missing constraints. Verify both route selection and outbound destination.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We’ve paused the affected routing rule while we verify venue compliance and outstanding orders. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Can a better execution price justify the route?

Price alone cannot override a client instruction or mandatory eligibility rule.

<a id="case-39-02-13"></a>

### 39.02.13 · Incorrect account — what would you check and do next?

**Syllabus**  Incorrect account

**Initial report**  The confirmation references the wrong client account.

**First question**  Where did the account first differ from approved intent?

~~~text
grep -F '39.02.13' evidence.tsv
intent=A9 mapper=A9 outbound_tag1=B9 broker=B9
~~~

> Interview opening • I would compare the account before and after broker mapping. A correct original followed by an override rules out an entry mistake.

**Diagnosis in this case**  A broker-specific override replaced the correct account during serialization.

**Immediate response**  Stop affected activity and escalate to operations and compliance. Preserve both original and external records without manual relabeling.

**Correction and validation**  Correct scoped mapping and test cross-account denials. Validate any approved correction through settlement records.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The transmitted account differed from the original instruction. We’ve escalated for a controlled review. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Why is editing the blotter inadequate?

Broker books, custody, reporting and entitlement history could still refer to the wrong account.

<a id="case-39-02-14"></a>

### 39.02.14 · Incorrect broker selection — what would you check and do next?

**Syllabus**  Incorrect broker selection

**Initial report**  The venue is correct but the selected broker violates the mandate.

**First question**  Was the broker allowed before scoring began?

~~~text
grep -F '39.02.14' evidence.tsv
allowed=B1 candidates=B1,B2 winner=B2 sort=lowest_cost
~~~

> Interview opening • I would reproduce eligibility independently of price ranking. A cheaper broker can still be ineligible for this mandate.

**Diagnosis in this case**  Cost ranking ran over every broker before the eligibility filter.

**Immediate response**  Hold the affected policy and confirm any executed instructions with the desk. Avoid automatic reroute of live orders.

**Correction and validation**  Filter eligibility first, then rank. Test a cheaper ineligible broker and an empty eligible set.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • Broker selection is under review. We’re confirming eligibility before this route is used again. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  What if no eligible broker remains?

Reject or hold under policy and seek authorized instruction. Never silently widen the mandate.

<a id="case-39-02-15"></a>

### 39.02.15 · Missing allocations — what would you check and do next?

**Syllabus**  Missing allocations

**Initial report**  Executed quantity is 1,000 but allocations total 900.

**First question**  Is the remainder unallocated or did a downstream account reject it?

~~~text
grep -F '39.02.15' evidence.tsv
A=600 B=300 C=100 rejected reason=inactive
~~~

> Interview opening • I would distinguish an unexecuted trade from an incomplete distribution. Accepted quantity by destination identifies the outstanding balance.

**Diagnosis in this case**  The inactive destination left a 100-share allocation break.

**Immediate response**  Hold final certification, locate the approved allocation instruction and escalate before the cutoff.

**Correction and validation**  Validate eligible destination accounts before publication. Correct under approval and match all 1,000 to confirmations.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The trade has a 100-share allocation difference. We’re checking the permitted destination. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Can the remainder be assigned pro rata?

Only under authorized allocation instructions. Convenience cannot determine beneficial ownership.

<a id="case-39-02-16"></a>

### 39.02.16 · Incorrect position — what would you check and do next?

**Syllabus**  Incorrect position

**Initial report**  A position is 80 shares too high after a trade bust.

**First question**  Was the original posting reversed on the correct account and date?

~~~text
grep -F '39.02.16' evidence.tsv
opening=500 buy_E1=80 bust_ref=E1 projection=580 ledger=500
~~~

> Interview opening • I would compare the signed event stream with the position view. A reversal in the ledger alone shows why replaying another trade would be wrong.

**Diagnosis in this case**  The position projection ignored the reversal while the ledger applied it.

**Immediate response**  Use the verified 500 for controlled risk decisions and isolate the stale view. Avoid reversing the ledger twice.

**Correction and validation**  Implement referenced reversals in the projection and test duplicate busts. Verify projection and ledger agree.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The position display is missing a reversal. We’re reconciling the affected balance. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  What if the reversal arrives before E1?

Park it under the original reference and reconcile the missing predecessor before publishing.

<a id="case-39-02-17"></a>

### 39.02.17 · Incorrect P&L — what would you check and do next?

**Syllabus**  Incorrect P&L

**Initial report**  The desk sees positive P&L on a losing short position.

**First question**  Are quantity sign, currency, mark and valuation time aligned?

~~~text
grep -F '39.02.17' evidence.tsv
short=100 entry=50 mark=52 ui=+200 costs=0
~~~

> Interview opening • I would hold the mark and currency constant and recompute with the signed position. That isolates direction from price-feed error.

**Diagnosis in this case**  The view used absolute quantity. Signed quantity −100 times a price increase of 2 gives −200.

**Immediate response**  Flag affected valuations and verify positions and marks before users rely on the report.

**Correction and validation**  Preserve side in signed exposure and test long, short, partial close and currency conversion cases.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • A short position was displayed with the wrong profit direction. We’re checking related totals. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Do borrow charges improve short P&L?

A payable borrow charge reduces net performance. Keep gross market movement separate from financing.

<a id="case-39-02-18"></a>

### 39.02.18 · Trade reconciliation break — what would you check and do next?

**Syllabus**  Trade reconciliation break

**Initial report**  Reconciliation finds equal quantities but a cash difference of 25.

**First question**  Do both sources use gross or net proceeds for the same execution?

~~~text
grep -F '39.02.18' evidence.tsv
sell=100@20 internal=2000 broker=1975 fee=25
~~~

> Interview opening • I would align currency, fees and settlement basis before alleging a missing trade. A difference equal to documented costs supports a basis mismatch.

**Diagnosis in this case**  A gross internal trade amount was compared with net broker proceeds.

**Immediate response**  Document the break and verify the fee schedule. Avoid creating an artificial trade adjustment.

**Correction and validation**  Reconcile gross, fee and net legs separately. Test 2,000 minus 25 equals 1,975 and check the posting account.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We’re reconciling the gross trade amount with the broker’s proceeds after charges. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Does equal net cash prove all trades matched?

No. Offsetting misbookings can net to the same amount. Compare scoped execution populations too.

### Quick revision

Join the intent, accepted amendments, executions and broker state. Compare the authoritative journal with the component serving the reported value.

### Solved practice

**The user has a receipt but the broker sees no order. Did the instruction leave the OMS or only enter its journal?**

Hint — Q1 state=ACCEPTED outbox=READY consumer=paused outbound_count=0

**Solution**  A paused relay left the command durable but unsent. Verify all outbound paths and any expiry before resuming. Do not submit a fresh order for the same intent. Monitor oldest unpublished intent and restore the relay with idempotent dispatch. Verify broker receipt once.

**Reconciliation finds equal quantities but a cash difference of 25. Do both sources use gross or net proceeds for the same execution?**

Hint — sell=100@20 internal=2000 broker=1975 fee=25

**Solution**  A gross internal trade amount was compared with net broker proceeds. Document the break and verify the fee schedule. Avoid creating an artificial trade adjustment. Reconcile gross, fee and net legs separately. Test 2,000 minus 25 equals 1,975 and check the posting account.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [SEC Investor.gov — Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)

---

<a id="ch-39-03"></a>

## 39.03  Market Data Scenarios

An apparently plausible quote can be more dangerous than a blank screen. Establish source, listing, age, entitlement and sequence continuity before relying on it. Compare source, receiver and client timestamps for one instrument. Check venue state and sequence continuity against a healthy receiver. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-03-01"></a>

### 39.03.01 · Stale market data — what would you check and do next?

**Syllabus**  Stale market data

**Initial report**  Quotes look unchanged despite an active market.

**First question**  Are source events missing or is a downstream publisher frozen?

~~~text
grep -F '39.03.01' evidence.tsv
feed_age=12ms cache_age=64s publisher_offset=stalled
~~~

> Interview opening • I would compare exchange age with the last published update. Fresh inputs and an old cache isolate the distribution path.

**Diagnosis in this case**  A stuck publisher left the cache stale while the input remained current.

**Immediate response**  Mark prices stale and hold dependent automated decisions under policy. Use only an approved alternate.

**Correction and validation**  Recover the publisher from a consistent snapshot and monitor source-to-display age. Verify fresh quotes at the client.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The displayed price is stale. We’re restoring publication and checking quote age. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why not refresh the browser?

It reloads the same stale cache.

<a id="case-39-03-02"></a>

### 39.03.02 · Missing instrument prices — what would you check and do next?

**Syllabus**  Missing instrument prices

**Initial report**  Only a newly listed instrument has no price.

**First question**  Is the source silent or is the subscription absent from the active set?

~~~text
grep -F '39.03.02' evidence.tsv
reference_added=08:59 snapshot_cutoff=08:45 subscribed=false
~~~

> Interview opening • I would compare listing time against the subscription snapshot. An instrument never requested differs from an inactive market.

**Diagnosis in this case**  The daily subscription build excluded a late listing.

**Immediate response**  Alert the desk and request an authorized incremental subscription. Avoid substituting a similar ticker.

**Correction and validation**  Refresh on reference changes and validate initial snapshot plus subsequent updates for new listings.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The new listing was missing from the subscription set. We’re validating coverage. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  What if the venue has no trades yet?

Check book quotes, listing status and feed control messages. No trade alone does not establish failure.

<a id="case-39-03-03"></a>

### 39.03.03 · Market data delay — what would you check and do next?

**Syllabus**  Market data delay

**Initial report**  Quotes arrive three seconds late every opening minute.

**First question**  Is latency already present at receipt or introduced locally?

~~~text
grep -F '39.03.03' evidence.tsv
source_to_receive=4ms receive_to_publish=3010ms backlog=42000
~~~

> Interview opening • I would compare incoming age with normalization queue age. Local growth under a timely source points to processing capacity.

**Diagnosis in this case**  Local normalization fell behind the opening burst.

**Immediate response**  Protect critical subscriptions and mark delayed values. Avoid pretending queued old quotes are current.

**Correction and validation**  Profile the slow stage and capacity-test peak bursts. Verify queue drain and tail age against the display objective.

**Escalation**  Involve the market data owner and affected desk.

> Client update • Opening volumes delayed local price processing. We’re checking how far the feed is behind. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Can you drop old messages?

Only where a complete replacement is valid. A delta-based book requires continuity or a fresh snapshot.

<a id="case-39-03-04"></a>

### 39.03.04 · Incorrect bid or ask — what would you check and do next?

**Syllabus**  Incorrect bid or ask

**Initial report**  The best offer is displayed as the best bid.

**First question**  Was the wire side correct and which side changed on normalization?

~~~text
grep -F '39.03.04' evidence.tsv
source_side=offer decoded_side=bid price=101.25
~~~

> Interview opening • I would compare one raw side with its normalized value. Consistent inversion across instruments points away from an isolated bad quote.

**Diagnosis in this case**  A new feed adapter inverted its side enumeration.

**Immediate response**  Suspend the affected book and switch to an independently verified source where permitted.

**Correction and validation**  Correct the versioned field map, rebuild the book and test asymmetric bid and ask fixtures.

**Escalation**  Involve the market data owner and affected desk.

> Client update • Bid and offer labels may be reversed on this feed. We’ve flagged affected quotes for review. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why use asymmetric prices?

Equal values could conceal a swapped side during testing.

<a id="case-39-03-05"></a>

### 39.03.05 · Crossed market — what would you check and do next?

**Syllabus**  Crossed market

**Initial report**  The screen shows a bid of 101 and an ask of 100.

**First question**  Are both quotes current and from comparable venues and phases?

~~~text
grep -F '39.03.05' evidence.tsv
bid=X@13:30:04 ask=Y@13:29:54 Y_feed=stale
~~~

> Interview opening • I would compare the age of each side before calling a real cross. One expired quote makes the combined spread unreliable.

**Diagnosis in this case**  The consolidator combined a current bid with an expired ask.

**Immediate response**  Flag the composite invalid under the freshness rule. Do not infer an executable opportunity.

**Correction and validation**  Apply per-source freshness and phase checks. Validate against synchronized source books before restoring.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The displayed cross combines quotes from different times. We’re refreshing both sides. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Could a cross ever be genuine?

Yes. Separate venues and timing can create a transient cross. Investigate source eligibility and clocks before classifying it.

<a id="case-39-03-06"></a>

### 39.03.06 · Sequence gap — what would you check and do next?

**Syllabus**  Sequence gap

**Initial report**  The book handler receives sequence 504 after 501.

**First question**  Was the gap local or already present upstream?

~~~text
grep -F '39.03.06' evidence.tsv
channel=7 last=501 next=504 recovery=502,503 available
~~~

> Interview opening • I would exclude a sequence reset first. Two missing updates inside one epoch invalidate a book built only from later increments.

**Diagnosis in this case**  Two increments were missing on the primary path. The current book is incomplete.

**Immediate response**  Pause publication for the affected channel and buffer later updates within limits.

**Correction and validation**  Replay 502 and 503 then apply 504 once. Compare against an independent snapshot and monitor gap age.

**Escalation**  Involve the market data owner and affected desk.

> Client update • Two updates are missing. We’re rebuilding the book and verifying continuity. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  What if recovery history expired?

Load a consistent snapshot with known sequence and apply only the contiguous suffix.

<a id="case-39-03-07"></a>

### 39.03.07 · Packet loss — what would you check and do next?

**Syllabus**  Packet loss

**Initial report**  A feed loses packets on one host during bursts.

**First question**  Do other receivers miss the same sequence numbers?

~~~text
grep -F '39.03.07' evidence.tsv
receiver_A drops=800 receiver_B=0 switch_mirror=complete A_rx_overrun=800
~~~

> Interview opening • I would compare upstream and host counters over the same burst. A rising local drop counter narrows the loss to the receiver.

**Diagnosis in this case**  The host receive ring overflowed before processing consumed the burst.

**Immediate response**  Use the verified redundant path and recover missing updates. Avoid blanket buffer changes during the incident.

**Correction and validation**  Tune receive capacity and processing affinity in rehearsal. Test burst loss, sequence continuity and latency.

**Escalation**  Involve the market data owner and affected desk.

> Client update • One receiver dropped price updates. We’re checking independent coverage and rebuilding affected books. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why can a larger buffer be misleading?

It can reduce drops while increasing residence time and stale pricing.

<a id="case-39-03-08"></a>

### 39.03.08 · Feed handler failure — what would you check and do next?

**Syllabus**  Feed handler failure

**Initial report**  The feed process is alive but no subscriptions update.

**First question**  Is the decoder progressing or stuck on one input?

~~~text
grep -F '39.03.08' evidence.tsv
socket_bytes=rising decoded_count=flat repeated_schema_error=v5
~~~

> Interview opening • I would separate absent packets from unreadable packets. Consistent decoding errors beginning at a format change favor incompatibility.

**Diagnosis in this case**  A schema change left the decoder repeatedly rejecting incoming messages.

**Immediate response**  Isolate the affected channel. Use a compatible certified handler and discard invalid derived state.

**Correction and validation**  Add schema compatibility gates, parse-failure alerts and a snapshot rebuild test. Verify decoded sequence and prices.

**Escalation**  Involve the market data owner and affected desk.

> Client update • Messages are arriving in a format the current reader cannot process. We’re validating compatibility. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why does process monitoring miss this?

The process remains alive while useful work has stopped.

<a id="case-39-03-09"></a>

### 39.03.09 · Missing subscription — what would you check and do next?

**Syllabus**  Missing subscription

**Initial report**  Market data disappears only after reconnect.

**First question**  Did the new session restore the desired subscription set?

~~~text
grep -F '39.03.09' evidence.tsv
desired=240 active=0 login=OK restore_callback=skipped
~~~

> Interview opening • I would check subscription acknowledgements after reconnect. A healthy transport alone cannot confirm that instruments were requested again.

**Diagnosis in this case**  Session recovery restored transport but failed to reissue subscriptions.

**Immediate response**  Hold stale-dependent functions and request the approved subscription set once.

**Correction and validation**  Reconcile desired with acknowledged subscriptions after each reconnect. Require snapshots for all 240 before full readiness.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The feed reconnected, but some subscriptions did not resume. We’re checking the full instrument list. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  What if only 239 return?

Identify the missing instrument and its criticality. Keep its state unavailable and check denial or source status.

<a id="case-39-03-10"></a>

### 39.03.10 · Incorrect symbol mapping — what would you check and do next?

**Syllabus**  Incorrect symbol mapping

**Initial report**  Two listings share a ticker and users see the wrong currency.

**First question**  Which identifier and market select the actual listing?

~~~text
grep -F '39.03.10' evidence.tsv
input=ALD venue=Y expected=EUR lookup_key=ALD returned=X/USD
~~~

> Interview opening • I would join venue and listing identifiers before price comparison. A shared ticker can identify different securities.

**Diagnosis in this case**  A ticker-only cache key collapsed distinct listings.

**Immediate response**  Quarantine affected prices and orders. Confirm the correct listing independently.

**Correction and validation**  Include venue, instrument identity and effective version in cache keys. Invalidate old mappings and test both listings.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The displayed quote may belong to another listing. We’re verifying venue and instrument identity. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Would adding currency alone solve it?

Multiple listings can share currency. Use the agreed unique listing key.

<a id="case-39-03-11"></a>

### 39.03.11 · Market data entitlement issue — what would you check and do next?

**Syllabus**  Market data entitlement issue

**Initial report**  One team receives delayed prices while another receives live data.

**First question**  Is this an entitlement decision or transport lag?

~~~text
grep -F '39.03.11' evidence.tsv
profile=DELAYED_15M source_age=15m live_grant=absent
~~~

> Interview opening • I would compare rights before diagnosing a slow feed. A contractual delay should follow the user group across healthy devices.

**Diagnosis in this case**  The selected user group has only delayed rights.

**Immediate response**  Identify the approved entitlement and explain the delay. Avoid sharing another user’s real-time stream.

**Correction and validation**  Route valid changes through the permission owner and verify both permitted and restricted profiles after sync.

**Escalation**  Involve the market data owner and affected desk.

> Client update • This profile currently permits delayed prices. We’re verifying the approved data access. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why not grant temporary live data?

Market-data rights can be contractually constrained. An authorized approval is required.

<a id="case-39-03-12"></a>

### 39.03.12 · Incorrect corporate action adjustment — what would you check and do next?

**Syllabus**  Incorrect corporate action adjustment

**Initial report**  A two-for-one split leaves historical prices a quarter of their old value.

**First question**  Were vendor prices already adjusted before local processing?

~~~text
grep -F '39.03.12' evidence.tsv
raw_close=100 vendor_adjusted=50 display=25 local_factor=0.5
~~~

> Interview opening • I would compare raw, vendor-adjusted and locally adjusted series on the effective date. Two applications of one factor explain the discontinuity.

**Diagnosis in this case**  Both vendor and local systems applied the split factor.

**Immediate response**  Isolate affected history and derived analytics. Preserve original and adjusted series separately.

**Correction and validation**  Record adjustment basis and effective date. Apply once and verify historical price 50 with consistent quantity treatment.

**Escalation**  Involve the market data owner and affected desk.

> Client update • We identified a repeated split adjustment and are reconciling the historical series. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Should today’s raw trade prints be divided again?

No. Apply the selected historical basis only where required by the series contract.

### Quick revision

Compare source, receiver and client timestamps for one instrument. Check venue state and sequence continuity against a healthy receiver.

### Solved practice

**Quotes look unchanged despite an active market. Are source events missing or is a downstream publisher frozen?**

Hint — feed_age=12ms cache_age=64s publisher_offset=stalled

**Solution**  A stuck publisher left the cache stale while the input remained current. Mark prices stale and hold dependent automated decisions under policy. Use only an approved alternate. Recover the publisher from a consistent snapshot and monitor source-to-display age. Verify fresh quotes at the client.

**A two-for-one split leaves historical prices a quarter of their old value. Were vendor prices already adjusted before local processing?**

Hint — raw_close=100 vendor_adjusted=50 display=25 local_factor=0.5

**Solution**  Both vendor and local systems applied the split factor. Isolate affected history and derived analytics. Preserve original and adjusted series separately. Record adjustment basis and effective date. Apply once and verify historical price 50 with consistent quantity treatment.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)
- [FINRA / Corporate actions](https://syndication.finra.org/content/corporate-actions-public-companies-what-you-should-know)

---

<a id="ch-39-04"></a>

## 39.04  Linux Scenarios

Investigate a process without losing the only healthy route or overwriting the evidence. Commands in the sample output describe authorized read-only observations. Identify host, process start time and workload. Compare the last good interval with thread, filesystem or supervisor evidence and the application completion rate. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-04-01"></a>

### 39.04.01 · High CPU — what would you check and do next?

**Syllabus**  High CPU

**Initial report**  One gateway core stays busy while throughput falls.

**First question**  Which thread is runnable and does its work advance?

~~~text
grep -F '39.04.01' evidence.tsv
top -H -p 4201 → tid 4242 99% CPU, repeated empty polls, completed=0
~~~

> Interview opening • I would compare CPU with completed work. A hot thread repeatedly polling an empty queue suggests spinning rather than useful throughput.

**Diagnosis in this case**  A retry loop spins on an empty queue rather than blocking.

**Immediate response**  Preserve a short authorized profile and isolate the affected worker if redundancy is verified. Avoid stopping the only session owner.

**Correction and validation**  Use a blocking wait or bounded backoff. Verify idle CPU falls and wake-up latency passes burst tests.

**Escalation**  Involve the service owner and platform on-call.

> Client update • One process is using capacity without progressing. We’re protecting order processing while we isolate it. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Does 100% always mean the whole machine is saturated?

A single thread can consume one logical CPU while other cores are idle.

<a id="case-39-04-02"></a>

### 39.04.02 · High memory — what would you check and do next?

**Syllabus**  High memory

**Initial report**  Memory usage rises as the opening queue grows.

**First question**  Are bytes retained after the queue drains?

~~~text
grep -F '39.04.02' evidence.tsv
/proc/4201/status VmRSS=4GiB queue=900k drained_RSS=720MiB
~~~

> Interview opening • I would plot memory against retained work and remeasure after drain. A falling baseline weakens the leak hypothesis.

**Diagnosis in this case**  Queued payloads explain the transient growth in this run. A permanent leak is not established.

**Immediate response**  Bound admission and protect cancel capacity. Do not drop acknowledged orders to free memory.

**Correction and validation**  Budget bytes per queue item and monitor age and resident memory together. Repeat equal load and drain cycles.

**Escalation**  Involve the service owner and platform on-call.

> Client update • Queued work increased memory use. We’re monitoring the backlog and checking processing times as it clears. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why might RSS stay above baseline?

Allocator arenas, shared mappings and caches can retain pages even after logical objects are freed.

<a id="case-39-04-03"></a>

### 39.04.03 · Memory leak — what would you check and do next?

**Syllabus**  Memory leak

**Initial report**  Each completed batch raises the idle memory floor.

**First question**  Does retained live memory grow after equal work and cleanup?

~~~text
grep -F '39.04.03' evidence.tsv
heap profile live_after_drain=80,120,160MiB retained_owner=completed_jobs
~~~

> Interview opening • I would compare retained references after equal completed batches. Growth in a registry of finished jobs outlasting the queue supports a leak.

**Diagnosis in this case**  The completed-job registry retained references after processing ended.

**Immediate response**  Collect bounded evidence. Rotate a drained replica under approval before exhaustion, preserving checkpoints.

**Correction and validation**  Expire entries under a tested retention policy. Run a soak and compare live objects after multiple drains.

**Escalation**  Involve the service owner and platform on-call.

> Client update • Completed jobs are still consuming memory. We’re controlling load while the cleanup issue is corrected. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Can a leak be reachable?

Yes. A container can retain objects indefinitely even when a tool classifies them as reachable.

<a id="case-39-04-04"></a>

### 39.04.04 · Disk full — what would you check and do next?

**Syllabus**  Disk full

**Initial report**  The order journal reports no space left.

**First question**  Is the filesystem out of blocks, inodes or a quota?

~~~text
grep -F '39.04.04' evidence.tsv
df -h /srv/journal → 100% used; df -i → 16% used
~~~

> Interview opening • I would check the actual journal mount for free blocks and file entries. The failed writes coincide with diagnostic growth on that mount.

**Diagnosis in this case**  Journal storage exhausted its data blocks during unbounded diagnostic logging.

**Immediate response**  Protect persistence and hold unsafe intake. Use approved capacity or retention procedures without deleting business evidence.

**Correction and validation**  Separate diagnostic quotas, rotate logs and forecast time to full. Validate a durable order write and replay checkpoint.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The service cannot safely record further activity on this path. We’re restoring storage headroom and checking accepted work. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why might deleting one file fail to free space?

An open descriptor can retain an unlinked file. Identify the owner and arrange controlled reopening.

<a id="case-39-04-05"></a>

### 39.04.05 · Inode exhaustion — what would you check and do next?

**Syllabus**  Inode exhaustion

**Initial report**  A batch cannot create files despite 30 GB free.

**First question**  Are file metadata slots exhausted?

~~~text
grep -F '39.04.05' evidence.tsv
df -i /srv/batch → IUse%=100%; df -h → 54% used
~~~

> Interview opening • I would look beyond free bytes. File creation can fail when every file entry is occupied even though existing files can still grow.

**Diagnosis in this case**  Millions of small temporary files consumed the available inodes.

**Immediate response**  Stop the faulty producer and inventory ownership and retention before approved cleanup.

**Correction and validation**  Bound temporary file creation and monitor free inodes. Confirm new files can be created and output totals match.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The service has run out of capacity for new files. We’re clearing eligible temporary data and checking affected tasks. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Will adding free bytes always help?

No. Filesystem format and inode allocation policy determine whether new inodes become available.

<a id="case-39-04-06"></a>

### 39.04.06 · High I/O wait — what would you check and do next?

**Syllabus**  High I/O wait

**Initial report**  Acknowledgement latency rises while CPU reports high I/O wait.

**First question**  Which device shows queueing and which business operation blocks?

~~~text
grep -F '39.04.06' evidence.tsv
iostat -xz 1 3 → await=85ms aqu-sz=48; fsync p99=190ms
~~~

> Interview opening • I would compare journal flush times with the archive job’s start and stop. A busy shared device can delay commits even with idle CPU.

**Diagnosis in this case**  A simultaneous archive scan contended with synchronous journal flushes on a shared volume.

**Immediate response**  Reschedule noncritical I/O with approval. Keep durability guarantees intact.

**Correction and validation**  Isolate archive traffic and capacity-test concurrent I/O. Verify flush latency and pending order age fall.

**Escalation**  Involve the service owner and platform on-call.

> Client update • A competing storage task is delaying confirmations. We’re checking the outstanding queue and commit times. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Does iowait identify the failing disk?

No. It is a CPU accounting signal. Correlate device, process and application evidence.

<a id="case-39-04-07"></a>

### 39.04.07 · File descriptor exhaustion — what would you check and do next?

**Syllabus**  File descriptor exhaustion

**Initial report**  New client connections fail after repeated reconnects.

**First question**  Is the failure process-local or system-wide?

~~~text
grep -F '39.04.07' evidence.tsv
/proc/4201/limits Max open files=4096; open=4095; accept=EMFILE
~~~

> Interview opening • I would compare live connections with open socket handles across reconnects. Handles growing faster than active peers indicate failed cleanup.

**Diagnosis in this case**  A reconnect path retained socket descriptors until the process limit was reached.

**Immediate response**  Protect existing traffic, capture descriptor classes and drain an affected instance if authorized.

**Correction and validation**  Close sockets on all completion paths. Test repeated reconnects and verify descriptor count returns to baseline.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The service cannot open further connections on one instance. We’re checking remaining capacity and existing sessions. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why not just raise the limit?

It can buy time but leaves unbounded growth and may move failure to a shared system resource.

<a id="case-39-04-08"></a>

### 39.04.08 · Application not starting — what would you check and do next?

**Syllabus**  Application not starting

**Initial report**  The unit exits immediately after an environment refresh.

**First question**  Did the binary launch or fail a configuration precondition?

~~~text
grep -F '39.04.08' evidence.tsv
systemctl status adapter → exit=2; journalctl -u adapter -n 20 → missing ROUTE_PROFILE
~~~

> Interview opening • I would find the first startup failure. A missing setting before initialization is more relevant than later failed readiness checks.

**Diagnosis in this case**  The new unit omitted a required nonsecret setting before service initialization.

**Immediate response**  Pause restart churn. Restore the approved configuration version after checking the target environment.

**Correction and validation**  Validate required keys before deployment and test startup with the real service identity. Confirm readiness and role.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The new instance failed a startup check. We’re verifying the required configuration before admitting traffic. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why does launching from a shell work?

Interactive shells may provide different variables, paths, permissions and working directories.

<a id="case-39-04-09"></a>

### 39.04.09 · Application crash — what would you check and do next?

**Syllabus**  Application crash

**Initial report**  A parser exits on one incoming message shape.

**First question**  Is the event a supervisor stop, signal or explicit validation exit?

~~~text
grep -F '39.04.09' evidence.tsv
coredumpctl info 4201 → SIGABRT; invariant=field_count; build=B9
~~~

> Interview opening • I would compare the same approved fixture across builds. Failure in the candidate at a specific parsing step separates a regression from general overload.

**Diagnosis in this case**  An unsupported optional group triggered an assertion in the candidate parser.

**Immediate response**  Isolate the incompatible build and preserve a redacted fixture and matching artifacts. Resolve external message state.

**Correction and validation**  Handle the agreed group explicitly and reject unsupported input safely. Replay the fixture and normal controls under tests.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The new version stopped on a particular message format. We’re isolating that version and verifying affected work. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Does the top abort frame identify the bad field?

No. Inspect the application caller, validation context and original agreed input.

<a id="case-39-04-10"></a>

### 39.04.10 · Application hang — what would you check and do next?

**Syllabus**  Application hang

**Initial report**  All order handlers appear alive but completion is flat.

**First question**  Are workers waiting on a dependency or on each other?

~~~text
grep -F '39.04.10' evidence.tsv
thread samples → A owns L1 waits L2; B owns L2 waits L1; no timeouts
~~~

> Interview opening • I would sample thread ownership twice. A stable circular wait differs from slow progress behind one long operation.

**Diagnosis in this case**  The repeated ownership cycle shows a two-lock deadlock.

**Immediate response**  Contain new work, preserve evidence and transfer service only after fencing. A blind restart loses the lock evidence.

**Correction and validation**  Enforce one lock order and remove nested callbacks. Force the two-thread interleaving in a regression test.

**Escalation**  Involve the service owner and platform on-call.

> Client update • Two processing tasks are blocking each other. We’re assessing outstanding instructions before recovery. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Do two futex waits establish deadlock?

No. Identify the awaited objects, owners, lack of progress and actual cycle.

<a id="case-39-04-11"></a>

### 39.04.11 · Zombie processes — what would you check and do next?

**Syllabus**  Zombie processes

**Initial report**  Defunct worker entries accumulate every minute.

**First question**  Are the children executing or waiting to be reaped?

~~~text
grep -F '39.04.11' evidence.tsv
ps -eo pid,ppid,stat,comm → 702 401 Z worker; parent 401 active
~~~

> Interview opening • I would check whether these processes can still run. Exited children awaiting collection consume process entries without doing new work.

**Diagnosis in this case**  Exited children remain because the supervisor did not collect their status.

**Immediate response**  Assess PID headroom and protect the running parent. Sending a signal to a dead child cannot reap it.

**Correction and validation**  Correct parent wait handling or use a suitable init. Verify repeated worker exits no longer grow the zombie count.

**Escalation**  Involve the service owner and platform on-call.

> Client update • A background supervisor is retaining completed tasks. We’re checking capacity for new jobs. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  What resource remains in use?

Kernel process metadata and a PID remain until collection, even though ordinary execution has ended.

<a id="case-39-04-12"></a>

### 39.04.12 · Permission denied — what would you check and do next?

**Syllabus**  Permission denied

**Initial report**  A service can read its config manually but not under the unit.

**First question**  Which identity and path component denies access?

~~~text
grep -F '39.04.12' evidence.tsv
namei -l /srv/app/profile → parent mode 0700 owner deploy; unit user adapter
~~~

> Interview opening • I would inspect each parent directory as the service identity. Readable file permissions alone do not guarantee the process can reach the file.

**Diagnosis in this case**  The service user lacks search permission on an ancestor directory.

**Immediate response**  Request the narrow approved group or path correction. Keep sensitive config protected.

**Correction and validation**  Validate effective access and confinement policy during deployment. Verify startup as the intended identity.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The service cannot access a required file. We’re restoring the approved access for that service only. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Would file read permission alone suffice?

Every directory in the path also requires traversal permission and other policy can still deny access.

<a id="case-39-04-13"></a>

### 39.04.13 · Port already in use — what would you check and do next?

**Syllabus**  Port already in use

**Initial report**  A restart fails with address already in use.

**First question**  Which process owns the target listener and is it still serving?

~~~text
grep -F '39.04.13' evidence.tsv
ss -ltnp → 127.0.0.1:9100 pid=405 old-adapter; new pid=507
~~~

> Interview opening • I would establish who owns the listener before changing anything. The previous instance may still serve active sessions.

**Diagnosis in this case**  The old instance never completed its drain and still owns the port.

**Immediate response**  Confirm writer identity and active sessions before changing anything. Avoid terminating an unknown listener.

**Correction and validation**  Serialize shutdown and startup, verify port release and check one healthy listener after transfer.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The previous instance still owns the connection. We’re checking outstanding traffic before transfer. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Can a different local bind address matter?

Yes. Wildcard and specific address bindings can overlap. Check family, address and socket options.

<a id="case-39-04-14"></a>

### 39.04.14 · Missing shared library — what would you check and do next?

**Syllabus**  Missing shared library

**Initial report**  One new node fails before main with a loader error.

**First question**  Which runtime dependency does the exact binary require?

~~~text
grep -F '39.04.14' evidence.tsv
readelf -d ./adapter → NEEDED libroute.so.3; image manifest contains .2 only
~~~

> Interview opening • I would compare the version requested by the binary with the packaged runtime. A similarly named file does not guarantee compatibility.

**Diagnosis in this case**  The release image omitted the required ABI version.

**Immediate response**  Withdraw the broken image and restore an approved compatible artifact. Avoid arbitrary symlinks between versions.

**Correction and validation**  Package runtime dependencies together and add clean-image startup checks. Verify actual loaded identities.

**Escalation**  Involve the service owner and platform on-call.

> Client update • A required software component is missing from the release. We’re verifying a corrected package. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why can a successful compile miss this?

The build host had the library. The runtime filesystem was built separately.

<a id="case-39-04-15"></a>

### 39.04.15 · OOM killer — what would you check and do next?

**Syllabus**  OOM killer

**Initial report**  A container exits 137 during replay.

**First question**  Was it killed by memory enforcement or by a shutdown timeout?

~~~text
grep -F '39.04.15' evidence.tsv
memory.events oom_kill=3→4; supervisor reason=OOMKilled; snapshot buffer doubled
~~~

> Interview opening • I would correlate the exit with memory-controller events. A forced termination alone cannot distinguish a memory limit from an operator stop.

**Diagnosis in this case**  The cgroup terminated the process after a replay memory burst.

**Immediate response**  Keep the last healthy capacity and bound replay concurrency. Verify outstanding acknowledgements before restarting.

**Correction and validation**  Stream the snapshot in bounded chunks and test peak memory with headroom. Check the kill counter stays stable.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The recovery workload exceeded one instance’s memory limit. We’re checking its last confirmed processing point. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Is 137 sufficient proof?

No. Other SIGKILL sources produce the same conventional status.

<a id="case-39-04-16"></a>

### 39.04.16 · Core dump generated — what would you check and do next?

**Syllabus**  Core dump generated

**Initial report**  A core appears after the adapter terminated and a replacement is ready.

**First question**  Is this dump complete and tied to the process that actually failed?

~~~text
grep -F '39.04.16' evidence.tsv
coredumpctl info → boot=B1 pid=808 signal=SIGSEGV; matching stack=lookup; record absent
~~~

> Interview opening • I would match the snapshot to the exact build and trace the first invalid access. The dump tells us where to investigate, while the missing reference explains this failure.

**Diagnosis in this case**  The matched fixture dereferenced a missing instrument record. Core creation is a diagnostic consequence.

**Immediate response**  Restrict the dump, preserve matching symbols and route affected instruments through approved controls. Avoid broad attachment sharing.

**Correction and validation**  Validate absent mappings before use. Reproduce with sanitized data and verify explicit rejection instead of termination.

**Escalation**  Involve the service owner and platform on-call.

> Client update • A missing instrument record interrupted processing. We’re verifying the affected instruments and any unfinished work. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  What if the symbols are from a newer build?

Do not report an exact source line. Recover the matching binaries and symbols or qualify the conclusion.

### Quick revision

Identify host, process start time and workload. Compare the last good interval with thread, filesystem or supervisor evidence and the application completion rate.

### Solved practice

**One gateway core stays busy while throughput falls. Which thread is runnable and does its work advance?**

Hint — top -H -p 4201 → tid 4242 99% CPU, repeated empty polls, completed=0

**Solution**  A retry loop spins on an empty queue rather than blocking. Preserve a short authorized profile and isolate the affected worker if redundancy is verified. Avoid stopping the only session owner. Use a blocking wait or bounded backoff. Verify idle CPU falls and wake-up latency passes burst tests.

**A core appears after the adapter terminated and a replacement is ready. Is this dump complete and tied to the process that actually failed?**

Hint — coredumpctl info → boot=B1 pid=808 signal=SIGSEGV; matching stack=lookup; record absent

**Solution**  The matched fixture dereferenced a missing instrument record. Core creation is a diagnostic consequence. Restrict the dump, preserve matching symbols and route affected instruments through approved controls. Avoid broad attachment sharing. Validate absent mappings before use. Reproduce with sanitized data and verify explicit rejection instead of termination.

### Further reading

- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [Linux / CPU counters and I/O wait limits](https://man7.org/linux/man-pages/man5/proc_stat.5.html)
- [Linux kernel / Control groups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [GDB — Backtraces](https://sourceware.org/gdb/download/onlinedocs/gdb.html/Backtrace.html)
- [Linux man-pages — Core dump policy](https://man7.org/linux/man-pages/man5/core.5.html)
- [systemd / Service units and restart policy](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)

---

<a id="ch-39-05"></a>

## 39.05  Database Scenarios

Decide whether data was committed, whether a reader can see it and whether a query changed its meaning. Query fragments illustrate bounded investigations on a training schema. Confirm the writer, transaction boundary and read source. Compare a scoped example with independent records before proposing any repair. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-05-01"></a>

### 39.05.01 · Slow queries — what would you check and do next?

**Syllabus**  Slow queries

**Initial report**  Order-history search slows after a new filter.

**First question**  Did rows examined or lock wait grow first?

~~~text
grep -F '39.05.01' evidence.tsv
EXPLAIN SELECT id FROM orders WHERE desk=7 ORDER BY created DESC LIMIT 20 → scan 2M rows, filesort
~~~

> Interview opening • I would compare time waiting for locks with rows actually examined. Scanning and sorting a large set for a small result points to the access path.

**Diagnosis in this case**  The chosen path scans and sorts a large population to return 20 rows.

**Immediate response**  Limit expensive reports and protect transactional capacity. Avoid unbounded profiling on the primary.

**Correction and validation**  Evaluate an index on desk and created against realistic data. Compare examined rows, latency and write overhead.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The lookup is processing far more records than it returns. We’re checking a narrower query and monitoring response times. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Does filesort necessarily mean disk I/O?

No. It identifies an extra sorting operation that can remain in memory.

<a id="case-39-05-02"></a>

### 39.05.02 · Deadlocks — what would you check and do next?

**Syllabus**  Deadlocks

**Initial report**  Two position updates intermittently fail together.

**First question**  Do the transactions form a cycle or a one-way wait?

~~~text
grep -F '39.05.02' evidence.tsv
SHOW ENGINE INNODB STATUS → T1 holds A waits B, T2 holds B waits A, victim T2
~~~

> Interview opening • I would draw the wait graph. Two transactions holding and requesting each other’s rows explain an abort that simple contention cannot.

**Diagnosis in this case**  Transactions acquired account rows in opposite order. The engine aborted a victim to break the cycle.

**Immediate response**  Confirm the rollback boundary and retry only the complete safe transaction with a bounded policy.

**Correction and validation**  Acquire rows in deterministic order, keep transactions short and test concurrent opposite transfers.

**Escalation**  Involve the database owner and the affected business service.

> Client update • Conflicting updates caused one transaction to stop. We’re verifying the committed outcome before any retry. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Should you repeat just the failed statement?

For an InnoDB deadlock victim the transaction rolls back. Reconstruct the complete intended transaction with idempotent effects.

<a id="case-39-05-03"></a>

### 39.05.03 · Lock wait timeout — what would you check and do next?

**Syllabus**  Lock wait timeout

**Initial report**  A settlement update returns a lock wait timeout.

**First question**  Is a long transaction holding the row without a cycle?

~~~text
grep -F '39.05.03' evidence.tsv
SELECT * FROM performance_schema.data_lock_waits LIMIT 5 → blocker=71 age=480s idle_in_tx=true
~~~

> Interview opening • I would find the lock owner and transaction age. One idle holder with a chain of waiters differs from a circular dependency.

**Diagnosis in this case**  An idle transaction kept a lock beyond the waiting statement’s deadline.

**Immediate response**  Contact the owner and review transaction scope before approved intervention. Check what remains open in the waiting session.

**Correction and validation**  Bound transaction lifetimes and guarantee cleanup on exception. Confirm lock release and one correct update.

**Escalation**  Involve the database owner and the affected business service.

> Client update • A pending update is blocked by an earlier transaction. We’re coordinating with its owner and checking affected records. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Does a timeout always roll back the entire InnoDB transaction?

No. By default a lock wait timeout usually rolls back the waiting statement. Check settings and explicitly manage the transaction.

<a id="case-39-05-04"></a>

### 39.05.04 · Connection exhaustion — what would you check and do next?

**Syllabus**  Connection exhaustion

**Initial report**  The API waits for database connections while the database appears healthy.

**First question**  Is the server at capacity or are local clients holding the pool?

~~~text
grep -F '39.05.04' evidence.tsv
pool=40/40 waiters=62 server_connections=115/500 oldest_checkout=900s
~~~

> Interview opening • I would compare the application’s free slots with database session headroom. Connections held during external calls exhaust the application first.

**Diagnosis in this case**  A handler kept connections through external waits, exhausting the application pool.

**Immediate response**  Bound intake and free resources through approved application recovery. Avoid multiplying pools blindly.

**Correction and validation**  Scope checkout to database work, add checkout deadlines and test dependency stalls. Verify waiters fall.

**Escalation**  Involve the database owner and the affected business service.

> Client update • Requests are waiting for an application connection. We’re limiting new demand and checking earlier requests. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why can more database connections hurt?

They can increase memory and lock contention while the original holding pattern persists.

<a id="case-39-05-05"></a>

### 39.05.05 · Database unavailable — what would you check and do next?

**Syllabus**  Database unavailable

**Initial report**  Every write fails immediately after a planned role switch.

**First question**  Does the endpoint still lead to an old or read-only instance?

~~~text
grep -F '39.05.05' evidence.tsv
SELECT @@hostname, @@read_only → previous-primary,1; writer endpoint changed
~~~

> Interview opening • I would compare the endpoint used by existing sessions with the current writer. A healthy new connection would not clear a stale pool.

**Diagnosis in this case**  Persistent connections remained pinned to a demoted node.

**Immediate response**  Verify current leadership and contain retries. Resolve ambiguous commits before reconnecting clients.

**Correction and validation**  Refresh writer discovery and pool lifecycle on failover. Verify one controlled write and readback under authorization.

**Escalation**  Involve the database owner and the affected business service.

> Client update • Some requests were still directed at the former database server. We’re checking write outcomes as connections move. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why not disable read-only on the old node?

It could create competing writers and divergent histories.

<a id="case-39-05-06"></a>

### 39.05.06 · Replication lag — what would you check and do next?

**Syllabus**  Replication lag

**Initial report**  A just-accepted order looks absent in the reporting API.

**First question**  Has the read replica applied the transaction?

~~~text
grep -F '39.05.06' evidence.tsv
writer_watermark=1209 replica_applied=1191 Q6 commit=1207
~~~

> Interview opening • I would compare the commit position with the reader’s applied point. A record ahead of that point is temporarily invisible on the reader.

**Diagnosis in this case**  The report reads a lagging replica. The committed order is ahead of its applied position.

**Immediate response**  Use an authoritative status lookup for decisions. Prevent a duplicate submission.

**Correction and validation**  Route critical read-after-write requests by version or wait within a budget. Recheck after application reaches 1207.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The order is recorded on the primary system. Reporting is behind and we’re checking when it catches up. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  What if replica lag in seconds shows zero?

Check the actual transaction position, replication state and measurement freshness.

<a id="case-39-05-07"></a>

### 39.05.07 · Missing records — what would you check and do next?

**Syllabus**  Missing records

**Initial report**  The application log records saving Q7 but the order never appears.

**First question**  Was there a commit after that log message?

~~~text
grep -F '39.05.07' evidence.tsv
transaction trace → INSERT Q7, downstream validation error, ROLLBACK
~~~

> Interview opening • I would compare the application log with the transaction outcome. An attempt recorded before rollback provides no proof of persistence.

**Diagnosis in this case**  A pre-commit log was mistaken for a durable order.

**Immediate response**  Confirm no external effect occurred and preserve failed intent. Avoid manually adding a row.

**Correction and validation**  Log successful commit distinctly and bind dispatch to committed outbox intent. Test forced rollback.

**Escalation**  Involve the database owner and the affected business service.

> Client update • We found an attempted save without a confirmed record. We’re checking external order status before advising on next steps. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Could an external order still exist?

Yes if a side effect happened before rollback. Independently verify the broker boundary.

<a id="case-39-05-08"></a>

### 39.05.08 · Duplicate records — what would you check and do next?

**Syllabus**  Duplicate records

**Initial report**  The same execution appears twice in a ledger report.

**First question**  Are duplicates in base rows or only in the query result?

~~~text
grep -F '39.05.08' evidence.tsv
SELECT exec_id,COUNT(*) FROM fills WHERE batch_id=9 GROUP BY exec_id HAVING COUNT(*)>1 → E8,2
~~~

> Interview opening • I would count base rows and compare worker timelines. Separate inserts for one identity imply a race, even when each worker checked first.

**Diagnosis in this case**  Two workers inserted the same scoped fill after a non-atomic existence check.

**Immediate response**  Reconcile with broker and suspend incorrect publication. Avoid deleting an arbitrary occurrence.

**Correction and validation**  Enforce scoped uniqueness with atomic effect application. Correct excess via audited workflow and rerun concurrent replay.

**Escalation**  Involve the database owner and the affected business service.

> Client update • One execution produced duplicate internal records. We’re reconciling postings before a controlled correction. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why include more than ExecID in the key?

Uniqueness can depend on counterparty and trading domain. Corrections also need distinct treatment.

<a id="case-39-05-09"></a>

### 39.05.09 · Incorrect joins — what would you check and do next?

**Syllabus**  Incorrect joins

**Initial report**  An order with two fills and three allocations reports six fills.

**First question**  Which join changed the row grain?

~~~text
grep -F '39.05.09' evidence.tsv
fills=2 allocations=3 join_on_order_id=6 rows
~~~

> Interview opening • I would compare each child table separately. A row count equal to fills times allocations exposes a report error without implicating stored trades.

**Diagnosis in this case**  Two one-to-many relationships created a Cartesian multiplication within each order.

**Immediate response**  Hold overstated reporting and compare base totals before changing data.

**Correction and validation**  Preaggregate each child at the intended order grain or join via the actual mapping. Validate a two-by-three test.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The report repeated valid trades when combining records. We’re correcting the calculation and checking distributed totals. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Will SUM(DISTINCT qty) fix it?

It can remove legitimate equal quantities. Correct the grain instead.

<a id="case-39-05-10"></a>

### 39.05.10 · Index performance degradation — what would you check and do next?

**Syllabus**  Index performance degradation

**Initial report**  A previously fast symbol lookup slows after a schema change.

**First question**  Is the index absent or is the predicate incompatible with its ordering?

~~~text
grep -F '39.05.10' evidence.tsv
EXPLAIN → key=NULL; predicate=LOWER(symbol); ordinary index on symbol
~~~

> Interview opening • I would compare plans with and without the new expression using equivalent bounds. The change in access path can explain the slowdown without index damage.

**Diagnosis in this case**  The transformed predicate no longer uses the intended plain-key lookup in this plan.

**Immediate response**  Restrict broad scans and compare plans using representative parameters in a safe environment.

**Correction and validation**  Use a compatible normalized field or supported expression index. Verify case semantics, workload latency and write cost.

**Escalation**  Involve the database owner and the affected business service.

> Client update • A recent filter change slowed record retrieval. We’re testing an equivalent lookup against the same results. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Could a scan sometimes be cheaper?

Yes. Low selectivity, small tables or statistics can favor it. Check actual workload and plan.

<a id="case-39-05-11"></a>

### 39.05.11 · Database disk full — what would you check and do next?

**Syllabus**  Database disk full

**Initial report**  The database refuses new transactions while the host still has free space elsewhere.

**First question**  Which filesystem and database component exhausted capacity?

~~~text
grep -F '39.05.11' evidence.tsv
df -h /db/log → 100%; data volume=52%; archived logs stalled
~~~

> Interview opening • I would check log growth separately from table growth. A stopped archive can exhaust space even with normal order rates.

**Diagnosis in this case**  The database log volume filled when archival stopped.

**Immediate response**  Control writes, notify the database owner and preserve recovery logs. Never remove engine files ad hoc.

**Correction and validation**  Restore archival and approved capacity. Verify log progression, transaction durability and recovery chain.

**Escalation**  Involve the database owner and the affected business service.

> Client update • Database logging is constrained. We’re restoring archival and verifying that affected transactions completed safely. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why not just delete the oldest log?

It may be required for replicas, restoration or crash recovery. Use engine-supported retention procedures.

<a id="case-39-05-12"></a>

### 39.05.12 · Data inconsistency — what would you check and do next?

**Syllabus**  Data inconsistency

**Initial report**  An order is Filled but the position remains unchanged on authority.

**First question**  Is the projection merely late or is there a missing durable event?

~~~text
grep -F '39.05.12' evidence.tsv
fill_committed=E12 outbox_row=absent consumer_lag=0
~~~

> Interview opening • I would trace commit, publication and consumption independently. A missing outbound event leaves no work for a healthy subscriber.

**Diagnosis in this case**  A split write committed the fill before its outbound event. The consumer has nothing to read.

**Immediate response**  Flag affected positions and reconcile against the immutable fill journal before repair.

**Correction and validation**  Persist fill and outbox atomically. Publish the missing effect once with identity checks and compare rebuilt positions.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The fill is recorded, but a downstream update is missing. We’re reconciling affected views. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why is zero consumer lag misleading?

It only measures existing stream records. Events never published are invisible.

<a id="case-39-05-13"></a>

### 39.05.13 · MongoDB primary unavailable — what would you check and do next?

**Syllabus**  MongoDB primary unavailable

**Initial report**  MongoDB reads continue but writes time out after a network split.

**First question**  Is there a writable primary visible to a voting majority?

~~~text
grep -F '39.05.13' evidence.tsv
rs.status() → reachable voting members 1 of 3, state SECONDARY
~~~

> Interview opening • I would compare member reachability and votes. An isolated server can answer a read while lacking authority to accept a write.

**Diagnosis in this case**  The isolated member lacks a majority for primary election. Some permitted reads can still be stale.

**Immediate response**  Locate the majority side and confirm authoritative topology. Avoid unsafe forced reconfiguration or automatic repeats of unknown writes.

**Correction and validation**  Repair connectivity and driver discovery. Confirm a stable primary and reconcile ambiguous writes using durable keys.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The affected database group cannot currently confirm writes. We’re verifying recovery and outstanding requests. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Does a successful secondary read establish write availability?

No. Read preference, read concern, primary eligibility and write concern are separate contracts.

### Quick revision

Confirm the writer, transaction boundary and read source. Compare a scoped example with independent records before proposing any repair.

### Solved practice

**Order-history search slows after a new filter. Did rows examined or lock wait grow first?**

Hint — EXPLAIN SELECT id FROM orders WHERE desk=7 ORDER BY created DESC LIMIT 20 → scan 2M rows, filesort

**Solution**  The chosen path scans and sorts a large population to return 20 rows. Limit expensive reports and protect transactional capacity. Avoid unbounded profiling on the primary. Evaluate an index on desk and created against realistic data. Compare examined rows, latency and write overhead.

**MongoDB reads continue but writes time out after a network split. Is there a writable primary visible to a voting majority?**

Hint — rs.status() → reachable voting members 1 of 3, state SECONDARY

**Solution**  The isolated member lacks a majority for primary election. Some permitted reads can still be stale. Locate the majority side and confirm authoritative topology. Avoid unsafe forced reconfiguration or automatic repeats of unknown writes. Repair connectivity and driver discovery. Confirm a stable primary and reconcile ambiguous writes using durable keys.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / EXPLAIN](https://dev.mysql.com/doc/refman/8.0/en/explain.html)
- [MySQL 8.0 / Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MySQL 8.0 / InnoDB isolation](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)

---

<a id="ch-39-06"></a>

## 39.06  Networking Scenarios

Localize the last successful network boundary in each direction. A transport outcome does not establish whether a business request committed. Compare the failing endpoint with a known-good path at the same time. Check name, route, transport, security and application evidence in that order. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-06-01"></a>

### 39.06.01 · Connection refused — what would you check and do next?

**Syllabus**  Connection refused

**Initial report**  The client gets an immediate refusal after maintenance.

**First question**  Is the expected service listening on the interface reached by the client?

~~~text
grep -F '39.06.01' evidence.tsv
service host ss -ltn → 127.0.0.1:9001 only; client destination=private_IP:9001
~~~

> Interview opening • I would distinguish a local-only listener from a stopped service. The local connection works while no socket serves the expected interface.

**Diagnosis in this case**  The process bound loopback instead of the approved service interface.

**Immediate response**  Use the healthy endpoint where authorized. Avoid opening unrelated interfaces or ports.

**Correction and validation**  Restore the intended bind address and network policy. Verify the exact client path and application response.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The service is running but cannot accept connections on the expected address. We’re validating the approved endpoint. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Does every refusal prove the process is down?

No. A rejecting device or incorrect destination can also return an immediate refusal.

<a id="case-39-06-02"></a>

### 39.06.02 · Connection timeout — what would you check and do next?

**Syllabus**  Connection timeout

**Initial report**  Connections from one subnet wait until timeout.

**First question**  Did the server receive the request and could its reply return?

~~~text
grep -F '39.06.02' evidence.tsv
server receives SYN and emits SYN-ACK; return route points to retired tunnel
~~~

> Interview opening • I would compare arrival and reply paths. A request reaching the listener with replies sent down an old tunnel indicates asymmetric routing.

**Diagnosis in this case**  The reverse path still uses an obsolete tunnel. The server is listening.

**Immediate response**  Use the approved known-good path and confirm which outstanding sessions were affected.

**Correction and validation**  Correct the return route under change control. Verify bidirectional handshake and message completion from that subnet.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The return path is interrupted. We’re checking the network route in both directions. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why might a local server check succeed?

It bypasses the affected network path.

<a id="case-39-06-03"></a>

### 39.06.03 · Connection reset — what would you check and do next?

**Syllabus**  Connection reset

**Initial report**  Persistent connections reset after exactly one minute of inactivity.

**First question**  Which intermediary times out before the application expects it?

~~~text
grep -F '39.06.03' evidence.tsv
proxy idle=60s client reuse=120s reset at 61s
~~~

> Interview opening • I would compare newly opened connections with idle pooled ones. Failures tied to the same idle age implicate lifetime mismatch.

**Diagnosis in this case**  The connection pool reused sessions beyond the intermediary’s idle lifetime.

**Immediate response**  Retire stale connections and reconcile requests with uncertain outcomes before retrying.

**Correction and validation**  Align connection lifetime and approved keepalives with path limits. Test idle reuse across the threshold.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • Some idle connections closed before reuse. We’re checking requests that may have lost their responses. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Does reset reveal whether the last request committed?

No. Obtain application status through a stable reference.

<a id="case-39-06-04"></a>

### 39.06.04 · Broken pipe — what would you check and do next?

**Syllabus**  Broken pipe

**Initial report**  The sender logs Broken pipe during an export.

**First question**  Did the receiver close before the next write?

~~~text
grep -F '39.06.04' evidence.tsv
peer close=14:02:05 sender_write=14:02:07 errno=EPIPE receiver_reason=quota
~~~

> Interview opening • I would inspect the receiver’s last successful write. A quota error followed by closure explains the sender’s later broken pipe.

**Diagnosis in this case**  The receiver stopped after a quota error. The sender attempted to write to a closed stream.

**Immediate response**  Stop automatic retransfers and confirm how much the receiver persisted. Keep partial output unpublished.

**Correction and validation**  Repair quota and detect disconnects. Use versioned staging and verify full manifest before publication.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The receiver stopped partway through the transfer. We’re checking the last complete record before resuming. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why avoid using a successful earlier write as delivery proof?

A write can complete into a local buffer before remote processing.

<a id="case-39-06-05"></a>

### 39.06.05 · DNS resolution failure — what would you check and do next?

**Syllabus**  DNS resolution failure

**Initial report**  Only new application instances fail to resolve the broker name.

**First question**  Do they use the same resolver and private zone association?

~~~text
grep -F '39.06.05' evidence.tsv
getent hosts broker.training.invalid → no entry on new subnet; internal alias present on old subnet
~~~

> Interview opening • I would compare the same internal name from two approved networks. A failure confined to the new network suggests a missing internal view.

**Diagnosis in this case**  The newly provisioned network lacks the required internal DNS view in this simulated environment.

**Immediate response**  Keep the healthy pool active. Avoid hard-coding an unverified address that bypasses failover.

**Correction and validation**  Restore the intended zone association and resolver policy. Verify from the actual process namespace after cache expiry.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The new network cannot resolve the internal service name. We’re checking its approved name service. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  What is the difference between NXDOMAIN and timeout?

The first is a negative name response. A timeout indicates no usable reply by the deadline.

<a id="case-39-06-06"></a>

### 39.06.06 · Firewall configuration issue — what would you check and do next?

**Syllabus**  Firewall configuration issue

**Initial report**  One direction of a partner connection fails after policy review.

**First question**  Which flow decision differs between working and failed sessions?

~~~text
grep -F '39.06.06' evidence.tsv
approved flow log outbound=ALLOW return_ephemeral=DENY acl=17
~~~

> Interview opening • I would trace one permitted flow in both directions. A passed request and filtered return packet point to the return rule.

**Diagnosis in this case**  The stateless return filter omitted the approved client port range.

**Immediate response**  Use documented fallback and ask the network owner for a scoped policy correction. Keep unrelated restrictions.

**Correction and validation**  Model both directions and test representative client return ports. Verify application exchange and negative access tests.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • Reply traffic is being blocked. We’re verifying the authorized network rule and both directions of the connection. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why can a stateful rule still coexist with this failure?

A separate stateless subnet filter can deny return traffic before it reaches the tracked interface.

<a id="case-39-06-07"></a>

### 39.06.07 · VPN failure — what would you check and do next?

**Syllabus**  VPN failure

**Initial report**  The VPN dashboard says up but the desk subnet is unreachable.

**First question**  Is the tunnel established while the business prefix is missing?

~~~text
grep -F '39.06.07' evidence.tsv
tunnel=UP routing_peer=UP expected_prefix=10.44.0.0/16 advertised=false
~~~

> Interview opening • I would compare advertised routes before and after the change. Tunnel health does not prove reachability of the application network.

**Diagnosis in this case**  A routing policy change withdrew the application prefix without dropping the tunnel.

**Immediate response**  Coordinate approved backup connectivity and verify route ownership to avoid loops.

**Correction and validation**  Restore the intended advertisement and add a synthetic check to the business endpoint. Rehearse path withdrawal.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The private link is up, but the required service route is missing. We’re coordinating restoration. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why not rely on tunnel uptime?

It shows tunnel establishment, not route reachability or application health.

<a id="case-39-06-08"></a>

### 39.06.08 · TLS certificate expiry — what would you check and do next?

**Syllabus**  TLS certificate expiry

**Initial report**  New TLS connections fail at midnight while older ones persist.

**First question**  Did certificate time validity end or did the host clock move?

~~~text
grep -F '39.06.08' evidence.tsv
peer notAfter=00:00Z trusted_clock=00:03Z current_leaf=old
~~~

> Interview opening • I would compare the certificate actually served with the renewed file. An expired leaf still in use points to incomplete activation.

**Diagnosis in this case**  The serving proxy retained an expired leaf after an incomplete reload.

**Immediate response**  Shift to a verified valid endpoint or hold new connections. Never disable validation.

**Correction and validation**  Deploy the approved renewal across all terminators. Verify fresh handshakes and monitor the actually served certificate.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • One endpoint is presenting an expired certificate. We’re validating the replacement before restoring access. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why might existing traffic continue?

An established connection can persist without a new full certificate exchange.

<a id="case-39-06-09"></a>

### 39.06.09 · Certificate chain error — what would you check and do next?

**Syllabus**  Certificate chain error

**Initial report**  One client runtime reports an unknown issuer after renewal.

**First question**  Does the service supply the required intermediates and is the intended root trusted?

~~~text
grep -F '39.06.09' evidence.tsv
leaf=valid intermediate_sent=false client_A=cached client_B=missing
~~~

> Interview opening • I would compare the presented chain on a clean approved client. A previously cached intermediate can make a partial chain look healthy.

**Diagnosis in this case**  The server omitted an intermediate. One client’s cached certificate concealed the issue.

**Immediate response**  Use a validated endpoint and preserve failing runtime details. Avoid trusting arbitrary certificates.

**Correction and validation**  Serve the correct chain and test with a clean supported trust store, hostname and time checks.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • Some clients cannot verify the server’s identity. We’re checking the certificate chain across endpoints. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Should the server normally send the root too?

Clients normally rely on a locally trusted anchor. Providing an untrusted root does not create trust.

<a id="case-39-06-10"></a>

### 39.06.10 · High latency — what would you check and do next?

**Syllabus**  High latency

**Initial report**  Client latency grows after a site transfer.

**First question**  Is the extra delay in transit or server work?

~~~text
grep -F '39.06.10' evidence.tsv
matched request RTT=82ms previous=8ms handler=3ms path=backup_region
~~~

> Interview opening • I would compare network round trips with server processing time. A longer route after transfer can add delay even when the service is fast.

**Diagnosis in this case**  A backup path hairpinned through another region after the transfer.

**Immediate response**  Assess desk deadlines and use approved local routing if available. Preserve active order state across changes.

**Correction and validation**  Correct route preference and test normal and failover path percentiles using matched requests.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The alternate path adds travel time. We’re checking response delays against the agreed limits. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Can subtracting two host timestamps prove one-way latency?

Only with sufficient clock alignment and known measurement boundaries. Prefer reliable local durations where possible.

<a id="case-39-06-11"></a>

### 39.06.11 · Packet loss — what would you check and do next?

**Syllabus**  Packet loss

**Initial report**  Orders slow during high utilization and retransmissions rise.

**First question**  Is there actual endpoint loss or only a monitoring artifact?

~~~text
grep -F '39.06.11' evidence.tsv
interface tx_drops rising, retransmits=4%, switch queue discards align
~~~

> Interview opening • I would correlate drops with queue occupancy during bulk transfers. Discards at the crowded output link explain the retransmissions.

**Diagnosis in this case**  Congested egress queues discarded traffic during concurrent bulk transfers.

**Immediate response**  Defer optional bulk work with approval and protect critical flows. Check queue and application progress.

**Correction and validation**  Separate traffic classes and capacity-test concurrent workloads. Confirm lower retransmissions and restored acknowledgement tails.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • Competing transfers are delaying traffic. We’re prioritizing affected flows and checking recovery. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Does a dropped diagnostic probe prove trading loss?

No. Devices can treat probes differently. Corroborate with actual transport counters and business results.

<a id="case-39-06-12"></a>

### 39.06.12 · Intermittent connectivity — what would you check and do next?

**Syllabus**  Intermittent connectivity

**Initial report**  Approximately one quarter of sessions fail without a time pattern.

**First question**  Do failures group by address, path, zone or target?

~~~text
grep -F '39.06.12' evidence.tsv
successful targets=A,B,C failed_target=D D_config=old_port
~~~

> Interview opening • I would group failures by selected target. A consistent minority tied to one target fits a bad backend better than random client failure.

**Diagnosis in this case**  One stale backend received roughly a quarter of assignments.

**Immediate response**  Drain D under policy after checking remaining capacity and persistent sessions.

**Correction and validation**  Reconcile backend inventories and validate each target through the real listener. Monitor by target identity.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • We’ve isolated intermittent failures to one service instance and are verifying the remaining capacity. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why might retries appear to fix it?

A later attempt may select another backend. That masks a persistent cohort defect.

<a id="case-39-06-13"></a>

### 39.06.13 · Load balancer issue — what would you check and do next?

**Syllabus**  Load balancer issue

**Initial report**  All targets appear healthy but client requests return gateway errors.

**First question**  Does the health path test the same port and dependency as requests?

~~~text
grep -F '39.06.13' evidence.tsv
health=200 port=8080 traffic_port=8443 listener=9443
~~~

> Interview opening • I would compare the health probe destination with the forwarded destination. A successful check on a different port can conceal broken service routing.

**Diagnosis in this case**  The health check bypassed the incorrectly mapped forwarding port.

**Immediate response**  Revert the listener mapping or use the approved healthy pool. Check uncertain requests before replay.

**Correction and validation**  Validate forwarding rules alongside readiness and a client-like probe. Confirm response at the actual endpoint.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • A routing mismatch is preventing service access despite healthy checks. We’re validating the complete request path. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Should deep dependency checks become liveness checks?

No. That can cause widespread restarts during a shared outage. Separate routing readiness from process progress.

### Quick revision

Compare the failing endpoint with a known-good path at the same time. Check name, route, transport, security and application evidence in that order.

### Solved practice

**The client gets an immediate refusal after maintenance. Is the expected service listening on the interface reached by the client?**

Hint — service host ss -ltn → 127.0.0.1:9001 only; client destination=private_IP:9001

**Solution**  The process bound loopback instead of the approved service interface. Use the healthy endpoint where authorized. Avoid opening unrelated interfaces or ports. Restore the intended bind address and network policy. Verify the exact client path and application response.

**All targets appear healthy but client requests return gateway errors. Does the health path test the same port and dependency as requests?**

Hint — health=200 port=8080 traffic_port=8443 listener=9443

**Solution**  The health check bypassed the incorrectly mapped forwarding port. Revert the listener mapping or use the approved healthy pool. Check uncertain requests before replay. Validate forwarding rules alongside readiness and a client-like probe. Confirm response at the actual endpoint.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [IETF / DNS concepts](https://www.rfc-editor.org/rfc/rfc1034.html)
- [IETF — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)
- [AWS — VPC networking](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

---

<a id="ch-39-07"></a>

## 39.07  API Scenarios

Locate the component that generated the response and determine the business outcome. A status code is only part of the evidence. Match request and intent IDs at client, proxy, service and durable result. Establish whether any side effect occurred before allowing another attempt. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-07-01"></a>

### 39.07.01 · HTTP 400 — what would you check and do next?

**Syllabus**  HTTP 400

**Initial report**  A new client release receives 400 before getting an order reference.

**First question**  Was the body malformed or rejected by a business rule?

~~~text
grep -F '39.07.01' evidence.tsv
gateway=400 invalid_json line=1 downstream_calls=0
~~~

> Interview opening • I would distinguish an unreadable body from a valid order that violates a business rule. A parsing failure before dispatch explains this response.

**Diagnosis in this case**  The serializer emitted malformed JSON. The gateway stopped before dispatch.

**Immediate response**  Preserve sanitized request metadata and correct serialization rather than repeatedly sending the same input.

**Correction and validation**  Validate generated JSON against the API contract. Verify one accepted test and no dispatch for invalid input.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The request could not be read and stopped at the gateway. We’re confirming the corrected format. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Does every 400 guarantee no side effect?

No. Check implementation and downstream evidence. Here the gateway recorded zero calls.

<a id="case-39-07-02"></a>

### 39.07.02 · HTTP 401 — what would you check and do next?

**Syllabus**  HTTP 401

**Initial report**  Every call from a refreshed integration receives 401.

**First question**  Is the bearer credential missing, unacceptable or expired?

~~~text
grep -F '39.07.02' evidence.tsv
WWW-Authenticate=Bearer invalid_token audience=reporting expected=orders
~~~

> Interview opening • I would check the intended audience as well as token age. A valid credential issued for another service cannot establish identity here.

**Diagnosis in this case**  The client requested a credential for another API.

**Immediate response**  Stop repeated failures and obtain the correct credential through the approved identity flow. Keep tokens out of tickets.

**Correction and validation**  Test issuer and audience configuration for each environment. Confirm authorized calls and denial for unintended recipients.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The credential presented was intended for a different service. We’re checking the approved sign-in configuration. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Should you grant a wider trading role?

A role cannot correct the wrong credential audience. Resolve authentication first.

<a id="case-39-07-03"></a>

### 39.07.03 · HTTP 403 — what would you check and do next?

**Syllabus**  HTTP 403

**Initial report**  A signed-in analyst can view orders but receives 403 on cancel.

**First question**  Is authentication valid and which action is denied?

~~~text
grep -F '39.07.03' evidence.tsv
principal=verified scope=orders.read action=cancel decision=deny
~~~

> Interview opening • I would compare the authenticated account with the requested action. Read access combined with a denied change can be the intended control.

**Diagnosis in this case**  The account is intentionally read-only. The denial protects a restricted action.

**Immediate response**  Redirect urgent action to an authorized dealer. Do not bypass the control.

**Correction and validation**  Clarify role expectations and align UI actions to policy. Validate both read success and cancel denial.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • This account has read-only access. Any change requires approval from the access owner. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  What if the user says they were approved?

Verify the authorization record and propagation. Change only through the entitlement owner.

<a id="case-39-07-04"></a>

### 39.07.04 · HTTP 404 — what would you check and do next?

**Syllabus**  HTTP 404

**Initial report**  An order lookup returns 404 just after acceptance.

**First question**  Is the path incorrect, disclosure restricted or the resource not yet projected?

~~~text
grep -F '39.07.04' evidence.tsv
POST=202 id=Q4 writer=exists GET_view_version=before_create
~~~

> Interview opening • I would check the system of record and the read checkpoint before treating a missing result as a failed submission.

**Diagnosis in this case**  The read endpoint uses an asynchronous projection that has not caught up.

**Immediate response**  Retain the original tracking key. Use the documented status endpoint instead of submitting again.

**Correction and validation**  Provide consistent status lookup or an explicit pending representation. Test delayed projection and confirm eventual visibility.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The request is recorded, but the lookup view has not caught up. Please hold any repeat submission. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Can 404 mean an intentionally hidden resource?

Yes. Some services conceal unauthorized resources. Check scoped authorization without exposing them.

<a id="case-39-07-05"></a>

### 39.07.05 · HTTP 409 — what would you check and do next?

**Syllabus**  HTTP 409

**Initial report**  Two dealers edit one working order and one receives 409.

**First question**  Is the conflict an old version or a mismatched repeat intent?

~~~text
grep -F '39.07.05' evidence.tsv
expected_version=7 current_version=8 state=partial_fill
~~~

> Interview opening • I would compare versions and fills before retrying. New executions can make an otherwise valid amendment stale.

**Diagnosis in this case**  A fill changed the order before the second amendment. Applying stale terms could exceed the remainder.

**Immediate response**  Refresh the authoritative order and ask the dealer to reassess intent. Avoid an automatic overwrite.

**Correction and validation**  Use version checks and return safe conflict details. Test a fill racing an amendment and verify correct leaves.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • A fill changed the remaining quantity. The requested amendment needs review against the current order. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Is 412 also possible?

Yes. An HTTP conditional request with a failed precondition may use 412. Follow the documented API.

<a id="case-39-07-06"></a>

### 39.07.06 · HTTP 429 — what would you check and do next?

**Syllabus**  HTTP 429

**Initial report**  A dashboard receives 429 and refresh attempts multiply.

**First question**  Is a user quota, shared quota or dependency limit being enforced?

~~~text
grep -F '39.07.06' evidence.tsv
limit=100/min observed=240/min Retry-After=30 polling_clients=4
~~~

> Interview opening • I would total traffic by the shared quota key. Individually modest pollers can exceed a combined allowance, especially during retries.

**Diagnosis in this case**  Four pollers collectively exceeded a shared limit and immediate retries amplified traffic.

**Immediate response**  Honor the documented retry guidance and coordinate one bounded backoff. Preserve capacity for critical calls.

**Correction and validation**  Coalesce repeated reads and budget retries across clients. Check sustainable rate and recovery without a second burst.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • Combined polling exceeded the agreed limit. We’re spacing requests and checking for delayed updates. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Can you retry every rejected order after 30 seconds?

Only with verified business safety, deadline and idempotency. A delayed intent may no longer be valid.

<a id="case-39-07-07"></a>

### 39.07.07 · HTTP 500 — what would you check and do next?

**Syllabus**  HTTP 500

**Initial report**  A create call returns 500 but the client later sees the order.

**First question**  Did the exception occur before commit or during response construction?

~~~text
grep -F '39.07.07' evidence.tsv
tx_commit=Q7 response_encoder=exception status=500
~~~

> Interview opening • I would locate the commit relative to the exception. A failed response after a successful write makes a new submission dangerous.

**Diagnosis in this case**  The order committed and serialization failed afterward.

**Immediate response**  Query by original intent and report the existing outcome. A blind retry can duplicate the order.

**Correction and validation**  Make status recovery durable and test failure immediately after commit. Verify one effect under identical retry.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The order was recorded despite the error response. We’re retrieving the original confirmation. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Does 500 always mean the request failed economically?

No. It signals a server error and leaves side effects uncertain without additional evidence.

<a id="case-39-07-08"></a>

### 39.07.08 · HTTP 502 — what would you check and do next?

**Syllabus**  HTTP 502

**Initial report**  The edge produces 502 for one upstream pool.

**First question**  Was the upstream response invalid or merely late?

~~~text
grep -F '39.07.08' evidence.tsv
proxy=502 upstream_handshake=protocol_mismatch backend=plaintext
~~~

> Interview opening • I would distinguish an application error from a proxy connection failure. A failed handshake before dispatch points to the upstream configuration.

**Diagnosis in this case**  The proxy attempted a secure upstream handshake against the wrong port.

**Immediate response**  Drain the faulty pool and preserve request correlation. Keep required transport protection enabled.

**Correction and validation**  Restore the approved secure target listener and test protocol, identity and full response from the proxy.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The gateway could not establish the expected service connection. We’re verifying routing and request status. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  What distinguishes this from 504?

The proxy encountered an invalid upstream exchange. A 504 typically describes waiting too long for an upstream response.

<a id="case-39-07-09"></a>

### 39.07.09 · HTTP 503 — what would you check and do next?

**Syllabus**  HTTP 503

**Initial report**  New orders receive 503 during a deployment.

**First question**  Is the service overloaded or are no endpoints eligible?

~~~text
grep -F '39.07.09' evidence.tsv
available_targets=0 readiness=failed common_config=missing
~~~

> Interview opening • I would compare ready instance counts with demand. All replacements failing the same dependency check suggests missing configuration rather than a transient traffic peak.

**Diagnosis in this case**  A required configuration was absent from all replacement instances, removing serving capacity.

**Immediate response**  Stop expansion and restore the last compatible ready pool. Avoid a retry storm and protect cancellation access.

**Correction and validation**  Gate rollout on actual ready endpoints and critical configuration. Confirm fresh end-to-end responses before opening flow.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The replacement instances are unavailable. We’re checking the previous service path and queued requests. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  When should a client retry?

Only under the contract with bounded delay, valid intent and duplicate protection. Respect Retry-After where supplied.

<a id="case-39-07-10"></a>

### 39.07.10 · HTTP 504 — what would you check and do next?

**Syllabus**  HTTP 504

**Initial report**  The proxy times out on order creation.

**First question**  Did upstream finish after the gateway deadline?

~~~text
grep -F '39.07.10' evidence.tsv
edge=504 at 2.0s upstream_commit=2.3s order=Q10
~~~

> Interview opening • I would reconcile the upstream result after the gateway stopped waiting. A recorded completion rules out simply creating another order.

**Diagnosis in this case**  The upstream operation outlived the proxy deadline and completed successfully.

**Immediate response**  Resolve Q10 through its original key and warn the client against duplicate creation.

**Correction and validation**  Align deadlines and offer durable asynchronous receipt or result lookup. Test completion just beyond timeout.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The operation completed after the response deadline. We’re confirming the result under the original reference. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Would raising every timeout solve it?

It may increase occupied resources and move failure elsewhere. Measure service time and queueing first.

<a id="case-39-07-11"></a>

### 39.07.11 · Request timeout — what would you check and do next?

**Syllabus**  Request timeout

**Initial report**  A client times out without any HTTP response.

**First question**  Did the request leave the client, reach ingress or commit?

~~~text
grep -F '39.07.11' evidence.tsv
client_deadline=500ms server=201 at 420ms response_link_reset=true
~~~

> Interview opening • I would look for the original business identity at the server. A lost response can produce the same client symptom as an unsent request.

**Diagnosis in this case**  The response was lost after a successful server operation.

**Immediate response**  Hold additional attempts until the original intent is checked. Use the approved result lookup.

**Correction and validation**  Persist request-result mappings and exercise lost responses. Verify the client recovers the existing ID.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The server recorded the operation. We’re confirming its result before any further request. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  How does this differ from a 504?

Here the client received no gateway status. Its own timer expired. Both outcomes still require side-effect checks.

<a id="case-39-07-12"></a>

### 39.07.12 · Duplicate request — what would you check and do next?

**Syllabus**  Duplicate request

**Initial report**  Two identical requests run concurrently and both create rows.

**First question**  Is the idempotency check atomic with creation?

~~~text
grep -F '39.07.12' evidence.tsv
key=R12 lookup1=absent lookup2=absent outcomes=Q12a,Q12b
~~~

> Interview opening • I would compare the two workers’ read and commit times. Both seeing an absent key before either inserts explains a duplicate under concurrency.

**Diagnosis in this case**  A separate read followed by insert introduced a race.

**Immediate response**  Contain both potential obligations and verify external effects before corrective action.

**Correction and validation**  Enforce a scoped unique key and transactional result record. Run concurrent tests and check one definitive result.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • Two requests passed the duplicate check. We’re confirming the actual business effects and containing further repeats. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  What if the repeated key has a different body?

Return a visible conflict under the contract. Never silently substitute an unrelated stored result.

<a id="case-39-07-13"></a>

### 39.07.13 · Missing webhook — what would you check and do next?

**Syllabus**  Missing webhook

**Initial report**  The provider marks a webhook delivered but no fill appears.

**First question**  Was the callback persisted before the successful response?

~~~text
grep -F '39.07.13' evidence.tsv
callback=200 enqueue=failed event=E13 provider_retries=0
~~~

> Interview opening • I would compare the provider’s acknowledgement with the receiver’s durable inbox. A success reply before storage can lose the event on restart.

**Diagnosis in this case**  The receiver acknowledged before durable ingestion. The provider had no reason to resend.

**Immediate response**  Obtain the event through authorized history and recover it once after checking prior postings.

**Correction and validation**  Acknowledge only after durable acceptance. Test broker delivery failure and reconcile event IDs periodically.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The update was acknowledged before it was safely saved. We’re reconciling the missing event. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Why verify the provider signature on replay too?

Recovery must preserve sender authenticity and authorized replay controls. Use the provider-supported verifier.

<a id="case-39-07-14"></a>

### 39.07.14 · WebSocket disconnect — what would you check and do next?

**Syllabus**  WebSocket disconnect

**Initial report**  A live order screen reconnects but misses two updates.

**First question**  Did the client resume from its last contiguous event?

~~~text
grep -F '39.07.14' evidence.tsv
last_seen=80 first_after_reconnect=83 resume_cursor=absent
~~~

> Interview opening • I would compare the last saved sequence before reconnect with the first one after it. Fresh events can conceal an earlier gap.

**Diagnosis in this case**  The client reconnected to live traffic without recovering events 81–82.

**Immediate response**  Flag the view incomplete. Use the authoritative status source while resynchronizing.

**Correction and validation**  Resume from a durable cursor or reload a consistent snapshot plus deltas. Verify final state through 83.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The live feed resumed with two updates missing. We’re restoring continuity and checking the displayed state. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Does reconnecting a WebSocket guarantee replay?

No. Resumption is an application-level contract.

<a id="case-39-07-15"></a>

### 39.07.15 · Authentication token expiry — what would you check and do next?

**Syllabus**  Authentication token expiry

**Initial report**  Requests start failing on every worker at the same minute.

**First question**  Are credentials expired, clocks inconsistent or refreshes failing?

~~~text
grep -F '39.07.15' evidence.tsv
expiry=14:00Z requests=14:01Z refresh_job=failed clock=aligned
~~~

> Interview opening • I would inspect the distribution of failures across workers. One expiry boundary across many clients implicates shared renewal rather than individual permissions.

**Diagnosis in this case**  A shared renewal job failed and all workers reused expired tokens.

**Immediate response**  Restore the approved renewal path and coordinate refresh to avoid synchronized load. Do not prolong validity locally.

**Correction and validation**  Monitor refresh failures, use bounded early renewal and test expiry under concurrency. Check new authenticated calls.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • A shared sign-in renewal failed. We’re validating restored access and outstanding requests. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  What should logs contain?

Reason code, issuer alias, timing and correlation metadata. Exclude credential contents.

<a id="case-39-07-16"></a>

### 39.07.16 · Incorrect request payload — what would you check and do next?

**Syllabus**  Incorrect request payload

**Initial report**  The API accepts a price ten times the intended value.

**First question**  Are units, scale and serialization agreed for this product?

~~~text
grep -F '39.07.16' evidence.tsv
user=12.30 sent_integer=1230 divisor_expected=10 interpreted=123.0
~~~

> Interview opening • I would calculate the business units from the contract and one raw value. A valid integer can still be economically wrong by a factor of ten.

**Diagnosis in this case**  The client sent hundredths where the contract used tenths. Type validation alone passed.

**Immediate response**  Stop the affected product mapping and establish live order state before any correction.

**Correction and validation**  Use a versioned unit contract, exact decimal conversion and price tolerance controls. Test 12.30 round-trip and boundary prices.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The request used an unexpected unit scale. We’re checking affected values against the agreed format. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Could schema validation miss the problem?

Yes. An integer can be valid while representing the wrong economic unit.

### Quick revision

Match request and intent IDs at client, proxy, service and durable result. Establish whether any side effect occurred before allowing another attempt.

### Solved practice

**A new client release receives 400 before getting an order reference. Was the body malformed or rejected by a business rule?**

Hint — gateway=400 invalid_json line=1 downstream_calls=0

**Solution**  The serializer emitted malformed JSON. The gateway stopped before dispatch. Preserve sanitized request metadata and correct serialization rather than repeatedly sending the same input. Validate generated JSON against the API contract. Verify one accepted test and no dispatch for invalid input.

**The API accepts a price ten times the intended value. Are units, scale and serialization agreed for this product?**

Hint — user=12.30 sent_integer=1230 divisor_expected=10 interpreted=123.0

**Solution**  The client sent hundredths where the contract used tenths. Type validation alone passed. Stop the affected product mapping and establish live order state before any correction. Use a versioned unit contract, exact decimal conversion and price tolerance controls. Test 12.30 round-trip and boundary prices.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / Additional HTTP status codes](https://www.rfc-editor.org/rfc/rfc6585.html)
- [IETF / OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [IETF / JSON Web Token best practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [IETF / WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html)

---

<a id="ch-39-08"></a>

## 39.08  Deployment Scenarios

Separate artifact identity, effective configuration and durable state. Protect healthy capacity and define a backout boundary before increasing exposure. Freeze expansion, identify the actual serving version and compare matched control traffic. Check compatibility with state already written before reversing a change. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-08-01"></a>

### 39.08.01 · Application fails after release — what would you check and do next?

**Syllabus**  Application fails after release

**Initial report**  A new build repeatedly exits before readiness.

**First question**  Is the application code failing or did its startup contract change?

~~~text
grep -F '39.08.01' evidence.tsv
build=B4 exit=2 required_config=country_map file=absent
~~~

> Interview opening • I would compare the signed package manifest with the startup requirement. A file absent from the package cannot be fixed by retrying startup.

**Diagnosis in this case**  The release introduced a required file that packaging omitted.

**Immediate response**  Freeze rollout and retain compatible healthy instances. Verify migrations before any reversal.

**Correction and validation**  Bundle required assets and add a clean-runtime boot test. Confirm readiness and representative business calls.

**Escalation**  Involve the release manager and service owner.

> Client update • A required file was missing from the release. We’re validating a complete package before activation. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why did unit tests pass?

They loaded fixtures from a developer tree that the packaged runtime did not contain.

<a id="case-39-08-02"></a>

### 39.08.02 · Incorrect configuration deployed — what would you check and do next?

**Syllabus**  Incorrect configuration deployed

**Initial report**  One region uses a certification endpoint after a change.

**First question**  Which configuration source won at runtime?

~~~text
grep -F '39.08.02' evidence.tsv
approved=prod endpoint_effective=cert override=old_environment
~~~

> Interview opening • I would compare effective values with the intended configuration. A higher-priority override explains how the approved file can be correct while behavior changes.

**Diagnosis in this case**  An environment override took precedence over the approved file.

**Immediate response**  Stop affected dispatch and account for every attempted instruction. Do not replay uncertain traffic automatically.

**Correction and validation**  Validate effective environment and destination identity before release. Check endpoint fingerprint and negative route guard.

**Escalation**  Involve the release manager and service owner.

> Client update • One setting took precedence over the approved value. We’re checking every affected instance. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why did file comparison look correct?

It missed the later override in configuration resolution.

<a id="case-39-08-03"></a>

### 39.08.03 · Database migration failure — what would you check and do next?

**Syllabus**  Database migration failure

**Initial report**  A schema rollout stops halfway through a data conversion.

**First question**  Which schema steps committed and where did row processing stop?

~~~text
grep -F '39.08.03' evidence.tsv
schema=v8 added_column=true backfill=62% error=unmapped_currency
~~~

> Interview opening • I would identify the last durable step before deciding to rerun. Unsupported values after a partial commit can make a blind restart repeat work.

**Diagnosis in this case**  The conversion encountered unsupported reference data after earlier steps became durable.

**Immediate response**  Keep compatible readers, stop dependent deployment and preserve the checkpoint. Avoid blindly rerunning all DDL.

**Correction and validation**  Validate source values before migration and make backfill resumable. Check all rows, currencies and aggregates before switching.

**Escalation**  Involve the release manager and service owner.

> Client update • The conversion stopped after some changes were saved. We’re verifying the completed records before continuing. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Can you assume one transaction rolled back every step?

No. DDL behavior depends on engine and statement. Inspect actual schema and durable checkpoints.

<a id="case-39-08-04"></a>

### 39.08.04 · Missing dependency — what would you check and do next?

**Syllabus**  Missing dependency

**Initial report**  A scheduled job works in staging but fails in the runtime image.

**First question**  Which module or native library is absent from the final stage?

~~~text
grep -F '39.08.04' evidence.tsv
job import=calendar_ext missing final_manifest=runtime_only
~~~

> Interview opening • I would compare the final runtime with the build environment. A passing build can depend on a library absent when the service starts.

**Diagnosis in this case**  A required runtime dependency was classified as build-only.

**Immediate response**  Use the approved previous image if compatible and protect the batch cutoff. Avoid untracked live installations.

**Correction and validation**  Lock dependencies and test the final image with a representative job. Verify reconciled output for the affected date.

**Escalation**  Involve the release manager and service owner.

> Client update • The service requires a component missing from the deployed package. We’re testing the corrected runtime. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why avoid copying a package manually?

It creates drift, loses provenance and disappears on replacement.

<a id="case-39-08-05"></a>

### 39.08.05 · Backward compatibility issue — what would you check and do next?

**Syllabus**  Backward compatibility issue

**Initial report**  Older consumers fail as soon as the new producer starts.

**First question**  Was a field added, removed or reinterpreted?

~~~text
grep -F '39.08.05' evidence.tsv
producer=v3 qty_text removed consumer=v2 requires qty_text
~~~

> Interview opening • I would compare the active reader versions against the new message shape. Failures confined to older readers point to a broken compatibility promise.

**Diagnosis in this case**  The publisher removed a field while active readers still required it.

**Immediate response**  Stop incompatible publication and retain events. Use the compatible writer or versioned route.

**Correction and validation**  Expand first, migrate consumers and retire the old field after verified adoption. Replay a mixed-version fixture.

**Escalation**  Involve the release manager and service owner.

> Client update • Some consumers cannot read the updated message. We’re restoring compatibility and checking missed updates. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Will a producer-only rollback undo published records?

No. Already written incompatible events need a reader or a controlled translation.

<a id="case-39-08-06"></a>

### 39.08.06 · Performance degradation after release — what would you check and do next?

**Syllabus**  Performance degradation after release

**Initial report**  Candidate requests have higher p99 under matched traffic.

**First question**  Is extra latency in code, database, network or queueing?

~~~text
grep -F '39.08.06' evidence.tsv
control_queries=1 per request candidate=51 db_wait=180ms
~~~

> Interview opening • I would compare queries per order at equal child counts. Growth proportional to child count identifies extra application work rather than simply a busier market.

**Diagnosis in this case**  A loop introduced a per-child lookup and multiplied database work.

**Immediate response**  Halt expansion and drain the candidate if safe. Avoid exhausting shared database capacity.

**Correction and validation**  Batch the lookup and add query-count and tail-latency regression checks. Compare matched item counts.

**Escalation**  Involve the release manager and service owner.

> Client update • The new version performs additional lookups and is delaying responses. We’re checking the safer release path. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why compare item counts?

Large orders naturally cost more. Unmatched cohort sizes can mimic a release regression.

<a id="case-39-08-07"></a>

### 39.08.07 · Rollback failure — what would you check and do next?

**Syllabus**  Rollback failure

**Initial report**  Restoring the previous build creates new parse failures.

**First question**  What state did the newer version already write?

~~~text
grep -F '39.08.07' evidence.tsv
new_format=v6 persisted old_reader=max_v5
~~~

> Interview opening • I would test the former reader against the current stored format before redeploying it. An incompatible format makes the old build unsafe on its own.

**Diagnosis in this case**  A storage change made the prior binary incompatible. Rolling back code alone cannot restore service.

**Immediate response**  Hold expansion, preserve new writes and use an approved compatible reader or forward repair. Avoid restoring over live data.

**Correction and validation**  Rehearse rollback after new writes and maintain compatibility through the backout window. Verify both representations.

**Escalation**  Involve the release manager and service owner.

> Client update • The previous version cannot read the updated records safely. We’re validating a compatible recovery. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  When would restoring a backup be unsafe?

When later accepted obligations cannot be reconstructed or the restore would overwrite authoritative history.

<a id="case-39-08-08"></a>

### 39.08.08 · Environment-specific issue — what would you check and do next?

**Syllabus**  Environment-specific issue

**Initial report**  One production zone fails while other instances use the same digest.

**First question**  Which external dependency differs by zone?

~~~text
grep -F '39.08.08' evidence.tsv
artifact=same certificate_bundle=previous only_in_zone_C
~~~

> Interview opening • I would compare mounted configuration across zones with the same application image. A failure isolated to one trust configuration points away from the shared binary.

**Diagnosis in this case**  The zone-specific mounted trust configuration drifted from the approved release.

**Immediate response**  Preserve healthy capacity and exclude the faulty cohort. Keep certificate checks enabled.

**Correction and validation**  Version and verify mounted configuration across zones. Require a fresh partner handshake before rejoining.

**Escalation**  Involve the release manager and service owner.

> Client update • One location has a different trust configuration. We’re checking its connections before returning it to service. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why is image identity insufficient?

The runtime also depends on mounted data, policy, network and workload identity.

<a id="case-39-08-09"></a>

### 39.08.09 · UAT passed but production failed — what would you check and do next?

**Syllabus**  UAT passed but production failed

**Initial report**  UAT passed but the open overwhelms production.

**First question**  Which production behavior was absent from acceptance testing?

~~~text
grep -F '39.08.09' evidence.tsv
UAT=50/s sequential production=2200/s concurrent pool_wait=6s
~~~

> Interview opening • I would reproduce the opening burst and compare queue time with connection occupancy. Sequential success in acceptance testing leaves concurrency untested.

**Diagnosis in this case**  The acceptance fixture missed burst concurrency and exhausted the shared pool at open.

**Immediate response**  Limit optional work and protect urgent actions. Shift traffic only within verified capacity.

**Correction and validation**  Add realistic burst and reconnect tests using safe fixtures. Prove throughput, latency and post-burst drain with one failure.

**Escalation**  Involve the release manager and service owner.

> Client update • Opening demand exhausted shared capacity. We’re protecting existing work and testing recovery under representative load. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Was UAT therefore worthless?

It validated user behavior within scope. Separate load and resilience tests were missing.

<a id="case-39-08-10"></a>

### 39.08.10 · Trading session affected after deployment — what would you check and do next?

**Syllabus**  Trading session affected after deployment

**Initial report**  Both old and new adapters attempt the same FIX login during rollout.

**First question**  Did the controller enforce exclusive session ownership?

~~~text
grep -F '39.08.10' evidence.tsv
rolling_update surge=1 two_pods_same_sender peer=duplicate_logon
~~~

> Interview opening • I would reconstruct writer ownership during the rollout. Simultaneous outbound activity is different from a harmless reconnect on a replacement instance.

**Diagnosis in this case**  A generic stateless rollout briefly created two session writers.

**Immediate response**  Stop overlapping activation and verify the authoritative connection, session counters and live orders with the peer.

**Correction and validation**  Require fenced transfer and readiness by ownership. Rehearse roll-forward and rollback while preserving one session.

**Escalation**  Involve the release manager and service owner.

> Client update • Two instances briefly controlled one session. We’re verifying a single owner and reconciling messages across the change. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why not rely on the broker rejecting one connection?

Rejection can disrupt the healthy owner and does not reconcile divergent local state.

### Quick revision

Freeze expansion, identify the actual serving version and compare matched control traffic. Check compatibility with state already written before reversing a change.

### Solved practice

**A new build repeatedly exits before readiness. Is the application code failing or did its startup contract change?**

Hint — build=B4 exit=2 required_config=country_map file=absent

**Solution**  The release introduced a required file that packaging omitted. Freeze rollout and retain compatible healthy instances. Verify migrations before any reversal. Bundle required assets and add a clean-runtime boot test. Confirm readiness and representative business calls.

**Both old and new adapters attempt the same FIX login during rollout. Did the controller enforce exclusive session ownership?**

Hint — rolling_update surge=1 two_pods_same_sender peer=duplicate_logon

**Solution**  A generic stateless rollout briefly created two session writers. Stop overlapping activation and verify the authoritative connection, session counters and live orders with the peer. Require fenced transfer and readiness by ownership. Rehearse roll-forward and rollback while preserving one session.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)
- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

---

<a id="ch-39-09"></a>

## 39.09  Multi-Asset Scenarios

Reconstruct the economics from an independently verified product specification and the correct effective time. The numbers and policies are fictional. A real dispute needs the contract, venue methodology and statement applicable to that event. Match the exact instrument, effective date and account. Align units, conventions, side, currency and timestamps, then independently recompute the disputed result. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-09-01"></a>

### 39.09.01 · Incorrect futures multiplier — what would you check and do next?

**Syllabus**  Incorrect futures multiplier

**Initial report**  A futures P&L estimate is exactly half the clearing statement.

**First question**  Which multiplier and quote units apply to this exact contract?

~~~text
grep -F '39.09.01' evidence.tsv
long=3 move=4 points configured=25 official_fixture=50 per point
~~~

> Interview opening • I would hold contract count and price change constant. A twofold difference matching the contract-size ratio points to the selected instrument.

**Diagnosis in this case**  The mapping selected a smaller contract. The correct gain is 3 × 4 × 50 = 600 versus 300 displayed.

**Immediate response**  Flag valuations and hold dependent risk increases until the contract is verified. Preserve original trades.

**Correction and validation**  Key contract specifications by product and effective date. Test one-tick value and clearing reconciliation.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The displayed gain used the smaller contract size. We’re checking positions and recalculating affected amounts. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Can you reuse this multiplier for other futures?

No. Use each contract’s current point value and quote convention.

<a id="case-39-09-02"></a>

### 39.09.02 · Incorrect margin calculation — what would you check and do next?

**Syllabus**  Incorrect margin calculation

**Initial report**  The risk screen shows less collateral required than clearing.

**First question**  Are both figures for the same portfolio, model version and valuation instant?

~~~text
grep -F '39.09.02' evidence.tsv
base_requirement=12000 approved_addon=3000 screen=12000
~~~

> Interview opening • I would reconcile base margin and additions separately. A difference equal to the concentration charge can remain even when the price inputs agree.

**Diagnosis in this case**  The local calculation omitted a fictional concentration add-on. Expected total is 15,000.

**Immediate response**  Use the approved authoritative margin result and escalate the shortfall. Do not infer margin from notional alone.

**Correction and validation**  Version parameters, offsets and add-ons together. Reconcile component totals for the same portfolio snapshot.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The local estimate omitted an additional margin charge. We’re checking the corrected requirement with the clearing source. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Could two legitimate models differ?

Yes. Initial versus maintenance, house versus clearing and offset eligibility can all differ.

<a id="case-39-09-03"></a>

### 39.09.03 · Futures rollover issue — what would you check and do next?

**Syllabus**  Futures rollover issue

**Initial report**  A roll dashboard reports completion but the front contract still has exposure.

**First question**  Which legs actually filled and in what ratio?

~~~text
grep -F '39.09.03' evidence.tsv
old_long=10 sold_old=7 bought_new=10
~~~

> Interview opening • I would reconcile old and new expiries separately. A complete new leg cannot offset an unclosed position in the old contract by assumption.

**Diagnosis in this case**  The workflow treated completion of the new leg as completion of both. Three old contracts remain long.

**Immediate response**  Escalate residual and combined exposure to the desk. Never automatically repeat the full spread.

**Correction and validation**  Track each leg and ratio with independent fills and reconcile both expiries. Test a partial first leg.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • Three contracts remain in the old expiry. The desk is checking exposure and the time left to act. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Is the new position simply ten contracts?

It includes ten new and three old with distinct maturities and potentially different risk.

<a id="case-39-09-04"></a>

### 39.09.04 · Expired contract trading — what would you check and do next?

**Syllabus**  Expired contract trading

**Initial report**  The router offers a contract after its last permitted trading time.

**First question**  Did validation use maturity or the actual venue cutoff?

~~~text
grep -F '39.09.04' evidence.tsv
last_trade=14:00Z accepted_locally=14:03Z delivery_date=later
~~~

> Interview opening • I would compare the last trading instant with the delivery date. An instrument can still exist for settlement after order entry closes.

**Diagnosis in this case**  The eligibility rule used delivery date instead of the last trading instant.

**Immediate response**  Disable affected new routing and verify any broker responses. Escalate open exposure ahead of settlement.

**Correction and validation**  Load venue calendars and product-specific last-trade rules. Test before, at and after cutoff with the correct time zone.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The contract is past its trading cutoff. We’re checking outstanding instructions and delivery obligations. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Why not roll the order automatically?

A new expiry is a different economic instruction requiring authority.

<a id="case-39-09-05"></a>

### 39.09.05 · Incorrect option strike mapping — what would you check and do next?

**Syllabus**  Incorrect option strike mapping

**Initial report**  An option request for strike 125 selects 12.5.

**First question**  Did the adapter apply the correct decimal scale and series identifier?

~~~text
grep -F '39.09.05' evidence.tsv
wire_strike=125000 source_scale=1000 local_scale=10000
~~~

> Interview opening • I would compare the canonical series with the encoded strike before examining option valuation. A constant tenfold difference suggests scaling.

**Diagnosis in this case**  The adapter divided by an extra factor of ten. The intended strike is 125.

**Immediate response**  Stop affected series and verify the actual counterpart instrument before further action.

**Correction and validation**  Match underlying, strike, right, expiry, deliverable and multiplier. Test adjusted and ordinary series against reference data.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The strike mapping points to the wrong series. We’re verifying the affected contracts and orders. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Is the symbol alone sufficient?

Display symbols can abbreviate adjusted terms. Use the authoritative series identity and deliverable.

<a id="case-39-09-06"></a>

### 39.09.06 · Option expiry issue — what would you check and do next?

**Syllabus**  Option expiry issue

**Initial report**  A client disputes an option expiry processing result.

**First question**  Which cutoffs, exercise policy and underlying reference applied?

~~~text
grep -F '39.09.06' evidence.tsv
broker_instruction_cutoff=15:30 local_time receipt=15:37 market_close=16:00
~~~

> Interview opening • I would reconstruct the receipt time in the broker’s timezone. Market close and the operative instruction cutoff can differ.

**Diagnosis in this case**  The instruction missed the agreed broker deadline despite preceding the market close.

**Immediate response**  Escalate immediately to the authorized options desk. Confirm recorded instruction and actual outcome without promising exercise.

**Correction and validation**  Version expiry calendars, broker deadlines and exception handling. Reconcile resulting cash or underlying positions.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The instruction reached the broker after its agreed cutoff. We’re confirming the final exercise status. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Does in-the-money status guarantee a specific outcome?

No. Verify product style, broker and clearing rules, instructions and applicable exceptions.

<a id="case-39-09-07"></a>

### 39.09.07 · Incorrect bond accrued interest — what would you check and do next?

**Syllabus**  Incorrect bond accrued interest

**Initial report**  Accrued interest differs on a fixed-rate bond.

**First question**  What coupon period, day-count basis and settlement date were used?

~~~text
grep -F '39.09.07' evidence.tsv
face=100000 annual_coupon=6% semiannual elapsed=60 period=180 system=500
~~~

> Interview opening • I would calculate the period coupon first, then apply the agreed accrued fraction. A different day-count convention can change the invoice without a price error.

**Diagnosis in this case**  For the stated simple period fraction, coupon is 3,000 and accrued amount is 3,000 × 60/180 = 1,000. The system halved the coupon twice.

**Immediate response**  Hold the disputed cash confirmation and check schedule, ex-coupon terms and basis with operations.

**Correction and validation**  Apply frequency once and validate accrual around coupon dates against an independent source.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • We’re recalculating accrued interest using the agreed coupon dates and convention. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Would this formula apply unchanged to every bond?

No. Irregular periods, day counts, floating coupons and market conventions can change it.

<a id="case-39-09-08"></a>

### 39.09.08 · Clean and dirty price mismatch — what would you check and do next?

**Syllabus**  Clean and dirty price mismatch

**Initial report**  A bond confirmation differs from the quote by exactly 1.25 per 100.

**First question**  Was the quote clean and was interest already included in settlement?

~~~text
grep -F '39.09.08' evidence.tsv
clean=98.50 accrued=1.25 face=200000 invoiced=199500
~~~

> Interview opening • I would align quotation basis and face amount before alleging a price difference. Adding accrued interest reconciles this invoice.

**Diagnosis in this case**  Dirty price is 99.75 per 100. At 2,000 units of 100 the invoice is 199,500 before other charges. The comparison mixed price bases.

**Immediate response**  Explain the conversion and withhold any duplicate interest adjustment.

**Correction and validation**  Label clean, accrued and dirty separately. Test the invoice against principal and accrued legs once.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The two prices use different interest conventions. We’re verifying the invoice, including accrued interest. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  What is the clean amount?

98.50 × 2,000 = 197,000. Accrued interest contributes 2,500.

<a id="case-39-09-09"></a>

### 39.09.09 · Incorrect FX value date — what would you check and do next?

**Syllabus**  Incorrect FX value date

**Initial report**  The FX confirmation settles one business day later than expected.

**First question**  Do both currency calendars permit the proposed value date?

~~~text
grep -F '39.09.09' evidence.tsv
illustrative T+2 trade=Mon Tue=valid Wed=currency_B_holiday Thu=valid
~~~

> Interview opening • I would mark eligible days on both currency calendars. One local holiday can move the joint settlement date even when the pair’s standard lag is correct.

**Diagnosis in this case**  The local calendar counted Wednesday for both currencies. The agreed fixture requires two jointly eligible days, yielding Thursday.

**Immediate response**  Confirm instructions with settlement operations and counterparties before changing either cash leg.

**Correction and validation**  Maintain pair-specific settlement rules and holiday versions. Recheck both currency legs and cutoff cases.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The calendars differ for one currency. We’re confirming the valid settlement date with both sides. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Are all spot pairs T+2?

No. Follow the applicable pair and market convention including exceptions.

<a id="case-39-09-10"></a>

### 39.09.10 · Incorrect currency conversion — what would you check and do next?

**Syllabus**  Incorrect currency conversion

**Initial report**  A EUR cash amount translated to USD is too low.

**First question**  Which currency is the base and what are the quote units?

~~~text
grep -F '39.09.10' evidence.tsv
EUR=10000 EURUSD=1.10 system_USD=9090.91
~~~

> Interview opening • I would write the units beside the rate and cancel them explicitly. This distinguishes an inverted operation from a stale market price.

**Diagnosis in this case**  The system divided where it should multiply. USD per EUR times EUR gives 11,000 USD.

**Immediate response**  Flag affected valuations and verify rate source, side and timestamp. Avoid altering original trade cash flows.

**Correction and validation**  Store explicit units and direction. Test direct and reciprocal conversions with rounding policy.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The conversion applied the rate in the wrong direction. We’re verifying both currency amounts. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  What changes for a USD-to-EUR conversion at the same illustrative rate?

Divide the USD amount by USD per EUR. Executable bid and ask can differ.

<a id="case-39-09-11"></a>

### 39.09.11 · Incorrect crypto funding payment — what would you check and do next?

**Syllabus**  Incorrect crypto funding payment

**Initial report**  A perpetual position shows a funding credit instead of a debit.

**First question**  What position, sign convention, instrument and funding instant apply?

~~~text
grep -F '39.09.11' evidence.tsv
linear_long_notional=20000 interval_rate=0.01% positive_rate_longs_pay ledger=+2
~~~

> Interview opening • I would verify side and sign at the funding timestamp before disputing the rate. Correct magnitude with reversed cash direction is a posting issue.

**Diagnosis in this case**  Under this fictional convention a long pays 20,000 × 0.0001 = 2. The ledger inverted the sign.

**Immediate response**  Reconcile the eligible position and interval with the venue statement. Avoid another adjustment until existing postings are traced.

**Correction and validation**  Version sign and instrument formulas. Test both sides and repeated settlements using a unique interval key.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The funding payment appears with the opposite sign. We’re checking the position and ledger entry. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Should an annual rate be multiplied directly by notional?

No. Apply the contract’s precise interval and conversion conventions.

<a id="case-39-09-12"></a>

### 39.09.12 · Crypto liquidation dispute — what would you check and do next?

**Syllabus**  Crypto liquidation dispute

**Initial report**  A client claims liquidation occurred above the last traded trigger.

**First question**  Which mark, collateral mode and threshold governed the event?

~~~text
grep -F '39.09.12' evidence.tsv
fixture equity_at_mark=940 maintenance=1000 last_trade_based_equity=1130
~~~

> Interview opening • I would reconstruct the contractual trigger from the event-time mark and margin state. A last-trade chart alone cannot disprove a mark-based trigger.

**Diagnosis in this case**  Under the stated venue model mark-based equity fell below maintenance even though the last-trade estimate did not.

**Immediate response**  Preserve margin snapshots, funding, fills and timestamps. Escalate to authorized risk review without promising reversal.

**Correction and validation**  Expose mark and maintenance inputs and replay the venue-specific calculation including fees and collateral. Reconcile execution separately.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • We’re reviewing the event-time reference price, account equity and applicable liquidation rule. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Does crossing a threshold prove the final fill price was correct?

No. Trigger eligibility and subsequent liquidation execution are separate investigations.

<a id="case-39-09-13"></a>

### 39.09.13 · Delayed blockchain deposit — what would you check and do next?

**Syllabus**  Delayed blockchain deposit

**Initial report**  A transfer appears on-chain but is not credited to the account.

**First question**  Is the network correct and has the platform’s finality threshold been met?

~~~text
grep -F '39.09.13' evidence.tsv
network=expected confirmations=3 fictional_policy=6 credit=held
~~~

> Interview opening • I would compare confirmed depth with the platform’s credit rule. A visible transfer below that threshold differs from a failed credit after eligibility.

**Diagnosis in this case**  The deposit has not reached the example platform’s confirmation threshold. Visibility alone is insufficient.

**Immediate response**  Provide the observed status and next check. Avoid duplicate transfer instructions and never request private keys.

**Correction and validation**  Reconcile network, transaction, destination and memo where applicable. Verify a single credit after eligibility and screening.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The transfer is visible and still awaiting the required confirmation depth. We’re monitoring its status. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  What if confirmations drop?

A chain reorganization or indexer inconsistency may affect status. Follow the supported network’s finality and escalation policy.

<a id="case-39-09-14"></a>

### 39.09.14 · ETF NAV discrepancy — what would you check and do next?

**Syllabus**  ETF NAV discrepancy

**Initial report**  An ETF trades at 101 while the displayed NAV is 100.

**First question**  Are price and NAV in the same currency and as of the same time?

~~~text
grep -F '39.09.14' evidence.tsv
market=101 at 14:00 NAV=100 prior_close underlying_market=closed
~~~

> Interview opening • I would align valuation times before measuring a premium. A price compared with an earlier valuation can imply a misleading difference.

**Diagnosis in this case**  The apparent 1% premium uses a stale comparison. It does not establish that the fund is mispriced.

**Immediate response**  Label valuation time and verify official NAV, market spread and underlying sessions before raising a booking correction.

**Correction and validation**  Align valuation timestamps and sources. Distinguish an indicative estimate from official NAV in the display.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The comparison used an older valuation. We’re aligning timestamps before assessing the difference. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Can a real premium persist?

Yes. Liquidity, transaction costs and limits on creation or redemption can affect convergence.

<a id="case-39-09-15"></a>

### 39.09.15 · Incorrect stock borrowing fee — what would you check and do next?

**Syllabus**  Incorrect stock borrowing fee

**Initial report**  Stock borrow accrual exceeds a trader’s one-day estimate.

**First question**  Are principal basis, rate, day count and accrual days identical?

~~~text
grep -F '39.09.15' evidence.tsv
fictional_basis=120000 annual_rate=3% days=3 denominator=360 fee=30
~~~

> Interview opening • I would separate the annualized rate from the number of chargeable days. A threefold amount over a weekend fits the stated accrual convention.

**Diagnosis in this case**  A weekend interval accrued three days. 120,000 × 0.03 × 3/360 = 30, versus 10 for one day.

**Immediate response**  Reconcile agreed collateral basis, rate changes and dates with the lending statement before adjusting.

**Correction and validation**  Store effective rates and calendar-day accruals. Test weekends, partial returns and repricing.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The fee covers three calendar days. We’re checking the accrual interval and agreed rate. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Is market value always the fee basis?

No. The agreement may specify collateral value, rounding or another basis. Use the actual contract.

### Quick revision

Match the exact instrument, effective date and account. Align units, conventions, side, currency and timestamps, then independently recompute the disputed result.

### Solved practice

**A futures P&L estimate is exactly half the clearing statement. Which multiplier and quote units apply to this exact contract?**

Hint — long=3 move=4 points configured=25 official_fixture=50 per point

**Solution**  The mapping selected a smaller contract. The correct gain is 3 × 4 × 50 = 600 versus 300 displayed. Flag valuations and hold dependent risk increases until the contract is verified. Preserve original trades. Key contract specifications by product and effective date. Test one-tick value and clearing reconciliation.

**Stock borrow accrual exceeds a trader’s one-day estimate. Are principal basis, rate, day count and accrual days identical?**

Hint — fictional_basis=120000 annual_rate=3% days=3 denominator=360 fee=30

**Solution**  A weekend interval accrued three days. 120,000 × 0.03 × 3/360 = 30, versus 10 for one day. Reconcile agreed collateral basis, rate changes and dates with the lending statement before adjusting. Store effective rates and calendar-day accruals. Test weekends, partial returns and repricing.

### Further reading

- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [Bitcoin / Confirmations](https://developer.bitcoin.org/devguide/block_chain.html)
- [Deribit / Inverse and linear perpetuals](https://support.deribit.com/hc/en-us/articles/31424954847133-Inverse-Perpetual)
- [SEC / ETF mechanics](https://www.investor.gov/introduction-investing/investing-basics/glossary/authorized-participants)
- [ISLA / Securities lending](https://www.islaemea.org/assets/smart-pdfs/isla-securities-lending-market-report-march-2021/files/downloads/ISLA_SLReport_Feb2021_final.pdf)
- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)

---

<a id="ch-39-10"></a>

## 39.10  Major Incident Simulations

Run each simulation independently. Name a commander, technical leads, scribe, business validator and update owner. Track outstanding orders separately from infrastructure status. Declare on credible impact, identify the exposed population and protect urgent controls. Assign parallel evidence checks, choose one intervention and set an explicit stop condition. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-10-01"></a>

### 39.10.01 · Complete trading platform outage — what would you check and do next?

**Syllabus**  Complete trading platform outage

**Initial report**  13:30 UTC. All desks lose order entry and status during the opening burst.

**First question**  Can the desk still control live exposure through any independent channel, and what failed across both sites?

~~~text
grep -F '39.10.01' evidence.tsv
13:31 edge=up both sites auth_dependency=timeout broker_live_orders=64
~~~

> Interview opening • I would test the dependency shared by both sites before ordering another site transfer. Independent healthy applications cannot offset a common identity outage.

**Diagnosis in this case**  Both sites depend on one inaccessible identity endpoint. Application replicas alone cannot restore admission.

**Immediate response**  Declare a major incident, protect approved cancellation channels, assign all 64 orders to reconciliation and contain retries. Never disable authentication.

**Correction and validation**  Restore the authorized identity path, validate existing and fresh identities, reconcile all orders and reopen in cohorts. Exercise independent identity recovery.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Trading access is disrupted across both sites. We’re coordinating continuity procedures and checking outstanding orders. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  How do you sequence updates?

Name a commander and communications owner immediately. State confirmed scope, fallback, unknown exposures and a timed update. Confirm business recovery before closure.

<a id="case-39-10-02"></a>

### 39.10.02 · Multiple clients unable to trade — what would you check and do next?

**Syllabus**  Multiple clients unable to trade

**Initial report**  13:32 UTC. Four institutions cannot trade while another eight continue normally.

**First question**  Which configuration, entitlement service or gateway shard do the four share?

~~~text
grep -F '39.10.02' evidence.tsv
affected=4/12 profile_revision=R9 on shard S2; unchanged R8 passes same workflow
~~~

> Interview opening • I would compare affected accounts with an unaffected shard. A shared mapping change explains a sharp client boundary better than a platform-wide outage.

**Diagnosis in this case**  A shared permission mapping in R9 removed the required account associations for one shard.

**Immediate response**  Freeze propagation, isolate the affected cohort and verify that permissions were removed without exposing another tenant. Keep client communications separate.

**Correction and validation**  Restore the approved mapping and run allowed and denied tests per tenant. Expand only after desk validation and add staged policy comparison.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Several accounts cannot trade. We’re checking the affected permission mapping and protecting existing order access. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why avoid a global restart?

Healthy clients still have active exposure and restart does not repair the mapping. Bound the intervention to the failing cohort.

<a id="case-39-10-03"></a>

### 39.10.03 · Exchange connectivity outage — what would you check and do next?

**Syllabus**  Exchange connectivity outage

**Initial report**  13:35 UTC. Both links to one exchange are down with orders resting.

**First question**  Is the outage local, venue-wide or an isolated participant problem? What are the venue’s order-handling rules?

~~~text
grep -F '39.10.03' evidence.tsv
independent paths fail; venue bulletin=matching suspended; last confirmed working=32
~~~

> Interview opening • I would confirm market status independently of our gateway. A venue suspension leaves a separate question about orders already accepted.

**Diagnosis in this case**  The simulated venue has suspended matching. Transport loss does not establish cancellation of the 32 orders.

**Immediate response**  Engage exchange operations and the desk, hold new instructions and obtain authoritative open-order state. Do not route replacements while prior exposure is unknown.

**Correction and validation**  Follow the venue restart process, verify open orders and sequence recovery, then test approved flow. Rehearse venue-halt controls.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • The venue has suspended matching. We’re confirming the status of resting orders and available cancellation channels. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  What if another venue remains open?

Only eligible new intent may use approved routes. Confirm restrictions, prior exposure and client instructions first.

<a id="case-39-10-04"></a>

### 39.10.04 · Market-wide volatility incident — what would you check and do next?

**Syllabus**  Market-wide volatility incident

**Initial report**  13:37 UTC. Market volatility triggers a tenfold burst and pending cancels accumulate.

**First question**  Is a venue halt, local processing limit or retry feedback driving the delay?

~~~text
grep -F '39.10.04' evidence.tsv
new_orders=9000/s capacity=6000/s cancel_queue_age=9s shared_workers=true
~~~

> Interview opening • I would separate legitimate halt responses from delayed cancellation traffic. A starved shared queue can create risk even where trading continues.

**Diagnosis in this case**  The burst saturated a shared worker pool and starved risk-reducing activity. Halted names generated additional rejects.

**Immediate response**  Activate approved admission controls for new flow, preserve execution intake and cancel capacity, coordinate halt status and monitor oldest age.

**Correction and validation**  Separate urgent queues, enforce bounded retries and load-test burst and restart phases. Require queue recovery and desk validation.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Heavy activity is delaying some requests. We’re prioritizing cancellation access and confirming market status by instrument. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  How fast is backlog growing before mitigation?

At least 3,000 new orders per second under these simplified rates, before cancels and retries. State assumptions and time to exhaustion.

<a id="case-39-10-05"></a>

### 39.10.05 · Market data provider outage — what would you check and do next?

**Syllabus**  Market data provider outage

**Initial report**  13:40 UTC. All desks receive frozen prices from their primary vendor.

**First question**  Which instruments, venues and dependent algorithms consume the stale feed? Is the alternate equivalent?

~~~text
grep -F '39.10.05' evidence.tsv
primary_age=48s all receivers; vendor_notice=distribution outage; secondary lacks venue Y
~~~

> Interview opening • I would compare independent provider status and the backup entitlement list. A healthy alternate with partial coverage cannot support every affected symbol.

**Diagnosis in this case**  The primary distribution outage is confirmed. The alternate cannot cover all entitled markets.

**Immediate response**  Mark data stale, pause unsafe automation and use the validated alternate only for supported names. Keep venue Y restricted and protect cancels.

**Correction and validation**  Obtain consistent snapshots, reconcile sequences and compare independent prices before release. Maintain a tested entitlement and coverage matrix.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • The main price source is interrupted. We’re confirming which markets have verified alternate coverage. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why not switch the entire universe?

Coverage, symbology, depth and licensing differ. An apparently fresh substitute may represent another instrument.

<a id="case-39-10-06"></a>

### 39.10.06 · Database primary failure — what would you check and do next?

**Syllabus**  Database primary failure

**Initial report**  13:42 UTC. The order database primary fails with several ambiguous commits.

**First question**  Which replica is eligible and can the former writer still accept traffic?

~~~text
grep -F '39.10.06' evidence.tsv
primary=isolated quorum=healthy replica_applied=980 last_known_ack=983
~~~

> Interview opening • I would compare the primary’s last acknowledged position with the replica’s durable log. Three positions in doubt do not necessarily mean three lost trades.

**Diagnosis in this case**  Storage loss isolated the primary. Three acknowledged log positions are beyond the visible replica checkpoint.

**Immediate response**  Gate writes, fence the old owner and involve the database lead. Determine durable log recovery and external effects before accepting retries.

**Correction and validation**  Promote only an eligible consistent replica, reconcile through the last known obligations and test ambiguous-commit recovery. Monitor replication after promotion.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • We’re reconciling recent database activity before reopening writes. Some outcomes remain unconfirmed. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Are three positions necessarily three lost orders?

No. They are log positions. Inspect durable replay and the actual business transactions before declaring loss.

<a id="case-39-10-07"></a>

### 39.10.07 · Data center failover — what would you check and do next?

**Syllabus**  Data center failover

**Initial report**  13:44 UTC. The active data center is unreachable. Warm standby has capacity but cannot log on to one broker.

**First question**  Is the primary fenced, and are all secondary network identities authorized?

~~~text
grep -F '39.10.07' evidence.tsv
primary_fence=confirmed standby_source=DR2 broker_allowlist=DR1 only
~~~

> Interview opening • I would validate each recovery route independently. A site can be available while one counterparty still rejects its secondary address.

**Diagnosis in this case**  A facility outage triggered failover. An outdated contingency allowlist blocks one secondary route.

**Immediate response**  Activate validated services independently and hold that broker’s new flow. Request the approved network update and external order status through the contingency desk.

**Correction and validation**  Verify both paths, recover session and ledger state, reopen per route and plan failback separately. Certify secondary egress during regular drills.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Most recovery connections are being checked. One trading route remains unavailable pending counterparty validation. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Does RTO stop when servers start?

Only if that was the explicit milestone. Report time to usable business service and any still-restricted broker separately.

<a id="case-39-10-08"></a>

### 39.10.08 · Unreconciled executions after recovery — what would you check and do next?

**Syllabus**  Unreconciled executions after recovery

**Initial report**  13:47 UTC. Service is green after recovery but seven executions do not reconcile.

**First question**  Are these new obligations, repeated reports, reversals or late files?

~~~text
grep -F '39.10.08' evidence.tsv
seven breaks → four missing on local ledger, two replay copies, one bust pending
~~~

> Interview opening • I would reconcile by event identity and revision before netting totals. A missing range, replays and a reversal can conceal one another in a balance.

**Diagnosis in this case**  The recovery checkpoint skipped a range and the reconciliation import counted two replays. A bust still requires separate verification.

**Immediate response**  Hold affected downstream certification, recognize potential exposure and verify each identity and correction with the broker. Avoid netting differences away.

**Correction and validation**  Recover four confirmed fills once, classify two repeats and apply the validated reversal. Reconcile positions, gross cash and allocations before sign-off.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Some execution records remain unreconciled after recovery. We’re confirming each disputed event with the broker. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  What do you tell management before the bust is resolved?

Six discrepancies have a verified disposition. One correction is outstanding with a named owner and deadline. State remaining risk and next update.

<a id="case-39-10-09"></a>

### 39.10.09 · Production release failure before market open — what would you check and do next?

**Syllabus**  Production release failure before market open

**Initial report**  13:20 UTC. A release fails ten minutes before open. Backout takes six minutes and validation three.

**First question**  Is the prior artifact compatible with state already written, and when is the last safe decision?

~~~text
grep -F '39.10.09' evidence.tsv
new_schema=additive old_reader_test=pass candidates_ready=0/4 baseline_healthy=true
~~~

> Interview opening • I would compare time to opening with verified recovery and validation time. A nominally compatible backout still leaves just one minute for complications.

**Diagnosis in this case**  The candidate lacks required startup configuration. Backout is compatible in this exercise, but margin is only one minute without contingency.

**Immediate response**  Freeze the deployment, engage emergency authority immediately and retain the known-good path. Announce contingency if validation cannot finish safely.

**Correction and validation**  Verify active digest, limits, sessions, prices and cancellation before opening. Add preflight validation and an earlier change freeze.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • The new release failed readiness checks. We’re validating the prior version and will confirm opening readiness separately. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  What if the old reader fails the compatibility test?

Do not revert blindly. Preserve state and use an approved compatible repair or delayed opening with the business continuity plan.

<a id="case-39-10-10"></a>

### 39.10.10 · Critical incident involving multiple vendors — what would you check and do next?

**Syllabus**  Critical incident involving multiple vendors

**Initial report**  13:50 UTC. Network, broker and application vendors each report green while acknowledgements are delayed.

**First question**  Can all parties trace the same request across agreed UTC boundaries with known clock accuracy?

~~~text
grep -F '39.10.10' evidence.tsv
gateway_send=13:50:00.010 peer_receive=.018 peer_reply=.024 local_ingress=.032 blotter=13:50:05.032
~~~

> Interview opening • I would align a common request across vendor boundaries. Milliseconds on the wire followed by five seconds inside the local display path narrow the investigation.

**Diagnosis in this case**  The first large interval is local ingress to display. A delayed consumer checkpoint confirms an internal projection bottleneck.

**Immediate response**  Assign one coordinator, obtain authoritative status for live orders and keep users from resubmitting. Give each vendor only its authorized evidence.

**Correction and validation**  Recover the consumer from its safe checkpoint, verify complete order visibility and establish shared boundary timestamps for future cases.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Responses are reaching us, but the order view is delayed. We’re reconciling the backlog and checking current order status. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why keep the vendor bridge open after locating the interval?

Verify the comparison on several requests and confirm counterparty state. Release teams when their evidence and follow-up owners are recorded.

### Quick revision

Declare on credible impact, identify the exposed population and protect urgent controls. Assign parallel evidence checks, choose one intervention and set an explicit stop condition.

### Solved practice

**13:30 UTC. All desks lose order entry and status during the opening burst. Can the desk still control live exposure through any independent channel, and what failed across both sites?**

Hint — 13:31 edge=up both sites auth_dependency=timeout broker_live_orders=64

**Solution**  Both sites depend on one inaccessible identity endpoint. Application replicas alone cannot restore admission. Declare a major incident, protect approved cancellation channels, assign all 64 orders to reconciliation and contain retries. Never disable authentication. Restore the authorized identity path, validate existing and fresh identities, reconcile all orders and reopen in cohorts. Exercise independent identity recovery.

**13:50 UTC. Network, broker and application vendors each report green while acknowledgements are delayed. Can all parties trace the same request across agreed UTC boundaries with known clock accuracy?**

Hint — gateway_send=13:50:00.010 peer_receive=.018 peer_reply=.024 local_ingress=.032 blotter=13:50:05.032

**Solution**  The first large interval is local ingress to display. A delayed consumer checkpoint confirms an internal projection bottleneck. Assign one coordinator, obtain authoritative status for live orders and keep users from resubmitting. Give each vendor only its authorized evidence. Recover the consumer from its safe checkpoint, verify complete order visibility and establish shared boundary timestamps for future cases.

### Further reading

- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)

---

<a id="ch-39-lab"></a>

## 39.lab  How to investigate an unfamiliar incident

The ten categories contain 141 independent fictional situations. Each case has a reference such as 39.01.09. Use the scenario library for an unrevealed question, the notes for a worked response and the evidence file for an independent investigation. The ten-minute update interval is an example, not a universal SLA.

### What do you record from the initial complaint?

**Syllabus**  Initial alert or client complaint · Business context · Available evidence

Capture the reported action, business deadline, affected scope, first bad time, last good event and one safe identifier. Establish who controls outstanding risk and which alternatives are approved. Preserve original data under access controls and work from a sanitized timeline. Distinguish the reporter’s experience from what the system has proven.

**Interview follow-up**  What if the ticket says simply “orders down”?

Ask whether the problem affects submit, cancel, visibility or all activity. Establish account and route scope, representative IDs, external exposure and time to harm.

### How do you avoid guessing from the symptom?

**Syllabus**  Questions to ask · Initial hypotheses · Investigation order

State at least two plausible explanations and one observation that separates them. For a duplicate execution compare separate trades, a replay, two log copies and a repeated posting. Start with safety and the last independently confirmed boundary. Move forward through the workflow and compare a healthy peer. Choose the least disruptive check that can change your next action.

**Interview follow-up**  Why not restart before taking evidence?

A restart can discard transient state, disturb a healthy writer, trigger replay and temporarily conceal the cause.

### How do you query the fictional evidence?

**Syllabus**  Commands and queries · Sample outputs

Download evidence.tsv from this chapter or Syllabus → Practice files. Each tab-separated record contains case ID, category, report and observation. The file deliberately omits the model answer. Use fixed-string search for a case ID or the Python standard library for portable lookup in the training folder.

~~~bash
grep -F '39.01.09' evidence.tsv
~~~

~~~python
import csv
with open("evidence.tsv", encoding="utf-8", newline="") as f:
    rows = {row["case_id"]: row for row in csv.DictReader(f, delimiter="\t")}
assert len(rows) == 141
print(rows["39.01.09"]["observation"])
~~~

~~~text
17=E7 32=40 seen_twice second_43=Y broker_fills=1 ledger_postings=2
~~~

These are compact observations, not complete wire messages or live system records. For Linux and database cases, the command before the arrow illustrates a potential source of evidence. Never execute arbitrary text from a log.

**Interview follow-up**  How do you check whether apparent duplication is economic?

Count independent broker executions and compare actual durable ledger effects for the same scoped ID, event type and revision.

### What evidence supports the diagnosis?

**Syllabus**  Reasoning · Root cause

The example shows one broker fill, two observations and two postings. A duplicate ingestion effect is supported. A replay flag alone would not establish it. Inspect transactional receipt handling before claiming the exact code defect. Keep the observation, inference, confirmed cause and unresolved questions distinct.

**Reasoning from competing hypotheses**  A delayed UI and a missing ledger entry both look like “no fill” to the dealer. A committed execution at the expected version weakens the missing-ledger hypothesis. A healthy projection through that same version weakens the backlog hypothesis. State which observation would falsify your preferred explanation before taking corrective action.

**Interview follow-up**  What would overturn that answer?

Two legitimate scoped broker trades, an explicit correction or a report that duplicated rows only through its query would change the conclusion.

### How do you combine mitigation, recovery and permanent repair?

**Syllabus**  Immediate mitigation · Recovery risks · Permanent resolution · Validation

Contain new harm while preserving the ability to cancel and receive fills. Identify what can go wrong during the intervention, who may approve it and the exact condition for stopping. Compare against a known-good path before and after. Reconcile the original affected population and downstream state, then observe new activity under representative load.

For E7, retain the valid 40-share execution and reverse only the verified extra effect through the approved ledger process. Record identity and effect atomically, then simulate failure between commit and acknowledgement. Confirm one economic posting, a visible replay and correct position.

**Interview follow-up**  What if the original posting was already reversed?

Reconstruct the complete correction chain. A second reversal could create the opposite error.

### What do the client and escalation owner need?

**Syllabus**  Client communication · Escalation · Prevention

Give the client a scoped fact, a safe action and the next update time. Provide the technical owner a sanitized timeline, artifact identity, hypothesis, evidence and decision deadline. Escalate immediately if exposure, time or access exceeds your authority. Replace a generic lesson such as “monitor closely” with a named prevention action, owner and reproducible test.

**Interview follow-up**  How do you avoid overpromising?

Promise the next update and action within your control. Do not guarantee a recovery time the evidence cannot support.

### How do you turn an investigation into a spoken interview answer?

**Syllabus**  Interview answer · Interviewer follow-up questions

Give the first report, the risk, one competing explanation, the deciding evidence, your safe response and the proof of restoration. Treat the diagnosis as the outcome of this fictional fixture rather than a universal explanation. Finish with prevention and invite the follow-up.

> In this simulation, the same execution appeared twice after reconnect. I checked the broker’s fill history against the posting ledger because two log entries alone would not prove a financial error. There was one broker execution and two postings. I would contain downstream publication, arrange an approved correction and test replay after commit. I would close only after the position and external statement agreed.

**Interview follow-up**  You only had a minute. What would you do first?

Preserve the original reference, prevent an unverified repeat and get an independent external status check in motion. Assign ownership and a timed update before deeper investigation.

### Quick revision

Treat every case as a decision under uncertainty. Say what observation would change your mind and how you would verify the outcome.

### Solved practice

**Pick 39.01.09 and 39.05.09. Both look like duplicates. Why do the repairs differ?**

Hint — Compare base records with rendered rows.

**Solution**  The first has two durable postings for one execution and requires a controlled correction. The second multiplies rows in a join. Correct the query grain without modifying legitimate fills.

**Run a two-minute drill for a random case, then grade it out of five.**

Hint — Use one point per criterion.

**Solution**  Award one each for risk and scope, a competing explanation, a discriminating check, safe mitigation with escalation, and independent recovery validation. Repeat with new evidence if any element was missing.

**The venue has 50 distinct keys, the desk has 48 and the intersection is 46. Reconstruct both exception populations.**

Hint — Think in sets rather than net totals.

**Solution**  Four venue-only and two desk-only keys require investigation. The net count difference of two conceals six mismatches. Reconcile price, quantity and allocations on the 46 shared keys as well.

### Five-stage interview · A broker confirms fills during a database incident

Try each question aloud before checking the reasoning. Related practice is in Project 20.

#### 1. The venue shows 120 executions, the gateway 120 receipts and the ledger 117 rows. Are exactly three trades missing?

Counts alone cannot prove it. Preserve the common cutoff and compare distinct economic keys, corrections and quantities. Hold affected downstream release. State the potential exposure and when the desk will hear the next verified update.

#### 2. Two of the 117 rows are repeats of existing IDs. How many keys may be absent?

Assuming 120 unique venue keys, 115 unique internal keys and no extras, five are missing. If one internal key is outside the venue set, the intersection falls to 114 and six are missing. Use both directions of the set difference.

#### 3. How do you decide where the break occurred?

Trace one absent key from venue evidence through raw gateway journal, message acknowledgment, consumer receipt, transaction outcome and position version. Compare with a neighboring successful key. A committed offset with no database receipt points to a different recovery path from a committed but invisible projection.

#### 4. The database recovers and the queue begins draining. Should you manually replay the missing five?

Establish current ownership, committed offsets and what is still queued. Avoid concurrent automatic and manual recovery. Recompute the break set at a fresh watermark and replay only verified outstanding events through the normal idempotent writer under authorization.

#### 5. What is your exit criterion and client update?

Require matched identities, quantities, cash, allocations and positions plus healthy processing lag over a defined interval. A defensible update is “Order entry is stable. We are verifying five execution records before releasing reports. The next update is due in 15 minutes.” Use the actual verified count.

### Further reading

- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
