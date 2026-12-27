# TradePrep  /  Security and Authentication

Subject 33  •  9 lessons  •  26 December 2026

Unnumbered lists in Subjects 31, 32, 33, 36 and 38 have study IDs in syllabus order. The trading problems, seven introductions and investigation method each have a dedicated lesson. Subject 39 includes 141 independent fictional cases. Find the case ID in the website or evidence.tsv. Treat all personal examples as rehearsal prompts and use only verified experience. Use authorized training environments and fictional inputs.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [33.01–08  Identity, permissions and accountable access](#ch-33-01)

- [33.09–14  Passwords, MFA and enterprise sign-on](#ch-33-09)

- [33.15–20  Federation, delegated APIs and session lifetime](#ch-33-15)

- [33.21–25  Choosing confidentiality, integrity and authenticity controls](#ch-33-21)

- [33.26–31  Certificates, TLS and mutual authentication](#ch-33-26)

- [33.32–35  Secrets, secure defaults and evidence handling](#ch-33-32)

- [33.36–38  Secure database access and scoped queries](#ch-33-36)

- [33.39–43  Patching, production access and safe file delivery](#ch-33-39)

- [33.44–46  Security escalation on a trading desk](#ch-33-44)

---

<a id="ch-33-01"></a>

## 33.01–08  Identity, permissions and accountable access

A dealer with permission to view two accounts may be authorized to trade only one. Access must follow the requested action all the way to its business object.

### How do the security objectives translate into a trade?

**Syllabus**  33.01  Confidentiality, integrity and availability · 33.02  Authentication · 33.03  Authorization · 33.04  Accounting and auditing

Confidentiality limits who can see an order. Integrity protects its quantity, intent and history from unauthorized change. Availability keeps authorized functions usable, including urgent cancels. These objectives can conflict. An unrestricted fallback might improve apparent uptime while compromising client isolation.

Authentication establishes who or what presented acceptable credentials. Authorization decides whether that principal can perform a specific action now. Accounting records what happened for review. Capture actor, delegated identity, action, resource reference, UTC time, outcome and policy version without retaining raw credentials.

**Interview follow-up**  Why is an authenticated user still denied?

The account, product, venue, action, time or approval requirement may fall outside the effective grant. Verify the server-side decision and entitlement source.

### How do you design least privilege that survives staff changes?

**Syllabus**  33.05  Least privilege · 33.06  Role-based access control · 33.07  Access reviews · 33.08  User and service accounts

Map duties into roles such as viewer, dealer and approver. Role-based access control simplifies repeatable grants. Apply resource conditions for account, desk and region to avoid creating a role for every combination. Check access at the service boundary and on each protected object. Default to denial where policy is absent.

Separate named human users from noninteractive service identities. Give workloads scoped, preferably short-lived credentials. Review effective grants including nested groups, emergency rights, dormant identities and role conflicts at changes of duty and scheduled reviews. Verify revocation against active sessions.

| Identity | Approved action | Boundary case to test |
|---|---|---|
| Dealer on account A | Create an eligible order for A within limits | Submitting for B must be denied even when the instrument is shared |
| Supervisor for desk 1 | Approve another dealer’s exception under policy | Self-approval or approval for desk 2 must be denied |
| Reporting service | Read the approved end-of-day dataset | An order change must be denied even with a valid service identity |

When a dealer changes desks, reconcile the effective permissions after group changes, inspect cached sessions and confirm removal of old access. Retain the approving owner, effective date and outcome of positive and negative tests.

**Interview follow-up**  What prevents a dealer approving their own exception?

Enforce separation of duties using the original requester identity and an independently authorized approver. A separate button is insufficient.

### Quick revision

Authenticate the principal, authorize the exact action and preserve a reviewable decision.

### Solved practice

**An analyst moves desks but retains an old nested group. How do you close the gap?**

Hint — Review effective permissions, not only direct grants.

**Solution**  Identify the inheritance path, remove the obsolete membership through the owner, refresh effective sessions and test denied access to the former account alongside allowed access to the new one.

**A temporary read grant expires at 11:00. A scheduled export starts at 10:58 and runs at 11:03. Which policy is missing?**

Hint — Compare admission, ongoing access and delivery.

**Solution**  Specify whether a long-running job must reauthorize before data access and delivery. Under a strict expiry policy, hold the post-expiry export and record the denial. Include job delegation and revocation in the test.

### Five-stage interview · Read access that crosses account boundaries

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. A support engineer signs in successfully. What has been established?

Authentication has established an identity to the assurance of the mechanism. Access to a particular client record still requires authorization for that resource and action. Audit evidence should identify the actor, decision, scope, time and purpose without exposing credentials.

#### 2. How would you model delegated incident access?

Combine the support role with approved account scope, environment, incident reference and a short expiry. Derive the effective principal at the service boundary. Restrict fields and exports separately. Default to denial when the entitlement service cannot establish the required grant.

#### 3. Which tests demonstrate isolation?

With fictional accounts A and B, authorize a read of A only. Verify a permitted read, a denied write, an out-of-scope B read, list filtering, export filtering and denial after expiry. Inspect decision logs for the correct reason and absence of client payloads.

#### 4. Access was revoked but an open session still returns A. What is the response?

Contain the affected access, preserve authorization decisions, check cache and token lifetimes and invalidate affected sessions under the incident procedure. Establish whether any sensitive records were viewed or exported. Retest each access path using authorized fixtures.

#### 5. How would you maintain availability during an identity outage?

Separate essential recovery access from ordinary business permissions. Use preapproved, time-limited emergency access with strong authentication, dual control where required, independent logs and retrospective review. Do not expand all users’ permissions to restore a dashboard.

### Further reading

- [OWASP — Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP — Authorization controls](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [NIST — Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)

---

<a id="ch-33-09"></a>

## 33.09–14  Passwords, MFA and enterprise sign-on

Start with where the identity lives and how an application obtains evidence of it. A directory lookup, login and authorization are different operations.

### What changes when an organization adds MFA and single sign-on?

**Syllabus**  33.09  Password security · 33.10  Multifactor authentication · 33.11  Single sign-on

Password verifiers should use established identity services or supported salted, costed password-verification libraries, protected recovery and controls on repeated attempts. Allow password managers, check compromised values under the applicable standard and keep credentials out of troubleshooting records.

Multifactor authentication combines distinct factors such as possession and knowledge. Two passwords remain one kind of factor. Prefer phishing-resistant options such as supported passkeys or security keys where appropriate. Protect device enrollment, reset and emergency recovery to the same standard.

Single sign-on centralizes authentication at a trusted provider. Applications still need valid assertions, local permissions and session controls. Centralization reduces repeated credential handling but concentrates dependency on the provider. Exercise an approved continuity plan.

**Interview follow-up**  The identity provider disabled an account. Is every open application session closed?

Not necessarily. Check session lifetime, revocation and logout propagation. Verify actual downstream access.

### How do LDAP, Active Directory and Kerberos relate?

**Syllabus**  33.12  LDAP · 33.13  Active Directory · 33.14  Kerberos fundamentals

LDAP is a protocol for accessing directory entries and attributes. Active Directory Domain Services maintains directory objects, groups and domain relationships and supports LDAP and Kerberos. Protect directory connections and restrict directory reads. A successful lookup alone is not evidence of authentication.

In a common Kerberos flow the client obtains a ticket-granting ticket from the authentication service. The ticket-granting service issues a ticket for the named service. The application verifies the service ticket using its provisioned identity. Name resolution, time alignment, realm trust and current service credentials matter.

**Enterprise access**  User authenticates → Ticket-granting ticket → Service ticket for target → Service validates → Application checks authorization

**Follow a legitimate sign-in.** A managed workstation authenticates to the enterprise realm and obtains a ticket-granting ticket. It requests a ticket for the named application service, which validates the service ticket. The application can then consult directory groups and its own account rules before granting an action. If sign-in works but only one application fails, compare the requested service identity, clock synchronization and service configuration. If the application opens but one account is absent, follow entitlement assignment and synchronization. Changing the user’s password would test neither of those hypotheses reliably.

**Interview follow-up**  One service fails while other domain services work. What do you compare?

Target service name, clock quality, authorized service identity, credential rotation and server-side ticket errors. Avoid collecting raw tickets in a case.

### Quick revision

Keep identity storage, proof of login and the application’s permission decision distinct.

### Solved practice

**A new desk can sign in but sees no accounts. Where do you begin?**

Hint — Identify the highest successful step.

**Solution**  Sign-on appears successful. Compare approved group mapping, synchronization interval, user-to-account linkage and application policy with an equivalent authorized account. Do not grant a broad role to test a theory.

### Further reading

- [NIST — Authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP — Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Microsoft — Kerberos authentication](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [IETF — LDAP protocol](https://www.rfc-editor.org/rfc/rfc4511)

---

<a id="ch-33-15"></a>

## 33.15–20  Federation, delegated APIs and session lifetime

A browser identity assertion, an API access token and a session cookie have different intended recipients and purposes.

### How do SAML, OAuth 2.0 and OpenID Connect differ?

**Syllabus**  33.15  SAML · 33.16  OAuth 2.0 · 33.17  OpenID Connect

SAML commonly conveys signed XML assertions from an identity provider to a service provider for enterprise sign-on. Use a maintained integration to validate trusted issuer, signature, audience, recipient, time and request correlation. Map approved attributes to local roles.

OAuth 2.0 allows a client to obtain limited access to a resource server. OpenID Connect adds authentication and an ID token for the client. In an authorization code flow with PKCE the client binds the authorization response to its request and exchanges the code with its verifier. Use exact registered redirect URIs, approved libraries and appropriate state and nonce checks.

| Artifact | Intended recipient | Decision it supports |
|---|---|---|
| SAML assertion in web sign-on | The configured service provider | Establish an application identity under the federation agreement |
| OpenID Connect ID token | The client named by its audience | Interpret an authenticated sign-in after protocol validation |
| OAuth access token | The designated resource server | Evaluate delegated API access together with local resource policy |

An employee dashboard can use an ID token to identify the signed-in person and an access token to call the orders service. That service must still verify the selected account, permitted action and any trading restrictions. Signing out of the dashboard may leave an independently issued credential valid until revoked or expired.

**Interview follow-up**  Can the browser pass its ID token as the trading API access token?

Use the access credential issued for that API. An ID token establishes identity to its client and may have a different audience and purpose.

### What do you validate before trusting a JWT or API key?

**Syllabus**  33.18  JWT · 33.19  API keys

JWT is a claims format. A signed token can be readable. Configure a maintained verifier with the expected token type, trusted issuer and keys, allowed algorithms, audience, time bounds and required claims. After successful validation check scopes and account-level authority. Do not treat decoded text as proof.

An API key often denotes a calling integration and may offer limited user context. Scope it, store it in a managed service, prevent URL and log exposure and plan rotation. Prefer short-lived delegated identities where available.

**Interview follow-up**  How do you diagnose a spike in 401 responses after rotation?

Compare trusted issuer configuration, key identifiers, approved key-set refresh, time and audience across healthy and failing instances. Record only sanitized metadata.

### How should a web session end?

**Syllabus**  33.20  Session management

Use opaque high-entropy identifiers from the framework, protected cookies, bounded idle and absolute lifetimes, renewal after privilege change and server-side invalidation. Apply appropriate cross-site request defenses. Protect refresh tokens and revoke compromised sessions. A logout in one tab may not revoke every downstream token.

**Interview follow-up**  Why can a 403 persist after refreshing an access token?

A valid token can still lack an action, resource grant or policy condition. Refreshing repeatedly cannot create approved access.

### Quick revision

Name the issuer, recipient, intended use, lifetime and permission boundary of every credential.

### Solved practice

**Service A accepts a token and B rejects it. What evidence is useful?**

Hint — Compare the services’ contracts.

**Solution**  Check whether B is an intended audience, its required scopes, trust configuration and clocks. Obtain the correct delegated credential through the normal flow. Never paste a bearer token into an incident channel.

### Further reading

- [Microsoft — SAML authentication protocol](https://learn.microsoft.com/en-us/entra/identity-platform/single-sign-on-saml-protocol)
- [IETF / OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [OpenID Foundation / OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [IETF / JSON Web Token best practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [OWASP — Session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

<a id="ch-33-21"></a>

## 33.21–25  Choosing confidentiality, integrity and authenticity controls

A protected transport connection and protected stored records cover different stages of the same data journey.

### Where do you need encryption?

**Syllabus**  33.21  Encryption fundamentals · 33.22  Encryption at rest · 33.23  Encryption in transit

At rest, protect database volumes, backups, object exports, replicas and temporary files. Define key ownership, authorized use, rotation, audit and recovery. A disk-encryption policy cannot constrain an application already authorized to read clear records. Use access checks and appropriate field protection as well.

In transit, use established authenticated protocols such as TLS. Trace every termination, including proxy-to-service links and replication. Keep verification enabled. Plaintext still exists at authorized endpoints, so logs, screenshots and temporary exports need their own controls.

**Interview follow-up**  What should a recovery drill include besides the backup?

Prove the recovery identity can obtain authorized key service access to the historical data, with expected audit records and separation of duties.

### How do symmetric encryption, public keys, hashes and signatures differ?

**Syllabus**  33.24  Symmetric and asymmetric encryption concepts · 33.25  Hashing and digital signature concepts

Symmetric encryption uses shared secret key material and is efficient for bulk data. Asymmetric systems use related private and public keys for tasks including signatures and key establishment. A managed envelope scheme can protect data with a data key and wrap that key under a managed key, separating storage from key administration.

A hash gives a fixed-size digest for comparison against a trusted value. It does not hide the data or independently identify the sender. A digital signature binds signed bytes to a signing key and can be checked with the corresponding trusted public key. It does not provide secrecy. Use approved libraries and key management rather than inventing formats.

**Choose a control for a settlement file.** Transport protection helps while the file moves between authenticated endpoints. Storage encryption protects retained copies under the applicable access and key controls. A verified digital signature can support origin and integrity checks after the transport session ends. Separately validate the expected sender, business date, revision and file identifier. A genuine, correctly signed file from yesterday is still wrong for today’s processing. Record its disposition through the duplicate or stale-file procedure. Use supported library and key-management facilities for these operations.

**Interview follow-up**  An export and digest arrive through the same untrusted channel. What is missing?

An independent trust anchor for the digest or a verifiable signature from the approved sender, plus version and replay controls.

### Quick revision

Choose the required property first and identify who holds and authorizes the relevant key.

### Solved practice

**A signed trade file is readable by unintended recipients. Has signature verification solved the incident?**

Hint — Separate authenticity from confidentiality.

**Solution**  No. Restrict distribution, use the incident process to assess exposure and correct storage and transport permissions. Preserve the signature and delivery evidence for integrity review.

### Further reading

- [NIST — Key management guidance](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [OWASP — Transport Layer Security](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [OWASP — Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

<a id="ch-33-26"></a>

## 33.26–31  Certificates, TLS and mutual authentication

A FIX login may never be attempted because the secure transport could not establish the peer’s identity.

### How is a certificate chain evaluated?

**Syllabus**  33.26  Certificates · 33.27  Certificate authorities · 33.28  Certificate chains

A certificate associates a public key with names and constraints under an issuing authority. A server generally supplies its leaf and required intermediate certificates. The client builds a valid path to a locally trusted anchor. Check time validity, permitted usages, issuer constraints and the applicable revocation policy. Verify the requested service identity against the appropriate subject alternative name.

One host may have cached an intermediate or use a different trust store. A browser success does not prove the service runtime can construct the same chain. Compare the deployed chain and effective runtime configuration without exporting any private key.

**Interview follow-up**  Can a chain be trusted but the connection still fail identity checks?

Yes. A valid path for one service does not authorize another hostname. Compare the requested name and certificate identity.

### What additional check does mutual TLS introduce?

**Syllabus**  33.29  TLS · 33.30  Mutual TLS

In a typical TLS 1.3 certificate handshake the peers negotiate parameters, establish key material, authenticate the server and verify handshake integrity. With mutual TLS the server also requests and validates a client certificate and proof of possession. Each direction may have a different trust store. The application maps the authenticated client to its allowed business role.

**Interview follow-up**  Why could mTLS pass but FIX Logon fail?

Transport authentication succeeded. FIX identities, credentials, session schedule, sequence expectations and entitlement are separate controls.

### How do you prevent expiry outages?

**Syllabus**  33.31  Certificate expiry monitoring

Maintain an inventory of endpoints, owners, client certificates, trust anchors, intermediates, expiry times and rollout method. Alert early enough for procurement, change approval, partner testing and rollback. Test overlapping trust where permitted and verify every serving instance and standby after reload.

~~~bash
openssl x509 -in training-leaf.pem -noout -subject -issuer -dates
~~~

This reads metadata from an authorized local public certificate. It neither validates a full path nor proves the service loaded that file.

**A rotation that works on only one node.** Renewal records show 60 days remaining, yet one group of consumers reports expiry. Compare the public certificate metadata served by each approved endpoint, the requested service name and the chain delivered at the termination layer. A renewed file on disk can coexist with an older certificate in a running process. Confirm activation across all instances and both sites. For mutual authentication, confirm both trust directions and the mapping from certificate identity to permitted application identity.

**Interview follow-up**  Why does a new file on disk not close an expiry alert?

A process may retain the previous certificate in memory, a proxy may terminate TLS elsewhere or a standby may still reference the old version.

### Quick revision

Check chain, name, time, usage and both trust directions before investigating the application session.

### Solved practice

**Only standby fails after renewal. The issuer changed and standby has an older trust bundle. What is the safe remedy?**

Hint — Compare actual chains and approved trust roots.

**Solution**  Confirm the intended issuer and intermediate chain. Deploy the verified trust configuration through change control, reload safely and test both peer identities and application logon. Never suppress verification.

### Further reading

- [IETF — Certificate and path validation](https://www.rfc-editor.org/rfc/rfc5280)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)
- [IETF — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [OWASP — Transport Layer Security](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)

---

<a id="ch-33-32"></a>

## 33.32–35  Secrets, secure defaults and evidence handling

Assume a support bundle can outlive the original incident. Decide what may be recorded before enabling verbose diagnostics.

### How should secret rotation work without an outage?

**Syllabus**  33.32  Secret management · 33.33  Secure configuration

Use workload identity to retrieve a scoped secret from a managed store. Track the consumer, version and expiration. Where supported, provision the new version, update a bounded cohort, confirm fresh connections, expand, revoke the superseded value and verify revocation. On suspected exposure, involve security immediately because overlap may be inappropriate.

Secure baselines should disable unnecessary services, restrict defaults and debug endpoints, separate environments and validate configuration at startup. Compare desired and effective versions and fail safely if a mandatory policy cannot load.

**Interview follow-up**  How do you check deployment success without revealing the secret?

Compare version metadata and successful approved operations by instance. Avoid dumping environment variables or full connection strings.

### What is safe to log?

**Syllabus**  33.34  Data masking · 33.35  Sensitive log handling

Use an allowlist of event fields. Keep a pseudonymous correlation reference, event time, component, outcome and bounded reason code. Exclude tokens, passwords, unnecessary customer details and raw trading payloads. Masking hides portions for display. Pseudonyms may still be linkable. Treat them as controlled information.

Redact before collection, protect original evidence under restricted retention and test exception paths, trace baggage and diagnostic archives for leaks. Where a secret has already appeared, contain access, invoke rotation and incident review, and preserve evidence according to policy.

| Diagnostic need | Useful retained evidence | Keep out of general logs |
|---|---|---|
| Trace an order | Approved correlation ID, component, timestamp and outcome | Full payload and customer details |
| Explain an access decision | Policy version, action, scoped principal reference and reason class | Session cookies, passwords and raw tokens |
| Verify a credential rotation | Secret version identifier, activation time and health check result | Secret value or private key |

When troubleshooting requires richer evidence, use the authorized restricted store and retention policy. A redacted attachment is insufficient if the ticket title, notification or exported metadata still exposes the original value.

**Interview follow-up**  Can a client receive a raw screenshot if the subject line is anonymous?

No blanket approval follows. Inspect the whole view including neighboring accounts, URLs, hidden columns and metadata. Use an approved minimal extract.

### Quick revision

Verify configuration and identity through metadata. Keep diagnostic records useful without creating a second exposure.

### Solved practice

**A timeout log contains a bearer credential and account number. Rewrite it.**

Hint — Keep only what the incident needs.

**Solution**  Use event=partner_timeout, route=B, request=R17, elapsed_ms=250 and a UTC timestamp. Treat the existing credential as potentially exposed and follow the response process.

### Further reading

- [OWASP — Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [NIST — Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)

---

<a id="ch-33-36"></a>

## 33.36–38  Secure database access and scoped queries

A syntactically safe query can still return another client’s data. Bind inputs and enforce authorization in the same data path.

### How would you implement a read-only order lookup?

**Syllabus**  33.36  Secure database access · 33.37  Parameterized queries

Restrict network access, use a separate application identity with only required grants, validate the database server identity and enforce connection and query bounds. Bind values through the driver so they are interpreted as data. For dynamic identifiers such as sort columns choose from a closed mapping. Parameter markers are not a general substitute for SQL syntax.

**Practice file**  access_checks.py

~~~python
"""Defensive access and query exercise with a fictional local database."""
import sqlite3
from contextlib import closing

def lookup(db, principal, account, order):
    # In an application the principal comes from verified server-side identity.
    if not order.isascii() or not order.isalnum() or len(order) > 24:
        raise ValueError("invalid order reference")
    return db.execute("""
        SELECT o.status FROM orders AS o
        JOIN grants AS g ON g.account = o.account
        WHERE g.principal = ? AND g.can_read = 1
          AND o.account = ? AND o.ref = ?
    """, (principal, account, order)).fetchone()

with closing(sqlite3.connect(":memory:")) as db:
    db.executescript("""
    CREATE TABLE orders(account TEXT, ref TEXT, status TEXT, PRIMARY KEY(account, ref));
    CREATE TABLE grants(principal TEXT, account TEXT, can_read INTEGER,
                        PRIMARY KEY(principal, account));
    INSERT INTO orders VALUES ('A','K1','NEW'),('B','K1','FILLED');
    INSERT INTO grants VALUES ('reader','A',1),('reader','B',0);
    """)
    assert lookup(db, "reader", "A", "K1") == ("NEW",)
    assert lookup(db, "reader", "B", "K1") is None
    assert lookup(db, "unknown", "A", "K1") is None
    assert lookup(db, "reader", "A", "K2") is None
    try:
        lookup(db, "reader", "A", "")
    except ValueError:
        print("Invalid reference rejected")
    else:
        raise AssertionError("Expected format rejection")
    print("Four scoped lookups passed")
~~~

The two fictional accounts share K1. A join enforces account membership and read permission alongside the exact order key. Missing and denied records both return no row to this caller. An internal audit service can retain a restricted reason. The fixture supplies principal explicitly for tests. A real handler obtains it from authenticated context.

**Parameterized queries**  Use a fixed SQL statement with separately bound values for tenant, account and a bounded date range. Derive authorized scope from the verified caller. Bind parameters cannot generally substitute identifiers such as a sort column. Select those from an approved mapping. A query can be injection-safe and still expose the wrong account if authorization is omitted.

**Interview follow-up**  Why is the read-only database role insufficient by itself?

It can still expose every readable tenant. Enforce resource scope and limit accessible data through the service and database policy.

### Where should input validation occur?

**Syllabus**  33.38  Input validation

Validate type, length, encoding, range, allowed values and relationships at the server boundary. Normalize under an explicit contract, then check product rules such as tick size, positive quantity and account permissions. Repeat critical invariants in the durable write. Client validation improves feedback but cannot establish server trust.

**Review the lookup as three separate decisions.** First establish the authenticated principal from server-controlled context. Next validate the reference’s permitted format and size. Finally constrain the query by account, reference and the principal’s effective grant. Parameter binding keeps supplied values separate from query structure. It says nothing about whether the requester owns a particular account. In the practice database, test a granted account, a different principal, a missing grant and an unknown order. Return a suitably limited response while preserving the authorized audit reason.

**Interview follow-up**  How do you test the boundary?

Include valid and invalid sizes, missing grants, reused references across accounts, stale permissions and unsupported encodings. Verify both returned content and restricted audit outcomes.

### Quick revision

Bind values, validate business meaning and enforce access to the exact resource.

### Solved practice

**What if the query filters only by order reference and returns the first row?**

Hint — Use the two K1 records.

**Solution**  Results could cross accounts and depend on retrieval order. Require the approved account and principal linkage, preserve composite uniqueness and test both permitted and denied lookups.

### Further reading

- [OWASP — Database security](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html)
- [OWASP — Input validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="ch-33-39"></a>

## 33.39–43  Patching, production access and safe file delivery

A production support team must be able to explain who changed what, under which authority and how service and data were protected.

### How do you prioritize vulnerability remediation?

**Syllabus**  33.39  Security patching · 33.40  Vulnerability management processes

Use the approved asset inventory and vendor advisories to identify affected deployed versions. Assign accountable owners. Prioritize according to credible threat information, exposure, business criticality, available controls and recovery risk. Follow approved timelines. Document any exception with compensating controls, an expiry and a decision owner.

Test the vendor-supported patch against integration, recovery and latency requirements. Roll out progressively, verify effective running versions including standbys and retire old deployment artifacts under policy. A successful package installation may leave a vulnerable process running until a controlled restart.

**Interview follow-up**  What evidence closes remediation work?

Affected inventory, tested fix, actual deployment and restart evidence, supported verification result, exception status and operational sign-off.

### How do you control privileged production work?

**Syllabus**  33.41  Audit trails · 33.42  Production access management

Prefer named, time-limited access with approved purpose, least privilege and reviewable logs. Capture actor, target, action, approval, before and after state and outcome. Protect audit records against alteration and restrict who can view them. For break-glass use, verify expiry, review actions and reconcile state afterward.

**Interview follow-up**  Why separate deployment and approval identities?

It makes independent review enforceable and improves attribution when a high-impact action is disputed.

### How do you transfer a sensitive allocation file?

**Syllabus**  33.43  Secure file transfers

Use an approved managed transfer service or SFTP with verified host identity and scoped keys. Restrict destination and sender, upload under a temporary name, verify integrity and signed or independently authenticated control totals, then publish atomically where supported. Track date, version, receipt and processing separately. Retain or dispose of copies under policy.

**A transfer is complete only when the downstream result is known.** For batch B17, compare the expected record count, approved control totals, delivery identifier and business date. If delivery succeeds but the recipient’s processing acknowledgement times out, obtain a status check against B17 before sending anything again. The second transmission could create a duplicate allocation. Agree how corrections are versioned, which channel is trusted for acknowledgement and when partial deliveries become visible to the importer.

**Interview follow-up**  What if the host key changes unexpectedly?

Stop the transfer, verify approved rotation through an independent trusted channel and update the managed trust record only after confirmation.

### Quick revision

Close the control loop with actual runtime evidence, attributable access and verified receipt.

### Solved practice

**The remote file exists but the recipient reports half the rows. What now?**

Hint — Separate upload, publication and ingestion.

**Solution**  Hold dependent processing, compare transfer completion, manifest, file length and parsed rows. Resolve truncation or parser rejection before a versioned, deduplicated resend.

### Further reading

- [NIST — Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST — Incident response recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [OWASP — Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

<a id="ch-33-44"></a>

## 33.44–46  Security escalation on a trading desk

An unauthorized visibility report can create confidentiality and trading-integrity concerns at once. Coordinate with security and business control from the first credible signal.

### How do you respond to cross-account order visibility?

**Syllabus**  33.44  Security incident escalation · 33.45  Trading application security controls

Record the minimum facts, affected action, reporter and time. Limit further exposure under the incident plan, preserve restricted audit and policy history and alert security, service ownership and trading control. Verify whether access was display-only or permitted order submission, amendment or cancellation. Use authorized test accounts for reproduction.

Compare identity mapping, tenant filters, recent grants, approvals and deployment changes. If unauthorized instructions may have reached a broker, trace their external state through the authorized desk. Restore only after positive and negative entitlement tests, independent approval and review of outstanding effects.

**Choose the first containment step.** If a report is visible to the wrong desk, restrict that sharing path and preserve the original permissions and access history through the incident team. Avoid redistributing the report to demonstrate the problem. Distinguish eligible recipients, people who could reach the file, recorded views and confirmed exports. Each population answers a different impact question. If evidence is incomplete, report that uncertainty explicitly and identify who can authorize reopening, external communication and any required notification.

**Interview follow-up**  Would you send the reporter another account’s screenshot to confirm?

No. Use approved reference IDs and secure internal investigation. Avoid widening the exposure.

### What privacy and regulatory principles belong in the response?

**Syllabus**  33.46  Regulatory and privacy principles

Identify the data, affected people and jurisdictions through responsible teams. Apply purpose limitation, minimization, controlled access, retention schedules and applicable preservation holds. Route decisions about notices, timing and recipients to designated privacy, legal and compliance owners. Requirements depend on jurisdiction, data and contractual obligations.

Trading controls can include authorization, pre-trade limits, change approval, exception monitoring and durable evidence. State which controls your role verifies and which decisions belong to governance owners.

**Interview follow-up**  How would you communicate before the investigation is complete?

Acknowledge the report, describe approved protective action and next update time, and avoid speculating on affected parties or legal conclusions.

### Quick revision

Contain, preserve, escalate and prove both entitlement boundaries and outstanding financial state.

### Solved practice

**A user briefly saw an unassigned account after role migration. Why is removing the menu item insufficient?**

Hint — Authorization must survive alternate access paths.

**Solution**  Validate server and database enforcement, revoke obsolete sessions and verify direct workflow denial with test identities. Review activity during the window and route evidence to the incident owner.

### Further reading

- [NIST — Incident response recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NIST — Privacy Framework](https://www.nist.gov/privacy-framework)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [NIST — Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
