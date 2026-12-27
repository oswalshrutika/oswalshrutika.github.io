# TradePrep  /  FIX Protocol

Subject 05  •  17 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [05.01  FIX Fundamentals](#ch-05-01)

- [05.02  FIX Versions and Encodings](#ch-05-02)

- [05.03  FIX Message Structure](#ch-05-03)

- [05.04  Essential FIX Tags](#ch-05-04)

- [05.05  FIX Session Messages](#ch-05-05)

- [05.06  Session Establishment](#ch-05-06)

- [05.07  Sequence Numbers](#ch-05-07)

- [05.08  Resend and Recovery](#ch-05-08)

- [05.09  Heartbeat and Connectivity Monitoring](#ch-05-09)

- [05.10  Order Messages](#ch-05-10)

- [05.11  Execution Reports](#ch-05-11)

- [05.12  FIX Rejections](#ch-05-12)

- [05.13  Market Data Messages](#ch-05-13)

- [05.14  Other Application Messages](#ch-05-14)

- [05.15  FIX Engine Architecture](#ch-05-15)

- [05.16  Advanced FIX Topics](#ch-05-16)

- [05.17  FIX Practical Exercises](#ch-05-17)

---

<a id="ch-05-01"></a>

## 05.01  FIX Fundamentals

A broker receives orders through one connection and reports trades through another. FIX gives both parties a vocabulary and rules for resuming the conversation.

### What problem did FIX solve?

**Syllabus**  History and purpose · Financial Information eXchange · Counterparties · Initiator and acceptor · Buy-side and sell-side usage

Financial Information eXchange began as an industry effort to standardize electronic buy-side and sell-side communication. A portfolio desk can route to multiple brokers without designing every instruction from scratch. The counterparties still agree on message subsets, fields, identities, schedules and supported workflows. The initiator opens the connection and sends Logon. The acceptor listens and validates it. Those roles do not determine who buys or sells.

**Session and business acceptance**  A well-framed message at the expected number can still violate a client limit. Record the transport result, session sequence decision and business response independently. If a valid order is rejected for risk, correcting that order requires a new authorized business request under the bilateral rules. Replaying bytes with an old sequence solves a different problem.

**Interview follow-up**  Can a broker initiate a connection back to a fund?

Yes. Network roles are agreed per session. A separate drop-copy connection may reverse the roles and has its own state.

### What makes FIX stateful compared with a REST endpoint or WebSocket?

**Syllabus**  Session and application layers · Stateful communication · FIX compared with REST and WebSocket

The classic session tracks expected incoming and next outgoing sequence numbers, identity and replay history across connections. The application layer describes economic requests and events. A healthy session can carry business rejects. REST commonly exposes independent requests and resource state. WebSocket provides full-duplex frames. Neither alone supplies an order replay contract. An API can implement equivalent guarantees explicitly.

**Interview follow-up**  Why use more than one interface?

A REST snapshot can recover current state while a sequenced stream distributes changes. Establish an overlapping checkpoint and deduplicate. Reconnecting a socket alone cannot fill a missing business interval.

### Quick revision

Separate transport, session continuity and economic state. Qualify every statement with the negotiated profile.

### Solved practice

**TCP connects and heartbeats work, but every buy rejects. Which layer should you inspect?**

Hint — Use the actual response type.

**Solution**  A 35=8 rejection with a business reason suggests comparing account permissions, instrument, quantity and profile. A 35=3 pointing at a field changes the diagnosis to session or syntax validation.

### Further reading

- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

---

<a id="ch-05-02"></a>

## 05.02  FIX Versions and Encodings

A version label affects schema, event semantics and session behavior. Two connections saying FIX can still need different translators.

### What changes between classic FIX versions?

**Syllabus**  FIX 4.0 and 4.1 overview · FIX 4.2 · FIX 4.4 · FIX 5.0 and service packs · FIXT 1.1

FIX 4.0 and 4.1 survive in legacy profiles with narrower message and field sets. Use each actual dictionary. 4.2 execution workflows commonly use ExecTransType 20 plus distinct partial and fill ExecType values. In 4.4 use trade, trade-correct and trade-cancel event codes F, G and H with current OrdStatus. FIX 5.0 and its service packs expand the application model. A service pack and any extension pack need an explicit compatibility decision.

**Interview follow-up**  Can an adapter copy every numeric tag unchanged?

No. LastShares became LastQty and a trade event is represented differently. Normalize to a typed event and encode to the destination’s agreed dictionary.

### How does FIXT 1.1 separate application and session versions?

**Syllabus**  Transport independence · Application version negotiation · FIX dictionaries

Classic 8=FIX.4.4 identifies the classic version. With 8=FIXT.1.1, logon DefaultApplVerID 1137 sets the default application version for the direction. A permitted message override uses ApplVerID 1128. For example 6 identifies FIX 4.4 and 9 FIX 5.0 SP2. Load the transport dictionary separately from application dictionaries. Negotiating a default does not make every message supported.

**Interview follow-up**  What if logon works but orders fail after migration?

Check the inbound application version resolved for that sender and actual message. A transport-only dictionary can recognize Logon and reject a valid application group.

### How do TagValue, FIXML, SBE and FIXP relate?

**Syllabus**  FIX TagValue encoding · FIX XML overview · Simple Binary Encoding · FIX Performance Session Layer overview · Version-specific differences

TagValue uses numbered fields with byte delimiters. FIXML expresses business data in XML and suits schema-driven integration. Simple Binary Encoding uses schema-defined layouts, compact primitives and controlled schema evolution. FIX Performance Session Layer defines session behavior for low-latency messaging with selected flow guarantees. FIXP is a session protocol and SBE is an encoding. Agree on framing, recovery and application semantics for the chosen combination.

**Interview follow-up**  Which choice is faster in production?

Measure decoding, allocation, persistence, queuing and tail latency using comparable business traffic. A binary codec cannot remove database waits or a slow consumer.

### Quick revision

Pin session, application, extension, encoding and broker profile separately.

### Solved practice

**Peer sends FIXT Logon with 1137=6 and an application message without 1128. Select the parser.**

Hint — Identify the layer for each message.

**Solution**  Use FIXT 1.1 for session handling and the agreed 4.4 application dictionary for that direction. A certified 1128=9 override would select 5.0 SP2 for that message.

### Further reading

- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)
- [FIX / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [QuickFIX / Release-specific data dictionaries](https://github.com/quickfix/quickfix/tree/master/spec)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-05-03"></a>

## 05.03  FIX Message Structure

A byte stream can contain half a message or several complete messages. A parser must find frame boundaries before interpreting business fields.

### Where exactly does BodyLength start and stop?

**Syllabus**  Standard header · Message body · Standard trailer · Tag-value pairs · SOH delimiter · BeginString · BodyLength · MsgType

A standard header identifies the session and message, a message-specific body carries fields and the trailer ends with CheckSum. In TagValue, ASCII SOH is byte 0x01. A printed vertical bar is for display. BeginString 8 comes first, BodyLength 9 second and MsgType 35 third. Count octets starting at the first byte of 35 through the SOH immediately before 10. This includes much of the header. An empty Heartbeat still has a nonzero length.

**Count bytes after encoding**  In the sample frame, BodyLength starts at the first byte of 35 and ends at the delimiter right before tag 10. Making the sender one ASCII byte longer adds one to the length, assuming no other changes. Recompute tag 9 first and then the checksum, since even a changed digit in tag 9 participates in that sum. Replacing SOH with a visible bar is for reading only.

**Interview follow-up**  What if only part of the frame has arrived?

Wait for the declared bounded payload and trailer. Reject unreasonable sizes according to policy. A TCP read boundary has no message significance.

### How do you verify identity, chronology and checksum?

**Syllabus**  MsgSeqNum · SenderCompID · TargetCompID · SendingTime · CheckSum

Check direction-specific 34, configured 49 and 56, and UTC SendingTime 52 with the agreed precision and tolerance. Sum all bytes from the 8 in BeginString through the SOH before CheckSum, reduce modulo 256 and format using three digits. Trailer tag 10 and its delimiter are excluded. This simple integrity check provides no sender authentication.

~~~FIX 4.4
8=FIX.4.4|9=47|35=0|49=FUND|56=BRKR|34=7|52=20260615-14:30:00|10=107|
~~~

**Interview follow-up**  Why might a copied log fail both checks?

A logger may redact a password, insert spaces, truncate subsecond precision or replace SOH with a multi-byte symbol. Verify against permitted original bytes.

### How does the dictionary constrain field ordering?

**Syllabus**  Field ordering requirements · Required and optional fields · Conditional fields · Custom fields · Repeating groups

Beyond required header and trailer positions, apply the schema and counterparty rules. A limit order typically requires Price conditionally. An optional field can become mandatory for a strategy. A private tag needs a mutually agreed type and placement. A repeating group starts with its count and each instance begins with its defined delimiter field. Group order matters even when a parser tolerates flexible ordinary body order.

**Interview follow-up**  Why is a flat map dangerous?

Repeated 269 and 270 values in a snapshot belong to different entries. A map keeping only the last value loses earlier levels.

### How do you parse nested groups and binary payloads?

**Syllabus**  Nested repeating groups · Data types · Encoded data fields · Message dictionary validation

Maintain group context recursively. Consume each nested count within its parent before resuming sibling fields. Parse quantities and prices as exact decimals with field-specific bounds. For length-delimited data such as 95/96, consume precisely the declared data octets before expecting the delimiter. Embedded SOH is permitted in data fields. Distinguish malformed syntax from an otherwise valid but prohibited order.

**A nested-group trace**  Suppose NoPartyIDs is 2. Party A has two sub-identifiers and Party B has none. Read A’s delimiter, consume A’s required fields and the two entries governed by its inner count, then return to the outer dictionary for B. Validate counts per parent. Flattening all values of one tag into a list loses this association. The Project 04 teaching parser deliberately handles only its specified flat group.

**Interview follow-up**  How would you test this parser?

Split a frame at every byte boundary, concatenate frames, vary decimal precision and group counts, include SOH in raw data and test bounded rejection of invalid lengths.

### Quick revision

Frame by byte length, validate the trailer, then apply the versioned message and group schema.

### Solved practice

**In a correct order change tag 38 from 9 to 10 shares while leaving other fields unchanged. What needs recomputation?**

Hint — Count digits and include the updated header in the sum.

**Solution**  BodyLength grows by one. Rewrite tag 9 and then recompute tag 10 over the complete new prefix. If 9 crosses a decimal width boundary, the longer length field also affects checksum.

### Further reading

- [FIX / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)

---

<a id="ch-05-04"></a>

## 05.04  Essential FIX Tags

Use the table as a release comparison. Each tag has an example, purpose and type. A dash means absent from the sampled dictionary. The last column combines FIXT 1.1 and FIX 5.0 SP2. Presence in a dictionary does not grant permission in every message. Listed codes are examples.

### How do you read a field in its proper context?

First choose session and application versions, then MsgType and group path. Check type, permitted codes, condition and business meaning. In 4.2 tag 20 distinguishes transaction behavior. In 4.4 inspect 150 and 19 for trade corrections. Tag 76 is another legacy field replaced in modern profiles by party information. The dictionary’s type can change even if the numeric tag stays stable.

**Interview follow-up**  Why can a 4.4 counterparty reject a recognized field?

The field may be in the wrong message or group, unavailable for that order type or forbidden by the bilateral profile. Start with the reject reference and a certified example.

### Tags 8–19

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 8=FIX.4.4 | First field identifies the classic session version. FIXT.1.1 separates transport and application selection. | BeginString / STRING | BeginString / STRING | BeginString / STRING |
| 9=112 | Second field. Count actual octets after its delimiter up to and including the delimiter before tag 10. | BodyLength / INT | BodyLength / LENGTH | BodyLength / LENGTH |
| 10=007 | Final field. Sum preceding octets modulo 256 and render as three decimal digits. Recompute for the actual frame. | CheckSum / STRING | CheckSum / STRING | CheckSum / STRING |
| 11=C1 | Client order identifier. Use a new request identity for an amendment and preserve its previous link. | ClOrdID / STRING | ClOrdID / STRING | ClOrdID / STRING |
| 14=400 | Effective cumulative execution quantity across the agreed chain. Corrections may reduce it. | CumQty / QTY | CumQty / QTY | CumQty / QTY |
| 15=USD | Currency of price under the instrument convention. Distinguish it from settlement currency. | Currency / CURRENCY | Currency / CURRENCY | Currency / CURRENCY |
| 16=0 | Last requested sequence, inclusive. Zero requests through the end in the illustrated modern convention. | EndSeqNo / INT | EndSeqNo / SEQNUM | EndSeqNo / SEQNUM |
| 17=E1 | Execution-report identity. Establish uniqueness scope and distinguish non-trade reports. | ExecID / STRING | ExecID / STRING | ExecID / STRING |
| 18=6 | Execution instructions. Here participate without initiating in FIX 4.4. Check venue restrictions and combinations. | ExecInst / MULTIPLEVALUESTRING | ExecInst / MULTIPLEVALUESTRING | ExecInst / MULTIPLECHARVALUE |
| 19=E1 | References an earlier execution for correction or cancellation. Resolve in the correct issuer scope. | ExecRefID / STRING | ExecRefID / STRING | ExecRefID / STRING |

### Tags 20–38

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 20=0 | Legacy 4.2 transaction kind. 0 new, 1 cancel, 2 correct, 3 status. Retired from the 4.4 dictionary. Use the agreed ExecType mapping. | ExecTransType / CHAR | — | — |
| 21=1 | Automated private handling in the example. Requiredness differs between versions and profiles. | HandlInst / CHAR | HandlInst / CHAR | HandlInst / CHAR |
| 22=4 | Identifies the namespace for tag 48. Code 4 denotes ISIN. The name changed after 4.2. | IDSource / STRING | SecurityIDSource / STRING | SecurityIDSource / STRING |
| 31=24.95 | Price of this fill. Apply quotation units before computing gross. | LastPx / PRICE | LastPx / PRICE | LastPx / PRICE |
| 32=400 | Incremental traded size. The legacy name LastShares is inappropriate as a universal unit. | LastShares / QTY | LastQty / QTY | LastQty / QTY |
| 34=402 | Directional session sequence. Replayed messages may retain their original sequence. | MsgSeqNum / INT | MsgSeqNum / SEQNUM | MsgSeqNum / SEQNUM |
| 35=8 | Message type immediately follows BodyLength. D is new order, 8 execution report, A logon. | MsgType / STRING | MsgType / STRING | MsgType / STRING |
| 36=410 | Next sequence expected after a valid reset or gap fill. Skips only through 409. | NewSeqNo / INT | NewSeqNo / SEQNUM | NewSeqNo / SEQNUM |
| 37=B90 | Broker or sell-side order reference. Retain it alongside the client chain. | OrderID / STRING | OrderID / STRING | OrderID / STRING |
| 38=1000 | Order size in instrument units. In a conventional replacement this is the revised total. | OrderQty / QTY | OrderQty / QTY | OrderQty / QTY |

### Tags 39–52

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 39=1 | Current order state. 0 new, 1 partial, 2 filled, 4 canceled and 8 rejected are common. | OrdStatus / CHAR | OrdStatus / CHAR | OrdStatus / CHAR |
| 40=2 | Order type. 1 market, 2 limit, 3 stop, 4 stop-limit. Validate related price fields. | OrdType / CHAR | OrdType / CHAR | OrdType / CHAR |
| 41=C1 | Prior client ID referenced by a cancel or replacement. Resolve the accepted version. | OrigClOrdID / STRING | OrigClOrdID / STRING | OrigClOrdID / STRING |
| 43=Y | Potential transport duplicate. Validate replay context before applying the business event. | PossDupFlag / BOOLEAN | PossDupFlag / BOOLEAN | PossDupFlag / BOOLEAN |
| 44=25 | Limit or stated price where applicable. A bond quotation may be per 100 face. | Price / PRICE | Price / PRICE | Price / PRICE |
| 45=78 | Offending message sequence for a reject. Match to the opposite direction’s journal. | RefSeqNum / INT | RefSeqNum / SEQNUM | RefSeqNum / SEQNUM |
| 48=US0000000001 | Illustrative security ID. Interpret using its source and effective mapping. Example is fictional. | SecurityID / STRING | SecurityID / STRING | SecurityID / STRING |
| 49=FUND | Sender firm on this session. Check orientation before changing configuration. | SenderCompID / STRING | SenderCompID / STRING | SenderCompID / STRING |
| 50=DESK7 | Sender subdivision. Do not treat it as separate transport sequence space. | SenderSubID / STRING | SenderSubID / STRING | SenderSubID / STRING |
| 52=20260615-14:30:00.014 | UTC wire sending time. Resends ordinarily carry a fresh sending time. | SendingTime / UTCTIMESTAMP | SendingTime / UTCTIMESTAMP | SendingTime / UTCTIMESTAMP |

### Tags 54–75

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 54=1 | Order side. 1 buy, 2 sell, 5 sell short where supported. Confirm marking requirements. | Side / CHAR | Side / CHAR | Side / CHAR |
| 55=ALD | Symbol in the agreed market namespace. It may be insufficient to identify a listing. | Symbol / STRING | Symbol / STRING | Symbol / STRING |
| 56=BRKR | Intended session recipient. Typically the peer’s configured sender identity. | TargetCompID / STRING | TargetCompID / STRING | TargetCompID / STRING |
| 57=EXEC | Target desk or sub-identity. Interpret by the agreed routing map. | TargetSubID / STRING | TargetSubID / STRING | TargetSubID / STRING |
| 58=Held | Human-readable detail. Use structured reasons for automation and sanitize sensitive text. | Text / STRING | Text / STRING | Text / STRING |
| 59=3 | Time in force. 0 day, 1 GTC, 3 IOC, 4 FOK and 6 GTD. Confirm phase eligibility. | TimeInForce / CHAR | TimeInForce / CHAR | TimeInForce / CHAR |
| 60=20260615-14:30:00.000 | Business event time. May precede transmission by a queueing delay. | TransactTime / UTCTIMESTAMP | TransactTime / UTCTIMESTAMP | TransactTime / UTCTIMESTAMP |
| 63=0 | Settlement type. Regular in this example. A regular cycle depends on product, market and date. | SettlmntTyp / CHAR | SettlType / CHAR | SettlType / STRING |
| 64=20260616 | Explicit settlement date in local market date form. Check consistency with settlement type. | FutSettDate / LOCALMKTDATE | SettlDate / LOCALMKTDATE | SettlDate / LOCALMKTDATE |
| 75=20260615 | Trading business date. A session crossing UTC midnight need not switch trade date there. | TradeDate / LOCALMKTDATE | TradeDate / LOCALMKTDATE | TradeDate / LOCALMKTDATE |

### Tags 76–102

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 76=BRKR | Legacy executing broker identifier. Retired in later dictionaries. Map through the agreed executing party role. | ExecBroker / STRING | — | — |
| 90=12 | Number of octets in SecureData. Historical in-message facilities are distinct from transport TLS. | SecureDataLen / LENGTH | SecureDataLen / LENGTH | SecureDataLen / LENGTH |
| 91=[binary] | Secure payload consumed by length where supported. Placeholder is illustrative only. | SecureData / DATA | SecureData / DATA | SecureData / DATA |
| 95=5 | Octet length immediately preceding raw data. Embedded SOH makes text splitting unsafe. | RawDataLength / LENGTH | RawDataLength / LENGTH | RawDataLength / LENGTH |
| 96=HELLO | Raw payload of five ASCII octets here. Redact authentication content. | RawData / DATA | RawData / DATA | RawData / DATA |
| 97=Y | Possible business resend under another sequence. Check business identity even without tag 43. | PossResend / BOOLEAN | PossResend / BOOLEAN | PossResend / BOOLEAN |
| 98=0 | No FIX-layer encryption in the example. A TLS transport may still be active. | EncryptMethod / INT | EncryptMethod / INT | EncryptMethod / INT |
| 99=24.50 | Stop trigger price. Distinguish it from the limit applied after election. | StopPx / PRICE | StopPx / PRICE | StopPx / PRICE |
| 100=XNAS | Execution destination instruction, subject to the counterparty route mapping. | ExDestination / EXCHANGE | ExDestination / EXCHANGE | ExDestination / EXCHANGE |
| 102=1 | Reason for a cancel or replace rejection. Code 1 denotes unknown order in 4.4. | CxlRejReason / INT | CxlRejReason / INT | CxlRejReason / INT |

### Tags 103–123

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 103=1 | Order rejection reason. Here unknown symbol. Same numeric value as tag 102 has another meaning. | OrdRejReason / INT | OrdRejReason / INT | OrdRejReason / INT |
| 108=30 | Heartbeat interval in seconds agreed on logon. Distinguish inactivity and response timeouts. | HeartBtInt / INT | HeartBtInt / INT | HeartBtInt / INT |
| 110=200 | Minimum quantity constraint. Confirm whether one counterorder or aggregated liquidity satisfies it. | MinQty / QTY | MinQty / QTY | MinQty / QTY |
| 111=100 | Maximum displayed quantity in a reserve-style instruction. Total risk can be larger. | MaxFloor / QTY | MaxFloor / QTY | MaxFloor / QTY |
| 112=T72 | Unique test identifier copied into the responding heartbeat. | TestReqID / STRING | TestReqID / STRING | TestReqID / STRING |
| 113=Y | Indicates whether to report a trade to the exchange in applicable flows. Does not prove delivery. | ReportToExch / BOOLEAN | ReportToExch / BOOLEAN | ReportToExch / BOOLEAN |
| 115=CLIENT | Originating firm represented by an intermediary. Entitle it explicitly. | OnBehalfOfCompID / STRING | OnBehalfOfCompID / STRING | OnBehalfOfCompID / STRING |
| 117=Q71 | Quote identifier linking a response or accepted quote to the supplier’s record. | QuoteID / STRING | QuoteID / STRING | QuoteID / STRING |
| 122=20260615-14:30:00.014 | Original UTC transmission time for a replay. Compare with the new tag 52. | OrigSendingTime / UTCTIMESTAMP | OrigSendingTime / UTCTIMESTAMP | OrigSendingTime / UTCTIMESTAMP |
| 123=Y | SequenceReset in gap-fill mode. N or absent has different reset semantics. | GapFillFlag / BOOLEAN | GapFillFlag / BOOLEAN | GapFillFlag / BOOLEAN |

### Tags 126–200

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 126=20260615-20:00:00 | UTC expiration instant, often conditional on GTD and the trading schedule. | ExpireTime / UTCTIMESTAMP | ExpireTime / UTCTIMESTAMP | ExpireTime / UTCTIMESTAMP |
| 128=ENDCLIENT | Ultimate recipient through an intermediary. Keep it distinct from the immediate TargetCompID. | DeliverToCompID / STRING | DeliverToCompID / STRING | DeliverToCompID / STRING |
| 141=Y | Requests the agreed logon sequence reset. Never infer that working orders are canceled. | ResetSeqNumFlag / BOOLEAN | ResetSeqNumFlag / BOOLEAN | ResetSeqNumFlag / BOOLEAN |
| 146=2 | Number of related instrument group entries. Each requires the group’s defined first field. | NoRelatedSym / INT | NoRelatedSym / NUMINGROUP | NoRelatedSym / NUMINGROUP |
| 150=F | Execution-report event. In 4.4 F trade, G correction and H trade cancel. 4.2 uses different trade semantics. | ExecType / CHAR | ExecType / CHAR | ExecType / CHAR |
| 151=600 | Quantity open under the reported state. Can be zero when canceled with unfilled quantity. | LeavesQty / QTY | LeavesQty / QTY | LeavesQty / QTY |
| 152=50000 | Cash-denominated order size. Check currency and the rule for conversion into units. | CashOrderQty / QTY | CashOrderQty / QTY | CashOrderQty / QTY |
| 167=CS | Security type, here common stock. Derivatives require additional identity fields. | SecurityType / STRING | SecurityType / STRING | SecurityType / STRING |
| 198=V18 | Secondary order ID, often a downstream reference. Verify which namespace owns it. | SecondaryOrderID / STRING | SecondaryOrderID / STRING | SecondaryOrderID / STRING |
| 200=202609 | Maturity month and year where supported. Some formats encode more detail. | MaturityMonthYear / MONTHYEAR | MaturityMonthYear / MONTHYEAR | MaturityMonthYear / MONTHYEAR |

### Tags 202–271

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 202=105 | Exercise price in agreed quotation units. Identify expiry and put or call separately. | StrikePrice / PRICE | StrikePrice / PRICE | StrikePrice / PRICE |
| 207=XNAS | Market identifying the instrument listing under the profile. Compare with routing destination. | SecurityExchange / EXCHANGE | SecurityExchange / EXCHANGE | SecurityExchange / EXCHANGE |
| 262=MD7 | Subscription identity for request, response correlation and disable instructions. | MDReqID / STRING | MDReqID / STRING | MDReqID / STRING |
| 263=1 | Subscription mode. 0 snapshot, 1 snapshot plus updates, 2 disable previous subscription. | SubscriptionRequestType / CHAR | SubscriptionRequestType / CHAR | SubscriptionRequestType / CHAR |
| 264=1 | Requested depth. 1 top level, 0 full book as supported. Check entitlement and service limits. | MarketDepth / INT | MarketDepth / INT | MarketDepth / INT |
| 267=2 | Count of requested market data entry types, for example bid and offer. | NoMDEntryTypes / INT | NoMDEntryTypes / NUMINGROUP | NoMDEntryTypes / NUMINGROUP |
| 268=3 | Count of market data entries delivered in this message. One entry may update an existing level. | NoMDEntries / INT | NoMDEntries / NUMINGROUP | NoMDEntries / NUMINGROUP |
| 269=0 | Data category. 0 bid, 1 offer, 2 trade. Use group context. | MDEntryType / CHAR | MDEntryType / CHAR | MDEntryType / CHAR |
| 270=24.95 | Entry price. Deletions may omit price and refer to an existing identifier. | MDEntryPx / PRICE | MDEntryPx / PRICE | MDEntryPx / PRICE |
| 271=400 | Size in the feed’s units. Follow the feed’s absolute versus delta convention. | MDEntrySize / QTY | MDEntrySize / QTY | MDEntrySize / QTY |

### Tags 279–442

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 279=1 | Incremental action. 0 new, 1 change, 2 delete. Resolve the correct reference first. | MDUpdateAction / CHAR | MDUpdateAction / CHAR | MDUpdateAction / CHAR |
| 336=REG | Trading session code. Confirm provider vocabulary and market segment. | TradingSessionID / STRING | TradingSessionID / STRING | TradingSessionID / STRING |
| 369=401 | Last inbound message processed by the reporting side. Observe lag separately from TCP receipt. | LastMsgSeqNumProcessed / INT | LastMsgSeqNumProcessed / SEQNUM | LastMsgSeqNumProcessed / SEQNUM |
| 371=44 | Offending tag referenced by a session reject, here Price. | RefTagID / INT | RefTagID / INT | RefTagID / INT |
| 372=D | Message type being rejected. Correlate with the original sequence. | RefMsgType / STRING | RefMsgType / STRING | RefMsgType / STRING |
| 373=1 | Session reject reason. Code 1 means required tag missing. | SessionRejectReason / INT | SessionRejectReason / INT | SessionRejectReason / INT |
| 378=0 | Restatement reason. Here a corporate action in the illustrated dictionary. | ExecRestatementReason / INT | ExecRestatementReason / INT | ExecRestatementReason / INT |
| 380=3 | Business-level reject reason. Code 3 indicates unsupported message type. | BusinessRejectReason / INT | BusinessRejectReason / INT | BusinessRejectReason / INT |
| 434=2 | A cancel reject responding to 2 replace, versus 1 cancel. Resolve the right pending request. | CxlRejResponseTo / CHAR | CxlRejResponseTo / CHAR | CxlRejResponseTo / CHAR |
| 442=3 | Multi-leg reporting level. 1 single security, 2 individual leg, 3 multi-leg security. | MultiLegReportingType / CHAR | MultiLegReportingType / CHAR | MultiLegReportingType / CHAR |

### Tags 447–789

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 447=D | Source of party ID, here proprietary. Use together with party role and ID. | — | PartyIDSource / CHAR | PartyIDSource / CHAR |
| 448=FUND7 | Identifier for one participant inside the Parties group. | — | PartyID / STRING | PartyID / STRING |
| 452=1 | Role of that participant. 1 executing firm in the illustrated profile. | — | PartyRole / INT | PartyRole / INT |
| 453=2 | Number of Parties entries. Count full entries rather than individual fields. | — | NoPartyIDs / NUMINGROUP | NoPartyIDs / NUMINGROUP |
| 526=ALT7 | Additional client order reference. Preserve primary request identity. | — | SecondaryClOrdID / STRING | SecondaryClOrdID / STRING |
| 528=A | Order capacity, here agency. P denotes principal where permitted. | — | OrderCapacity / CHAR | OrderCapacity / CHAR |
| 553=[redacted] | Logon user identifier where required. Treat identity logs as restricted. | — | Username / STRING | Username / STRING |
| 554=[redacted] | Logon password field where supported. Use protected configuration and redact logs. | — | Password / STRING | Password / STRING |
| 581=1 | Account classification, here customer in the 4.4 dictionary. Account identity is separate. | — | AccountType / INT | AccountType / INT |
| 789=401 | Next inbound sequence expected at logon for supported synchronization procedures. | — | NextExpectedMsgSeqNum / SEQNUM | NextExpectedMsgSeqNum / SEQNUM |

### Tags 1128–1137

| Tag and example | Application and interpretation | FIX 4.2 | FIX 4.4 | FIXT / 5.0 SP2 |
|---|---|---|---|---|
| 1128=9 | Application version for this message under FIXT. Code 9 identifies FIX 5.0 SP2. | — | — | ApplVerID / STRING |
| 1137=6 | Logon default application version under FIXT. Code 6 identifies FIX 4.4. | — | — | DefaultApplVerID / STRING |

### Quick revision

Trace each field by version, message and group. Preserve original and normalized forms for investigation.

### Solved practice

**A 4.2 report has 20=2 and a prior 19 reference. A 4.4 consumer expects a correction. Which information must survive?**

Hint — Translate event semantics and reference before assigning current status.

**Solution**  Map to the 4.4 trade correction event 150=G, preserve the referenced execution, new execution identity, corrected economics and current order state. Verify quantity and status independently. Reusing 20 alone fails a strict 4.4 schema.

### Further reading

- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)
- [QuickFIX / Release-specific data dictionaries](https://github.com/quickfix/quickfix/tree/master/spec)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)

---

<a id="ch-05-05"></a>

## 05.05  FIX Session Messages

Session messages share the same directional counter space as business traffic. Excluding them from a log can manufacture apparent sequence gaps.

### What does each connection-control message prove?

**Syllabus**  Logon                  35=A · Logout                 35=5 · Heartbeat              35=0 · Test Request           35=1

Logon A establishes identity and session parameters after transport establishment. Logout 5 requests or responds to orderly termination and can carry a reason. Heartbeat 0 supplies idle traffic. Test Request 1 asks for a particular heartbeat echoing TestReqID 112. A random heartbeat can prove activity while failing to answer a specific probe.

**Read a minimal administrative conversation**  In the agreed session, Logon A establishes parameters. A Test Request 1 carrying TestReqID T7 asks for a Heartbeat 0 echoing T7. An unrelated periodic heartbeat shows some traffic but cannot complete that probe. A Resend Request 2 addresses a missing sequence range. A Logout 5 signals session closure and does not automatically cancel live orders.

**Interview follow-up**  Does a clean logout close outstanding orders?

Only a separately agreed business policy can determine that. Obtain order and trade evidence, especially on reconnect.

### What is the difference between a Resend Request, Reject and Sequence Reset?

**Syllabus**  Resend Request         35=2 · Reject                 35=3 · Sequence Reset         35=4

Resend Request 2 asks for a range using 7 and 16. Session Reject 3 identifies a protocol problem using references such as 45, 371, 372 and reason 373 where applicable. Sequence Reset 4 advances the expected sequence according to its mode. A gap fill uses 123=Y and 36 for the next expected value. A reset-mode sequence change is exceptional and requires controlled agreement.

**Interview follow-up**  Why does a resend request consume a number in the other direction?

It is itself a new outbound session message. Its header sequence and requested inbound range refer to independent streams.

### Quick revision

Memorize each message by the state change or evidence it produces, including its direction.

### Solved practice

**Inbound 55 is Logon, 56 a Test Request, 57 an execution. Outbound next is 91. How do you respond to 56?**

Hint — Reuse the test ID, not its sequence.

**Solution**  Send 35=0 at outbound 34=91 with the same 112. After valid processing through inbound 57 expect 58 inbound and 92 outbound.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)

---

<a id="ch-05-06"></a>

## 05.06  Session Establishment

Troubleshoot logon as a chain of dependencies. A connected port is only the first boundary.

### What should happen before declaring a session active?

**Syllabus**  TCP connection establishment · FIX logon negotiation · Sender and target validation · Authentication · Heartbeat interval

The initiator establishes TCP, completes TLS validation when configured and sends Logon. The acceptor validates BeginString, CompID orientation and authorized credentials, schedule, HeartBtInt and sequence state before establishing the session under the agreed procedure. A successful response may still be followed by recovery. Mask credentials and sensitive raw data in logs.

**Readiness**  TCP connected → TLS peer verified → Logon exchange → Sequence recovery → Application enabled

**Compare the two directional counters**  If A next sends 51 and B expects 48, B is missing 48 through 50. A may simultaneously expect 200 from B with no reverse-side gap. Exchange both sets of counters and session epochs. Preserve stores before negotiating recovery. Setting both directions to whichever number is larger could erase an unreceived execution.

**Interview follow-up**  What if sender and target match the configuration on both machines?

Verify that each local Sender equals the other side’s Target. Copying the same orientation to both hosts breaks identity.

### What state should survive a connection change?

**Syllabus**  Session start and end · Trading schedules · Sequence synchronization · Session persistence

Session start and end define the sequence epoch. Trading windows can be narrower. Persist next inbound and outbound values and replayable messages across an intraday restart. Confirm reset schedules, business date, time zone and holidays. Treat a reconnect during the same epoch as continuity unless a coordinated procedure says otherwise.

**Interview follow-up**  Can a connected session be outside its trading window?

Yes. Reports, reference data and reconciliation may continue when new orders are prohibited.

### How would you isolate a rejected logon?

**Syllabus**  Logon rejection scenarios · Connection and session state differences

Correlate connection and TLS logs, actual outbound Logon with secrets removed, peer response or close, IDs, clock drift, version, expected counters and a competing active connection. A TLS alert occurs before FIX validation. A Logout reason can identify a session mismatch. Do not assume every silent close is an authentication failure.

**Interview follow-up**  Why avoid rapid repeated retries?

They can increase contention or trigger lockout without changing the cause. Use bounded backoff and coordinate with the peer.

### Quick revision

Distinguish connected, authenticated, synchronized and permitted to trade.

### Solved practice

**At 08:59 TCP and TLS succeed. No outbound A is recorded until 09:00. Which evidence comes first?**

Hint — Locate the last successful local step.

**Solution**  Inspect the initiator schedule, local zone, logon callback and credential availability. The peer cannot reject a FIX message the local engine never attempted.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)

---

<a id="ch-05-07"></a>

## 05.07  Sequence Numbers

Keep two counters per session epoch. The peer’s last sent number and your last successfully processed number can legitimately differ.

### How do you reconstruct the counters from a log?

**Syllabus**  Incoming sequence number · Outgoing sequence number · Independent sequence streams · Expected sequence number

For normal new traffic, advance next outbound for each sent message and next expected inbound after ordered processing. If last accepted inbound was 83 and last assigned outbound 607, next values are 84 and 608. An inbound heartbeat 84 advances only inbound. An outbound order 608 advances only outbound. Compare peer records within the same session identity and epoch.

**Interview follow-up**  Is a sequence number a business identifier?

No. A replay can reuse it, a reset can restart it and a separate session has its own counter. Economic identity comes from application keys.

### What changes when the next report is above or below expectation?

**Syllabus**  Sequence number too high · Sequence number too low · Gap detection

Expecting 84 and seeing 87 suggests missing 84–86. Initiate the agreed gap procedure and hold ordinary later effects pending continuity. A number below expected without valid duplicate handling generally causes a session error and termination under classic rules, subject to special message cases. A legitimate lower replay with PossDupFlag must be checked for prior processing.

**Interview follow-up**  Could a log filter explain a gap?

Yes. A business-only extract hides administrative messages. Compare the engine journal before diagnosing packet loss.

### Which counters do you use after a restart?

**Syllabus**  Persistent sequence storage · Sequence reset policies · Intraday reconnect · Start-of-day behavior · End-of-day behavior

Load persisted state from the correct store and compare with the peer’s expected receive and send positions. Distinguish a new TCP connection from the agreed daily or weekly session reset. At end of day retain stores through recovery obligations and reconcile live multi-day orders. At start of day confirm the agreed epoch, schedules and carry-forward behavior before release.

**Interview follow-up**  Why can a restored database snapshot be dangerous?

The peer may have processed newer traffic than the snapshot. Sending from the rolled-back high-water mark can reuse IDs or sequence numbers. Reconcile both streams first.

### Quick revision

Match direction, identity and epoch before comparing counters. A gap in processing demands a recovery plan.

### Solved practice

**Last inbound 300, outbound 801. First inbound after reconnect is an ordinary 304. What is missing and what number is available to request it, assuming no intervening outbound logon is counted?**

Hint — The request uses the local outbound stream.

**Solution**  Missing 301–303. If 801 truly is the latest assigned outbound, request with 34=802, 7=301 and 16=303. Include any actual Logon in the counter first.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)

---

<a id="ch-05-08"></a>

## 05.08  Resend and Recovery

A gap fill says which sequence to expect next. It gives no assurance that a skipped economic event has been recovered.

### How do you recover a mixed gap?

**Syllabus**  BeginSeqNo · EndSeqNo · Resend Request · Gap Fill · Sequence Reset · NewSeqNo · GapFillFlag

Suppose the receiver expects 101 and sees 105. It sends 35=2 with BeginSeqNo 7=101 and EndSeqNo 16=104. An open-ended request can use 16=0 under the modern convention. Suppose 101 was Heartbeat, 102 a trade, 103–104 administrative. The sender can gap-fill the nonreplayed ranges and replay the trade. Process queued 105 only when continuity permits.

~~~text
35=4|34=101|123=Y|36=102|
35=8|34=102|43=Y|17=E82|150=F|32=200|
35=4|34=103|123=Y|36=105|
~~~

The examples omit standard fields. In gap-fill mode MsgSeqNum identifies the start skipped and NewSeqNo is the next expected value. Exceptional reset mode changes sequence expectations under separate rules. A reset must never move the expected value backward.

**Interview follow-up**  What happens if NewSeqNo is 104 in the final row?

It skips only 103. Sequence 104 is still unresolved, so applying 105 would leave a gap.

### How do PossDupFlag and PossResend differ?

**Syllabus**  PossDupFlag · PossResend · OrigSendingTime · Administrative messages during replay · Application message replay · Duplicate prevention

Replay normally keeps original sequence, sets 43=Y, updates SendingTime and supplies OrigSendingTime 122 as required. Recompute frame length and checksum. PossResend 97 signals that an application message may duplicate one sent under another sequence. An engine may recognize a repeated transport message while a separate drop copy still reaches the business processor.

Administrative traffic is ordinarily gap-filled rather than executed again. Application replay follows the profile, message class and age policy. If stale new orders are deliberately skipped, establish business disposition independently. Insert execution identity and its effect atomically to protect against a crash after commit.

**Interview follow-up**  Can you discard every message marked 43=Y?

No. It may be the receiver’s first copy. Check whether that event was applied. A genuine trade correction is a different event even when it references the same trade.

### How do you manage overlaps or missing history?

**Syllabus**  Overlapping resend requests · Missing persisted messages · Session recovery after crash · Safe recovery procedures · Risks of incorrect sequence resets

Track unresolved intervals and a monotone contiguous watermark. A second request for 103–107 can overlap earlier recovery. Validate duplicate gap fills and ignore already covered portions under the protocol. Never decrement the watermark. If the sender lacks a needed application record, preserve both journals, restrict new exposure, identify affected IDs and obtain independent order, trade and cash evidence.

A coordinated sequence repair needs explicit authority, matching peer expectations and a recorded recovery point. Restarting with an empty store can create apparent transport health while losing fills or duplicating orders.

**Interview follow-up**  How do you close the incident?

Confirm ordinary ordered traffic, no unresolved economic gaps, reconciled open orders and positions, and a durable checkpoint. Test recovery from that checkpoint in isolation.

### Quick revision

Use replay for continuity and independent evidence for business completeness. A flag cannot decide economic uniqueness.

### Solved practice

**Expect 50, receive 54. A gap fill starts at 50 with 36=52, followed by trade 52 and a duplicate 52. Which number is next?**

Hint — Advance only for a new contiguous effect.

**Solution**  Gap fill covers 50–51. Apply 52 once and expect 53. Hold 54 until 53 is accounted for. An overlapping replay cannot advance the counter twice.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)

---

<a id="ch-05-09"></a>

## 05.09  Heartbeat and Connectivity Monitoring

The desk reports silence. Determine whether the connection, the FIX engine, order processing or only the market has stopped.

### When do you send a heartbeat or probe?

**Syllabus**  HeartBtInt · Idle connections · Test Request · TestReqID · Heartbeat response

HeartBtInt 108 sets the negotiated interval in seconds. Outbound application traffic generally satisfies the send activity requirement. After inbound silence beyond the expected interval and agreed tolerance, issue Test Request 1 with a unique 112. A matching Heartbeat 0 echoes that value. Apply the configured response timeout before disconnecting. Do not infer one universal timer multiplier.

**Measure silence correctly**  With a negotiated 30-second heartbeat, distinguish time since any outbound traffic from time since inbound traffic. A busy sender may have no idle heartbeat obligation while receiving nothing. Use the negotiated tolerance and engine timers for a probe and disconnect. Capture last valid inbound time, outstanding test ID and actual event-loop delay.

**Interview follow-up**  Why might no regular heartbeats appear for an hour?

A busy connection already exchanges messages more frequently than the idle threshold. Monitor last activity by direction, not merely heartbeat count.

### How do you identify a half-open connection or application stall?

**Syllabus**  Timeout behavior · Network delays · Half-open connections · TCP keepalive versus FIX heartbeat · Application stalls · Disconnect detection

A failed path can leave a socket apparently established until traffic or a timeout reveals the fault. TCP keepalive checks transport under OS settings. FIX probes require the session process to respond. A separate heartbeat thread can still respond while a blocked application callback queues hundreds of fills. Measure last byte, decoded message, probe result, oldest queued event and last committed business effect.

**Interview follow-up**  How do you distinguish network delay from a local pause?

Compare both ends’ send and receive logs using synchronized clocks, plus event-loop delay, CPU and pause data. A burst of messages processed together after a local pause can mimic network jitter.

### Quick revision

Monitor the transport, FIX exchange and application consumer independently. A heartbeat can be healthy while risk is stale.

### Solved practice

**Inbound traffic last seen at second 0. Policy probes after 35 seconds and waits 10 more. A heartbeat at 38 has a different test ID. What do you know?**

Hint — Separate presence of traffic from probe correlation.

**Solution**  Traffic has resumed, but the requested echo has not been demonstrated. Inspect the engine’s timer policy at second 45 and the peer’s receipt of the probe before classifying path failure.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)

---

<a id="ch-05-10"></a>

## 05.10  Order Messages

A cancel and a replacement are new requests against a working chain. A status inquiry asks for information and should never create trading interest.

### How do you follow one chain on the wire?

**Syllabus**  New Order Single                 35=D · Order Cancel Request             35=F · Order Cancel/Replace Request     35=G · Order Status Request             35=H · Execution Report                 35=8 · Order Cancel Reject              35=9

NewOrderSingle D carries new client ID, instrument, side, size, type, price if needed and duration. ExecutionReport 8 carries the result and later events. OrderCancelReplaceRequest G supplies a new ID, prior link and required retained terms. OrderCancelRequest F targets the remaining order through its current link. Status Request H asks about an existing order. Cancel Reject 9 can decline F or G.

~~~text
35=D|11=A|55=ALD|54=1|38=1000|40=2|44=25|
35=G|11=B|41=A|38=800|40=2|44=24.98|
35=8|11=B|41=A|37=R7|150=5|39=1|14=200|151=600|
35=F|11=C|41=B|37=R7|
~~~

These are business fragments. Preserve accepted working terms until a replacement succeeds. Confirm how the profile treats omitted attributes.

**Trace three identifiers**  A new instruction carries ClOrdID C1. A change requests C2 referencing C1. If C2 is rejected and C1 remains accepted, the next request generally refers to C1 under the agreed chaining convention. Preserve C2 as a failed request. Sending its ID as if accepted can trigger an unknown-order rejection.

**Interview follow-up**  Why can a 35=9 leave the order filled?

The amendment can arrive after the final trade. Check 39, 434 and 102 and reconcile executions instead of reverting to a guessed state.

### Which messages operate on sets of orders?

**Syllabus**  Order Mass Cancel Request        35=q · Order Mass Cancel Report         35=r · Mass status requests · New Order List · Multi-leg orders · Version and counterparty support

In a supporting 4.4 profile, q requests mass cancellation and r reports the request result. Confirm scope, affected count and individual order outcomes. AF requests mass status. NewOrderList E conveys a list with constituent orders. NewOrderMultileg AB carries linked legs and ratios. A list of independent orders does not imply atomic multi-leg execution. Agree whether execution reports arrive at strategy level, leg level or both.

**Interview follow-up**  Is a positive mass-cancel report enough to release all risk?

Reconcile every expected working order, exclusions, in-flight trades and remote confirmation. Orders on another session or segment can be outside scope.

### Quick revision

Identify the request, its target, response message and scope. A successful request-level response may require further per-order evidence.

### Solved practice

**B replaces A but is rejected. C requests cancellation using 41=B. Why might C fail?**

Hint — Find the last accepted version.

**Solution**  If A remains the accepted order, B identifies a rejected request. Confirm broker state, then follow the profile for an authorized cancel using the current link. Do not assume B’s price ever took effect.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)

---

<a id="ch-05-11"></a>

## 05.11  Execution Reports

Read the report twice. First ask what event occurred, then ask where the order stands after that event.

### Which fields establish event, state and identity?

**Syllabus**  ExecType · OrdStatus · ExecID · OrderID · ClOrdID · OrigClOrdID

ExecType 150 identifies the report’s purpose. OrdStatus 39 reports current state under precedence rules. ExecID 17 identifies the report or execution in the agreed scope. OrderID 37 is the broker’s chain reference. ClOrdID 11 and OrigClOrdID 41 connect the customer’s requests. An acknowledgement with an ExecID is still not necessarily a trade.

**Interview follow-up**  Can a trade arrive with Pending Cancel status?

Yes. In a supporting workflow the event reports a fill while the higher precedence state indicates a cancellation still pending. Apply the fill without declaring the cancellation complete.

### How do you reconcile two partial fills and their totals?

**Syllabus**  LastQty · LastPx · CumQty · LeavesQty · AvgPx · Execution transaction behavior · Partial fills · Full fills

In a 4.4-style chain, 150=F denotes a trade. LastQty 32 × LastPx 31 describes its gross. CumQty 14 sums effective units. LeavesQty 151 describes remaining working size. AvgPx 6 is the weighted average in the agreed pricing basis. On a 1,000 order, 400 at $24.95 then 600 at $25 yield 39=1 then 39=2. Cumulative 400 then 1,000, leaves 600 then zero and final average $24.98.

**Check a trade during pending cancellation**  For a 100-share order with 30 already filled, a new trade of 10 can raise CumQty to 40 while the order status still reflects a pending cancel. The event tells you to book 10. The pending state tells you that the cancel decision is outstanding. After cancellation of the remaining 60, expect zero working leaves. Pending-status precedence is why a single status column cannot replace event history.

**Interview follow-up**  What if the second report is a status response showing CumQty 1,000?

Reconcile the missing 600 through effective trade records. Booking the cumulative snapshot as another fill may overstate the position by 1,000.

### How do restatements, corrections and trade cancels differ?

**Syllabus**  Pending states · Restatements · Trade corrections · Trade cancellations · Order status precedence · Version-specific execution behavior

A restatement such as 150=D can describe changed order terms or day handling. Inspect 378 and current quantities. For a 4.4 trade correction 150=G use ExecRefID 19 to supersede the referenced economics. For 150=H reverse the referenced trade. Each needs its own event identity. A trade canceled after order completion may require a separate decision on open status.

Legacy 4.2 separates ExecTransType 20 from ExecType, including distinct partial and fill codes. Pending, suspended and terminal statuses have specified precedence in state matrices. Do not order states by the numeric value of tag 39.

**Interview follow-up**  How do you handle a correction to a correction?

Follow the counterparty reference chain to the effective version. Replace only that contribution, preserve predecessors and check late duplicates. Escalate an ambiguous reference.

### Quick revision

Treat event purpose, current state and effective economics as separate dimensions.

### Solved practice

**The 600 fill is corrected to 500 at $24.90. What is the corrected average?**

Hint — Remove the original 600 completely.

**Solution**  400 × 24.95 + 500 × 24.90 = $22,430. Divide by 900 to get $24.922222. Check whether the broker reopened any remaining quantity before displaying leaves.

**A buy of 50 at 8 and 50 at 9 is corrected to 40 at 9 for the second fill. Find the corrected totals.**

Hint — Replace the referenced effect rather than adding a third fill.

**Solution**  Cash is 400 + 360 = 760 for 90 units. Average is 8.444444… The remaining working quantity requires the authoritative order status. A correction alone does not prove that ten units reopened.

### Five-stage interview · A trade correction after completion

Try each question aloud before checking the reasoning. Related practice is in Project 06.

#### 1. A FIX 4.4 execution report says 150=F and 39=2. What does each field contribute?

ExecType F describes a trade event. OrdStatus 2 says the order is filled at that point. A status snapshot reporting Filled is not itself another trade. Confirm the negotiated application dictionary and identify the order chain before updating books.

#### 2. Two fills are 40 at 25 and 60 at 25.10. What should reconcile?

CumQty is 100. The two considerations are 1,000 and 1,506, giving AvgPx 25.06. For this fully executed 100-share order LeavesQty is zero. LastQty and LastPx describe the latest trade and cannot replace the aggregate.

#### 3. An agreed trade-correct message replaces the second price with 25.05. How is it posted?

Resolve the original execution through ExecRefID, retain both event IDs, reverse 1,506 and apply 1,503. Quantity stays 100. Corrected average is 25.03 and a buyer owes 3 less. Check whether fees or allocations must also be recalculated.

#### 4. What if the correction arrives before its referenced trade?

Persist it as unresolved and request missing execution history. Never add the corrected quantity as a fresh purchase. On recovery, apply the chain once in dependency order and check current status, position, consideration and the downstream correction acknowledgment.

#### 5. Would session numbers alone prevent a double booking?

A replay or drop copy can arrive on another stream. Use session sequence for transport continuity and an agreed economic identity for cross-stream reconciliation. Preserve source-specific IDs and an explicit crosswalk when the two services assign different execution references.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [QuickFIX / Release-specific data dictionaries](https://github.com/quickfix/quickfix/tree/master/spec)

---

<a id="ch-05-12"></a>

## 05.12  FIX Rejections

“The broker rejected it” is an incomplete diagnosis. Identify which request failed and what economic state can still exist.

### How do you classify the four rejection paths?

**Syllabus**  Session-level Reject · Business Message Reject · Order rejection · Cancel rejection

A session Reject 35=3 identifies a session or structural problem with an otherwise rejectable frame. BusinessMessageReject 35=j can indicate a recognized application problem without a more specific response, subject to profile. A new order rejected in 35=8 typically carries 150=8 and 39=8. Cancel Reject 35=9 responds to F or G. The original tradeable quantity can survive an unsuccessful amendment.

**Route a rejection to its owner**  A session Reject may reference the offending sequence, tag and message type. An order rejection conveyed in an execution report determines the order outcome. A cancel rejection describes a failed request on an existing order. Use the business reference and resulting working state to decide whether exposure remains before asking anyone to resubmit.

**Interview follow-up**  Why can a malformed frame produce no reject?

A bad boundary or checksum may prevent safe parsing. Behavior can include discard or disconnect. Check the receiving engine’s wire diagnostics before concluding the broker never received bytes.

### How do you use reject references?

**Syllabus**  Missing mandatory tags · Incorrect tag values · Invalid message types · Incorrect repeating groups

Locate 45 RefSeqNum in the sender’s journal for the same epoch. Compare 372 RefMsgType, 371 RefTagID, 373 reason and sanitized Text. A missing mandatory field differs from a present but invalid enumeration. Unknown message syntax differs from an understood but unsupported workflow. For groups compare declared entries, required first field, order and nested counts against the selected dictionary.

**Interview follow-up**  What if a limit price is missing?

A dictionary or business validator can handle conditional requirements differently. Use the response actually received and the certified rule. Never invent a price to pass validation.

### How do you distinguish setup from business failure?

**Syllabus**  Invalid sequence numbers · Incorrect CompIDs · Invalid timestamps · Unsupported instruments · Business validation failures

Low unexpected sequence, reversed CompIDs or an out-of-tolerance timestamp can trigger session handling. Resolve identity and clock state before changing counters. Unsupported instruments, disabled accounts and credit failures belong to business eligibility. Confirm whether the original order reached any downstream route before a corrected resubmission.

**Interview follow-up**  How do you explain an isolated symbol rejection?

Compare the precise security ID, source, venue, entitlement, trading status and effective mapping against a known eligible control using the same account.

### Quick revision

Identify the rejecting layer, referenced request and surviving exposure. Preserve a redacted original and its response.

### Solved practice

**Receive 35=9, 434=2, 102=1. What do you report?**

Hint — Look up both codes independently.

**Solution**  A replacement request was rejected as unknown order in this profile. Investigate prior accepted ID, order scope and broker state. The message alone does not cancel the earlier order.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)

---

<a id="ch-05-13"></a>

## 05.13  Market Data Messages

A market data channel delivers a changing state. The current book can be wrong even when every displayed price looks plausible.

### What do V, W, X and Y do?

**Syllabus**  Market Data Request              35=V · Market Data Snapshot             35=W · Market Data Incremental Refresh  35=X · Market Data Request Reject       35=Y

MarketDataRequest V identifies a subscription, instrument set, depth, requested entry types and mode. W supplies a full snapshot for its specified scope. X carries incremental additions, updates and deletions. Y rejects a request. Investigate the request ID and reason before looping retries. A streaming request needs an agreed initial-state and recovery protocol.

**Updates need a baseline**  Assume an agreed incremental market data stream uses entry IDs. A Change for entry K cannot be priced by guessing which row K meant. Check the subscription ID, instrument and baseline snapshot. Stop publishing the affected book, reload the mapped entries and overlap queued changes at the agreed boundary. Transport continuity alone cannot reconstruct an unknown entry.

**Interview follow-up**  How do you stop a stream?

Use the agreed disable-previous-subscription semantics, typically 263=2 with the prior request reference. Reconcile outstanding subscriptions after reconnect.

### How do you rebuild a level without losing updates?

**Syllabus**  Subscription management · Snapshot and incremental updates · Repeating groups · Book reconstruction · Recovery after missing updates

A request can carry 267=2 for two requested types, 269=0 bid and 269=1 offer, with 146 identifying the instrument group count. A response uses 268 to count delivered entries. Interpret 279 as new, change or delete in incremental groups. Resolve entry identity or position using the provider’s rules. A changed size may replace the old value entirely.

Build a shadow snapshot at an agreed watermark, retain newer increments and apply only a contiguous suffix. Mark the book invalid on a gap. Session 34 can include administrative messages and may differ from a product sequence. Never equate the two without the feed contract.

**Interview follow-up**  Can an incremental delete omit its price?

Some profiles identify the old entry by ID. If the reference is missing, investigate loss or resynchronize instead of deleting a guessed level.

### Quick revision

Identify subscription, book scope, update action and recovery watermark before applying any change.

### Solved practice

**Snapshot at 90 has bid B1 size 500. Receive absolute change 91 to 350 and delete 93. Should the displayed bid be empty?**

Hint — Sequence 92 is unknown.

**Solution**  State through 91 is 350. Mark the current view invalid and recover 92 before applying 93, or install a covering snapshot. Missing 92 may have changed other levels.

### Further reading

- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)
- [FIX / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)

---

<a id="ch-05-14"></a>

## 05.14  Other Application Messages

Institutional FIX flows extend from requesting a quote to confirming settlement details. Message type codes are case sensitive.

### How does a quote become executable interest?

**Syllabus**  Quote Request · Quote · Quote Cancel · Quote Response

A QuoteRequest R describes an instrument, size and potentially settlement or side. Quote S supplies a QuoteID, price, size and validity as negotiated. QuoteCancel Z withdraws applicable quotes. QuoteResponse AJ supports response workflows such as hit, lift or counter in supported profiles. A quoted price may be indicative or expired. Establish acceptance or execution from the agreed response chain.

**Interview follow-up**  Why preserve the original quote snapshot?

A later quote under the same instrument can have different size, validity, price or seller. Disputes depend on the executable terms at response time.

### Which messages can explain a symbol being unavailable?

**Syllabus**  Security Definition · Security List · Trading Session Status

SecurityDefinitionRequest c and SecurityDefinition d retrieve contract detail. SecurityListRequest x and SecurityList y describe sets of instruments, possibly fragmented. TradingSessionStatusRequest g and TradingSessionStatus h describe session phases. SecurityStatus f can provide instrument-specific state. A valid symbol can be halted in an open market.

**Interview follow-up**  What if only the first page of a list arrives?

Use response correlation, fragmentation indicators and expected counts. Do not delist missing instruments on an incomplete refresh.

### What should be reconciled after execution?

**Syllabus**  Allocation messages · Confirmation messages · Trade Capture Reports · Position reports · News and administrative business messages · Drop copy workflows

Under a 4.4 example, AllocationInstruction J and P acknowledgement assign trades. Confirmation AK and AU acknowledgement communicate account details. TradeCaptureReport AE and AR acknowledgement carry trade records. PositionReport AP communicates balances. News B and Email C convey information. Session-level admin handling remains separate. A drop-copy feed can use execution reports or other negotiated messages with its own session sequence.

**Allocation status versus payment**  An allocation instruction can split one 600-share execution into 350 and 250. A reject on the second account leaves a 250-share allocation exception even though the original trade remains 600. Correlate each instruction and its response, confirm the replacement version and monitor the later settlement obligation independently.

**Interview follow-up**  Should a drop copy create another trade?

Link to the primary economic ID or documented cross-reference. It can independently establish a missing trade under a controlled workflow, but a duplicate delivery must not post again.

### Quick revision

Follow the business reference across quotes, trades, allocations and balances. Keep separate session counters independent.

### Solved practice

**An order report and AE carry different message IDs and the same economics. How do you reconcile?**

Hint — Check whether either represents an allocation, correction or summary.

**Solution**  Use trade linkage, venue reference, account, price, quantity, time and reporting scope. Establish the intended granularity before applying or suppressing a record. Similar economics alone are insufficient.

### Further reading

- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)

---

<a id="ch-05-15"></a>

## 05.15  FIX Engine Architecture

QuickFIX and QuickFIX/J are implementations of FIX session handling. Engine callbacks are only one part of a reliable trading service.

### What does an engine own?

**Syllabus**  QuickFIX · QuickFIX/J overview · Session configuration · Message store · File store

QuickFIX has a C++ core and QuickFIX/J is a Java implementation. Configure role, identity, schedule, endpoint, versions, heartbeat and store per session. The engine handles framing, session state and delivery to application callbacks. A file store is simple for one protected process. A database store can aid shared recovery when carefully fenced, at the cost of database latency and failure dependencies.

**Choose a session store**  A local file store can make a single process easy to restart on its original persistent disk. Losing the disk or moving the session requires an explicit recovery path. A shared database simplifies access from a standby but can introduce lock contention and common-mode failure. Protect both recovery stores and diagnostic logs. Only one owner may advance a given session epoch.

**Interview follow-up**  Does a shared database give high availability automatically?

Two engines can still act as sender. Assign one fenced owner and verify store consistency and peer state before takeover.

### How is a received order routed inside the process?

**Syllabus**  Database store · Message logging · Data dictionary · Callbacks · Socket management

A socket reader assembles bytes into a frame. The engine checks protocol and dictionary rules, updates session state under its implementation contract and invokes administrative or application handlers. QuickFIX/J distinguishes fromAdmin, fromApp, toAdmin and toApp. Keep wire logs, message store and economic journal separate. A redacted log may be unsuitable for replay.

**Receive path**  Byte buffer → Frame → Session and dictionary → Application callback → Durable handler → Projection

**Interview follow-up**  What should stay out of logs?

Credentials, tokens, raw authentication data and unnecessary client information. Restrict and protect stores that must retain exact payloads.

### Why can a slow callback disconnect unrelated clients?

**Syllabus**  Message parsing · Validation · Threading · Session schedules · Reconnect behavior · Performance considerations

A shared event processor can block several sessions while one database call waits. Dedicated per-session workers isolate stalls at higher resource cost. Confirm the selected engine threading model. Bound queues and track oldest age, parse errors, persistence latency and dispatch lag. An asynchronous handoff needs a durable recovery point before the engine can advance beyond recoverable data.

Schedules determine connection windows. Reconnect with bounded backoff and restore the right store, then synchronize before enabling orders. Test whether an application crash immediately after callback return can lose a business effect.

**Avoid blocking the session thread**  If a callback takes 50 ms synchronously for each report, a serial path can process about 20 per second. A 100-per-second burst builds 80 per second of backlog. Decouple slow processing with a bounded, durable handoff. Test the crash between transport acceptance and handoff persistence. Async dispatch trades simpler ordering for a recovery and backpressure obligation.

**Interview follow-up**  Why avoid disabling persistence to reduce latency?

A faster median trades away replay capability. Measure durable alternatives and demonstrate an independent recovery source under the negotiated contract.

### Quick revision

Understand the callback, durable store and acknowledgment boundary for the exact engine configuration.

### Solved practice

**One processor handles 400 messages/s. Traffic rises to 650/s for 20 seconds, then returns to 300/s. Estimate backlog and drain time.**

Hint — Use excess over service capacity, then spare capacity.

**Solution**  5,000 accumulate. With 100/s spare it takes 50 seconds to drain, ignoring overhead. A 4,000-message queue saturates at 16 seconds and needs a tested overflow policy.

### Further reading

- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [QuickFIX/J / Architecture](https://quickfixj.org/docs/architecture/)
- [QuickFIX / Configuration](https://quickfixengine.org/c/documentation/getting-started/configuration.html)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-05-16"></a>

## 05.16  Advanced FIX Topics

Multi-session gateways share infrastructure and business identity. Session duplication and economic duplication need distinct controls.

### Which identifiers determine the session and ultimate destination?

**Syllabus**  Multiple sessions · Session qualifiers · Sub-identifiers · On-behalf-of routing · Deliver-to routing

The classic engine key commonly includes BeginString, SenderCompID and TargetCompID plus configured qualifiers or sub-identities. An engine-local qualifier may never appear on the wire. Tags 50 and 57 can identify desks. OnBehalfOfCompID 115 and DeliverToCompID 128 identify represented parties in intermediary routing. Authorize each combination and preserve the hop-specific IDs.

**Separate session and business routing**  A local session qualifier can distinguish two configured engine sessions. It is not automatically a standard field transmitted to the peer. SenderSubID and TargetSubID can identify desks under the agreement. OnBehalfOfCompID and DeliverToCompID can carry additional routing context through intermediaries. Validate which hop owns each field and whether the response reverses or remaps it.

**Interview follow-up**  Can two connections use identical identities?

Only under an explicitly designed profile and engine configuration with independent unambiguous state. A local qualifier cannot force a remote peer to recognize separate sessions.

### How do extensions and transport security affect support?

**Syllabus**  Custom tags · Custom dictionaries · Broker-specific extensions · Multi-asset FIX workflows · FIX over TLS

Version custom tag meaning, type, group location, permitted values and requiredness per broker. For options or futures preserve maturity, strike, side, put/call, units and multiplier. Validate the contract against the instrument master. FIX over TLS protects the channel with identity and certificate checks. It leaves endpoint authorization, role checks and log redaction to the systems.

**Interview follow-up**  What if a gateway removes an unrecognized field?

An apparently accepted order may lose execution constraints. Compare certified wire shapes at each hop and reject unsupported material terms explicitly.

### How do you fail over a session safely?

**Syllabus**  High availability · Failover · Message persistence

Fence the old owner, load the latest durable counters and messages, compare pending publications and reconnect under the agreed identity. Synchronize both directions. Reconcile open orders and effective trades before new release. Test the ambiguous window between remote acceptance and local acknowledgment. A second connection can amplify exposure if both nodes route.

**Interview follow-up**  Can the expected sequence be correct with missing fills?

Yes. Local persistence of engine state may precede application commit. Inspect the business journal and drop copy independently.

### How do you measure latency under backpressure?

**Syllabus**  Timestamp precision · Latency measurement · Clock synchronization · Backpressure · Queue buildup · Duplicate business events

Record monotonic intervals within one process. Compare UTC timestamps across machines only with a known synchronization bound. Nanosecond fields say nothing about absolute accuracy. Monitor arrival rate, queue growth, oldest age and high-percentile processing times. Throttle new submissions before queues exhaust capacity and preserve ordered execution handling. Deduplicate at business scope across sessions.

**Timestamp precision versus accuracy**  A microsecond timestamp can still come from a clock five milliseconds out of alignment. In a latency comparison, preserve the source resolution, synchronization uncertainty and exact capture point. Queue entry, socket write and first byte at the peer are different events. A faster clock format cannot recover a missing measurement.

**Interview follow-up**  Two clocks each have ±2 ms error. A report seems 1 ms early. What can you infer?

Relative error can reach 4 ms. The observation alone cannot establish causality or prove negative transit time. Use sequence and common-clock observations.

### Quick revision

Keep transport ownership unique, preserve application identity across hops and measure lag from arrival to durable effect.

### Solved practice

**After failover gateway A and drop copy B both send E90 under different sequences. What must be checked?**

Hint — Use the counterparty’s identity guarantee.

**Solution**  If both represent the same execution under a common scope, retain two deliveries and apply one fill. If each venue issues independent E90 IDs, use the documented composite key and cross-reference.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)

---

<a id="ch-05-17"></a>

## 05.17  FIX Practical Exercises

Use the included offline parser with synthetic frames. It handles a deliberately restricted ASCII subset. A full engine must also handle binary data, repeating groups, application dictionaries, authentication, schedules and persistence.

### How can you verify a raw message by hand?

**Syllabus**  Read raw messages. · Convert SOH-delimited messages into readable form. · Calculate BodyLength. · Calculate CheckSum. · Identify message validation errors.

Start at 8, read 9, then count the payload including all terminating SOH bytes. Sum the bytes through the last payload delimiter, take the remainder modulo 256 and compare with 10. Replace SOH with vertical bars only when displaying. The example below is generated from the exact bytes used in the exercise.

~~~FIX 4.4
8=FIX.4.4|9=47|35=0|49=FUND|56=BRKR|34=7|52=20260615-14:30:00|10=107|
~~~

**Interview follow-up**  Why does changing one digit sometimes preserve BodyLength?

Replacing a digit with another of the same byte width preserves length while changing the sum. A framing check alone misses the edit.

### How would you reconstruct a missing execution?

**Syllabus**  Construct complete order lifecycles. · Identify sequence gaps. · Simulate resend recovery. · Investigate duplicate executions.

Create C1, accept B90, then deliver fills E1 and E2. Suppress sequence 402 at the client and deliver 403. Compare the broker outbound journal with client inbound records under the same session epoch. Buffer 403 and request recovery of 402. Accept a legitimate first replay, then test a duplicate of E2. Reconcile gross, cumulative and current leaves.

**Interview follow-up**  What if broker outbound contains 402 but the client wire journal also contains it?

Inspect validation, callback, durable journal and projection. Re-requesting network delivery cannot repair an incorrect application mapping.

### What does a safe simulated session look like?

**Syllabus**  Configure a simulated FIX session. · Build a Python FIX parser. · Compare client and broker FIX logs. · Diagnose missing execution reports.

Use two local identities, isolated stores, no production credentials, reversed sender and target pairs and matching schedules. The sample configuration is illustrative. No live socket is required for this exercise. Run the parser below, compare its trace with the expected values and modify a copy of one frame. Its checksum and length checks precede extraction.

~~~text
role=initiator    sender=FUND   target=BRKR
role=acceptor     sender=BRKR   target=FUND
version=FIX.4.4   heartbeat=30  separateStores=true
~~~

~~~python
"""Offline FIX lesson. Handles single, flat ASCII frames only."""
SOH = b'\x01'

def frame(fields):
    body = SOH.join(x.encode('ascii') for x in fields) + SOH
    head = b'8=FIX.4.4\x019=' + str(len(body)).encode() + SOH
    prefix = head + body
    return prefix + ('10=%03d' % (sum(prefix) % 256)).encode() + SOH

def parse(raw):
    if len(raw) > 16384 or not raw.endswith(SOH):
        raise ValueError('size or missing delimiter')
    start, length, tail = raw.split(SOH, 2)
    if start != b'8=FIX.4.4' or not length.startswith(b'9=') or not length[2:].isdigit():
        raise ValueError('header')
    body, check = tail[:-7], tail[-7:]
    if len(body) != int(length[2:]) or not body.startswith(b'35=') or not body.endswith(SOH):
        raise ValueError('length or message type')
    expected = ('10=%03d' % (sum(raw[:-7]) % 256)).encode() + SOH
    if check != expected:
        raise ValueError('checksum')
    result = {}
    for item in raw[:-1].split(SOH):
        k, v = item.decode('ascii').split('=', 1)
        if not k.isdigit() or k in result or not v:
            raise ValueError('field outside exercise schema')
        result[k] = v
    return result

sample = frame(['35=0','49=FUND','56=BRKR','34=7','52=20260615-14:30:00'])
print(sample.replace(SOH, b'|').decode())
assert parse(sample)['34'] == '7'
for bad in (sample.replace(b'FUND', b'FUNDX'), sample.replace(b'34=7', b'34=8')):
    try:
        parse(bad)
    except ValueError as err:
        print('Rejected', err)
    else:
        raise AssertionError('bad frame admitted')

# One broker, one day, one order. Price in cents. No corrections here.
def apply(ledger, key, size, cents):
    if key in ledger and ledger[key] != (size, cents):
        raise ValueError('conflicting execution')
    ledger[key] = (size, cents)

broker = {402: ('E1',400,2495), 403: ('E2',600,2500)}
expected, held, ledger = 402, {}, {}
for n in [403, 402, 403]:
    if n > expected:
        print('Request', expected, 'through', n-1)
    if n < expected:
        print('Already processed sequence', n)
        continue
    held[n] = broker[n]
    while expected in held:
        apply(ledger, *held.pop(expected))
        expected += 1
apply(ledger, *broker[403])  # same business event via another delivery
totals = sum(q for q,p in ledger.values()), sum(q*p for q,p in ledger.values())
print('Units and cents', totals)
assert totals == (1000, 2498000) and expected == 404
try:
    apply(ledger, 'E2', 601, 2500)
except ValueError as err:
    print('Quarantined', err)
else:
    raise AssertionError('conflict admitted')
~~~

**Compare two journals without changing them**  Use direction, session identity, reset epoch and sequence to locate corresponding transport entries. Preserve original bytes. Compare application fields separately from replay metadata such as SendingTime and PossDupFlag. If the sender’s journal contains an execution but the receiver lacks it, locate the range in recovery history. If both have it, trace the application callback and committed receipt before requesting another replay.

**Interview follow-up**  What is outside the parser’s contract?

It assumes one complete frame at a time, no embedded SOH and no duplicate tags. A real streaming parser must bound buffers and process length-delimited payloads and groups.

### Quick revision

Preserve original bytes, recover the contiguous stream and compare effective execution totals at each consumer.

### Solved practice

**Change the sender’s last fill to the same execution ID with a different quantity in the local exercise. Predict the required result.**

Hint — Compare identity and normalized payload separately.

**Solution**  An exact repeat is harmless. A conflicting quantity under the same scoped ID must raise a conflict. Preserve both payloads and reconcile with the broker. An actual correction should arrive as a separately identifiable event.

### Further reading

- [FIX / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)
