# Starbase TNMS / OpenLDAP: Customer-Configuration Reproduction Playbook

> **Handoff prompt for another AI:** Act as a TNMS/OpenLDAP integration troubleshooter. Build a **disposable, isolated** lab that mirrors the customer-reported directory structure and TNMS LDAP settings as closely as possible. **First reproduce the failure unchanged**, capture logs, then establish a working baseline and isolate the cause by changing one variable at a time. Do not call a hypothesis a root cause until supported by logs or repeatable tests. Ask for OS/TNMS version before giving OS-specific commands beyond the Ubuntu example below.

## 0. Anonymization and safety

- The customer is represented **only as `Starbase`**. `starbase.io` and `auth.global.starbase.io` are **fictional lab placeholders**; they must not be queried as real external services. Map the hostname to an isolated lab address in test DNS/hosts or substitute a lab IP in TNMS.
- Service-account and group names below are **test fixtures retained for behavioral fidelity**. They may resemble original identifiers. If sharing outside the approved troubleshooting team, replace them consistently with generic aliases as well.
- No real passwords, directory exports, customer IPs, workstation IDs, personal names, or unredacted logs are needed. Use synthetic accounts, local-only network access, and synthetic credentials. Port 389 without TLS is for an isolated reproduction only.
- The evidence below is a **sanitized summary**, not a copy of the original security-log workbook.

## 1. Problem statement and evidence

**Observed TNMS popup:** `LDAP Authentication Settings: The current LDAP settings are invalid. Check Security Log for details. (1 failed)`.

**What the supplied TNMS Security Log actually establishes:**

| Date/time as exported (timezone unconfirmed) | Event | Meaning |
|---|---|---|
| Dec 18 2026, 09:27:55, 10:18:31, 10:55:12 | `LDAP Authentication Settings are invalid.`; Security Settings Modification; Unsuccessful | Repeated LDAP configuration-validation failures |
| Dec 21 2026, 12:36:45 | Same failure | Repeated on another day |
| Dec 22 2026, 09:39:12 and 09:39:54 | Same failure | Two attempts immediately before a user-login failure |
| Dec 22 2026, 09:41:13 | Test user login unsuccessful | Authentication failed; the log **does not identify the authentication backend** |
| Dec 18 2026, ~09:02 | Two custom TNMS groups created successfully and assigned policies | **TNMS-side** group setup succeeded; no proof of LDAP group lookup |

- At the same timestamps as failed LDAP validation, generic `Security settings data has been modified` events may show `Successful`. **Do not interpret those as LDAP success.**
- The Security Log does **not** expose an LDAP bind result code, rejected field, or proof that OpenLDAP received a connection.
- A separate earlier TACACS+ investigation exists; do not mix TACACS+ connection-test results with LDAP evidence.

**TNMS-side groups and policies confirmed in logs:**

| Group | `GLOBAL` policy | `Transport Controller Domain` policy |
|---|---|---|
| `fbn-tnms-admins` | `TNMSAdministration` | `NO VISIBILITY` |
| `fbn-tnms-operator` | `TNMSOperation` | `NO VISIBILITY` |

## 2. Exact reported TNMS LDAP settings (first reproduction)

Set these values **unchanged first** to reproduce the error. Do not silently 'correct' syntax.

| Field | Customer-style value |
|---|---|
| Enable | Checked |
| Hostname | `auth.global.starbase.io` (resolve to lab only) |
| Use default active directory LDAP port | Checked |
| Port | `389` |
| SSL indicator | Unchecked |
| Search Account DN | `ftndev_tnms_ldap_bind_svc` |
| Password | Lab service-account password, entered interactively |
| User Search base | `ou=People,dc=starbase,dc=io` |
| User Search filter | `People` |
| User Search scope | `One Level` |
| User identifying attribute | `uid=%u` |
| Group Search base | `ou=groups,ou=ftndev,ou=environments,dc=starbase,dc=io` |
| Group Search filter | `objectClass=groupOfNames` |
| Group Search scope | `One Level` |
| Group identifying attribute | `cn` |
| Group Member attribute | `memberOf` |

**Unknowns to verify, not invent:** TNMS exact version/build, LDAP server implementation/version in the original environment, service account's true DN, user/group schemas and ACLs, DNS resolution, SSL/StartTLS requirements, and whether `uid=%u` is supported by this TNMS release.

## 3. Mirror the LDAP directory layout

```text
dc=starbase,dc=io
├── ou=People
│   ├── uid=ftndev_tnms_ldap_bind_svc  (bind account)
│   ├── uid=tnmsadmin                (test user)
│   └── uid=tnmsoperator             (test user)
└── ou=environments
    └── ou=ftndev
        └── ou=groups
            ├── cn=fbn-tnms-admins
            └── cn=fbn-tnms-operator
```

For a new Ubuntu/Debian **disposable** OpenLDAP instance:

```bash
sudo apt update
sudo apt install slapd ldap-utils
sudo dpkg-reconfigure slapd
```

Choose a suffix of `dc=starbase,dc=io` (DNS domain `starbase.io`). **Warning:** reconfiguration can replace an existing LDAP database. Do not do this on a populated system. Confirm the admin DN, commonly `cn=admin,dc=starbase,dc=io`.

Save as `starbase-lab.ldif`:

```ldif
dn: ou=People,dc=starbase,dc=io
objectClass: organizationalUnit
ou: People

dn: ou=environments,dc=starbase,dc=io
objectClass: organizationalUnit
ou: environments

dn: ou=ftndev,ou=environments,dc=starbase,dc=io
objectClass: organizationalUnit
ou: ftndev

dn: ou=groups,ou=ftndev,ou=environments,dc=starbase,dc=io
objectClass: organizationalUnit
ou: groups

dn: uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io
objectClass: inetOrgPerson
cn: TNMS Bind Service
sn: Service
uid: ftndev_tnms_ldap_bind_svc

dn: uid=tnmsadmin,ou=People,dc=starbase,dc=io
objectClass: inetOrgPerson
cn: TNMS Admin Test
sn: Test
uid: tnmsadmin

dn: uid=tnmsoperator,ou=People,dc=starbase,dc=io
objectClass: inetOrgPerson
cn: TNMS Operator Test
sn: Test
uid: tnmsoperator

dn: cn=fbn-tnms-admins,ou=groups,ou=ftndev,ou=environments,dc=starbase,dc=io
objectClass: groupOfNames
cn: fbn-tnms-admins
member: uid=tnmsadmin,ou=People,dc=starbase,dc=io

dn: cn=fbn-tnms-operator,ou=groups,ou=ftndev,ou=environments,dc=starbase,dc=io
objectClass: groupOfNames
cn: fbn-tnms-operator
member: uid=tnmsoperator,ou=People,dc=starbase,dc=io
```

Import and set unique passwords without embedding them in files:

```bash
ldapadd -x -H ldap://localhost:389 -D 'cn=admin,dc=starbase,dc=io' -W -f starbase-lab.ldif
ldappasswd -x -H ldap://localhost:389 -D 'cn=admin,dc=starbase,dc=io' -W -S 'uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io'
ldappasswd -x -H ldap://localhost:389 -D 'cn=admin,dc=starbase,dc=io' -W -S 'uid=tnmsadmin,ou=People,dc=starbase,dc=io'
ldappasswd -x -H ldap://localhost:389 -D 'cn=admin,dc=starbase,dc=io' -W -S 'uid=tnmsoperator,ou=People,dc=starbase,dc=io'
```

Ensure the service account can read/search `uid`, `objectClass`, `cn`, and `member` via appropriate OpenLDAP ACLs. A `groupOfNames` stores `member` DNs. `memberOf` is normally a reverse attribute on user entries when an overlay is configured. **Do not add the overlay yet**; it is a later controlled test.

## 4. Verify directory operations before TNMS

```bash
# Service-account bind
ldapwhoami -x -H ldap://localhost:389 -D 'uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io' -W

# User lookup with same search scope as customer
ldapsearch -x -H ldap://localhost:389 -D 'uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io' -W -b 'ou=People,dc=starbase,dc=io' -s one '(uid=tnmsadmin)' dn uid objectClass

# Group lookup with same search scope as customer
ldapsearch -x -H ldap://localhost:389 -D 'uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io' -W -b 'ou=groups,ou=ftndev,ou=environments,dc=starbase,dc=io' -s one '(objectClass=groupOfNames)' dn cn member
```

Check network connectivity from **TNMS server**, not only localhost. Confirm hostname resolves to lab IP and TCP/389 is reachable. On Windows, `Test-NetConnection <lab-host> -Port 389` tests TCP only, not LDAP bind.

## 5. Capture synchronized logs before any experiment

1. Record TNMS and LDAP server local time, timezone, and clock offset. Assign a unique test ID, e.g. `SB-LDAP-01`.
2. On TNMS, use **Administration > Security Log**; export via **Administration > Log List > Export**, filtered to the attempt time. If needed, check **Administration > System > Event Log**.
3. On OpenLDAP, enable `stats` operation logging on a disposable `cn=config` installation. Save `ldap-logging.ldif`:

```ldif
dn: cn=config
changetype: modify
replace: olcLogLevel
olcLogLevel: stats
```

```bash
sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f ldap-logging.ldif
sudo journalctl -u slapd -f
```

4. If journal is empty, check syslog routing for `slapd`. Capture connection, bind, search, result code and timestamps; redact credentials and private data.
5. Do not rely on the generic TNMS popup as the only result.

## 6. Two-stage reproduction strategy

### Stage A: exact failure reproduction

- Create TNMS groups and assign the two policies above.
- Enter the **exact reported** TNMS values from §2, including `People`, `uid=%u`, `memberOf`, and short Search Account DN.
- Apply settings once. Record whether the error occurs **at Save/Apply**, the TNMS Security Log record, and whether OpenLDAP saw a connection/bind/search.
- If no LDAP traffic occurs, do not infer which field is invalid; investigate client-side validation and TNMS component logs.

### Stage B: working baseline and one-variable tests

Candidate baseline (hypothesis, **not verified**):

| Field | Baseline |
|---|---|
| Search Account DN | `uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io` |
| User Search filter | `(objectClass=inetOrgPerson)` |
| User identifying attribute | `uid` |
| Group Search filter | `(objectClass=groupOfNames)` |
| Group Member attribute | `member` |
| Both search scopes | `One Level` for this flat tree |
| All other fields | As in §2, with isolated lab hostname/IP |

Test login as `tnmsadmin` and `tnmsoperator` and verify group policy mapping. If baseline fails, **stop and inspect logs** rather than assuming the baseline is valid.

| ID | Change exactly one field from working baseline | Question |
|---|---|---|
| T01 | Search Account DN → `ftndev_tnms_ldap_bind_svc` | Does TNMS require a complete DN? |
| T02 | User Search filter → `People` | Is it rejected as malformed? |
| T03 | User identifying attribute → `uid=%u` | Is `%u` supported/interpreted? |
| T04 | Group Search filter → `objectClass=groupOfNames` | Does TNMS normalize unparenthesized syntax? |
| T05 | Group Member attribute → `memberOf` | Which membership direction does TNMS read? |
| T06 | Both search scopes → `Subtree` | Any behavioral change with current flat tree? |
| T07 | Move test user into a nested OU; compare scopes | Does One Level miss nested entries? |
| T08 | Intentionally incorrect bind password | What LDAP bind failure is logged? |
| T09 | Enable `memberof` overlay, then retest T05 | Does reverse membership change outcome? |
| T10 | LDAPS/636 with lab CA and matching SAN | Separate TLS/trust errors from search errors |

Restore the verified baseline **after every test**. Do not change several parameters simultaneously. Use fresh test accounts when changing directory membership to avoid caching effects.

## 7. Experiment record template

Copy one block per attempt:

```text
Test ID:
TNMS version / OS:
OpenLDAP version / OS:
Timestamp + timezone:
Changed field (old -> new):
TNMS Save/Apply accepted? (Y/N):
TNMS login succeeded? (Y/N/not tested):
TNMS policy correct? (Y/N/not tested):
TNMS Security Log message:
OpenLDAP connection observed? (Y/N):
OpenLDAP bind DN + result code (redacted):
OpenLDAP search base/filter/scope + result code (redacted):
Conclusion (observed vs inferred):
Next single test:
```

## 8. Decision tree for the next AI

- **No LDAP connection at Save/Apply:** determine if TNMS validates locally, and check hostname, routing, firewall, server listener and detailed TNMS application logs.
- **Connection but bind fails:** full DN, password, account restrictions, TLS requirements.
- **Bind succeeds but search fails:** malformed filter, incorrect base/scope, ACLs, missing entries.
- **Search succeeds but TNMS rejects login:** username identification semantics, user credential bind, account type, authorization mapping.
- **Login succeeds without correct rights:** group `cn`, `member` vs `memberOf`, TNMS group names, security-domain policies.
- **LDAPS-only failure:** trusted CA, SAN matching hostname, TLS handshake, TNMS truststore.

## 9. What to request next

1. TNMS release/build and host OS.
2. OpenLDAP OS/version and configuration backend (`cn=config`?).
3. A screenshot/export of **current** TNMS LDAP settings after the last attempted change (secrets hidden).
4. Sanitized **TNMS Security Log** and **OpenLDAP server log** from the **same single attempt** with timezone.
5. Whether the failure is on applying settings or on login, or both.
6. Confirmation that the original service-account DN, group object class, and `member`/`memberOf` schema were validated by the directory administrator.

## 10. Documentation pointers

- OpenLDAP Ubuntu installation: https://ubuntu.com/server/docs/how-to/openldap/install-openldap/
- OpenLDAP `cn=config`: https://root.openldap.org/doc/admin27/slapdconf2.html
- OpenLDAP overlays: https://root.openldap.org/doc/admin27/overlays.html
- TNMS Administration Manual: §2.5.7.2 **LDAP Authentication**, §3.6 **Log Administration** (use the manual matching the installed release).

**Exit criterion:** a repeatable root cause demonstrated by (a) the exact failing setting or LDAP operation, (b) a single corrective change, and (c) successful TNMS LDAP authentication and correct policy assignment, with sanitized logs documenting each result.

## 11. Lab results, 22 Dec 2026 UTC

TNMS 9.1.1.385.0 on the lab VM. LDAP settings were entered in the desktop client (**Administration → System Preferences → Security Settings → LDAP Authentication Settings**). `auth.global.starbase.io` resolved on that VM to `127.0.0.1`, and TCP 389 there was forwarded to the lab OpenLDAP. Passwords are omitted.

### 11.1 Customer values, save rejected

The page was filled with the section 2 values, including Search Account DN `ftndev_tnms_ldap_bind_svc`, User Search filter `People`, and User identifying attribute `uid=%u`. Apply produced the customer popup: **LDAP Authentication Settings: The current LDAP settings are invalid. Check Security Log for details. (1 failed).**

OpenLDAP saw the attempt and did not search. The bind name was the short account string.

```
conn=1022 fd=12 ACCEPT from IP=172.20.0.1:38282 (IP=0.0.0.0:389)
conn=1022 op=0 do_bind: invalid dn (ftndev_tnms_ldap_bind_svc)
conn=1022 op=0 RESULT tag=97 err=34 text=invalid DN
conn=1022 fd=12 closed (connection lost)
```

Result **34** is invalid DN. `172.20.0.1` is the Docker host address of the forwarded connection from the TNMS VM.

### 11.2 Three fields changed together, save accepted

These three fields were changed in one edit. The other section 2 values were left as entered.

| Field | Changed to |
| --- | --- |
| Search Account DN | `uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io` |
| User Search filter | `(objectClass=inetOrgPerson)` |
| User identifying attribute | `uid` |

TNMS showed a green box. OpenLDAP then recorded a successful bind, a user search, and a group search. The same pair of searches repeated. One connection in the middle still sent the short name and failed again.

```
conn=1025 op=0 BIND dn="uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io" method=128
conn=1025 op=0 RESULT tag=97 err=0 text=
conn=1025 op=1 SRCH base="ou=People,dc=starbase,dc=io" scope=1 deref=3 filter="(objectClass=inetOrgPerson)"
conn=1025 op=1 SRCH attr=uid
conn=1025 op=1 SEARCH RESULT tag=101 err=4 nentries=1 text=

conn=1026 op=0 BIND dn="uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io" method=128
conn=1026 op=0 RESULT tag=97 err=0 text=
conn=1026 op=1 SRCH base="ou=groups,ou=ftndev,ou=environments,dc=starbase,dc=io" scope=1 deref=3 filter="(objectClass=groupOfNames)"
conn=1026 op=1 SRCH attr=cn
conn=1026 op=1 SEARCH RESULT tag=101 err=0 nentries=2 text=

conn=1027 op=0 do_bind: invalid dn (ftndev_tnms_ldap_bind_svc)
conn=1027 op=0 RESULT tag=97 err=34 text=invalid DN
conn=1027 fd=12 closed (connection lost)
```

Result **4** on the user search is size limit exceeded. Three `inetOrgPerson` entries match, and TNMS stopped after one. The group filter arrived already parenthesized, and the save check requested group `cn` only. It did not read `member` or `memberOf`.

Because the DN, the user filter, and the user attribute changed together, this save does not show which one of those three the green box required. Login as `tnmsadmin`, and whether `memberOf` maps that user to `fbn-tnms-admins`, is still untested.
