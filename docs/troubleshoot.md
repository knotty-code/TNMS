# Starbase TNMS ↔ OpenLDAP Troubleshooting Lab

## Purpose and handoff to another AI

You are assisting with a **synthetic, isolated** integration lab consisting of one TNMS server and one OpenLDAP server. Your task is to configure a directory that resembles the reported customer-side settings, establish a working TNMS LDAP authentication baseline, then change **one setting at a time** to reproduce an error: **“The current LDAP settings are invalid. Check Security Log for details. (1 failed)”**. Do not assume any hypothesized cause is proven. Request the OS, TNMS version, and actual log output before suggesting platform-specific remediation beyond this baseline.

**Privacy:** `starbase` is a fictional replacement name. All domains, DNs, usernames, group names, passwords, and addresses in this README are **lab examples**, not production credentials or verified directory objects. Do not contact a real external LDAP hostname. Use an isolated DNS name or lab IP. Never send passwords, unredacted logs, or private directory exports to an AI.

## Reported TNMS settings to reproduce

| TNMS field | Reported-style value | Lab note |
|---|---|---|
| Hostname | `auth.global.starbase.io` | **Placeholder only**: point to lab server via isolated DNS, or substitute lab IP |
| Port | `389` | LDAP; no SSL selected in original scenario |
| SSL indicator | unchecked | Only in isolated test network; use TLS for real deployments |
| Search Account DN | `ftndev_tnms_ldap_bind_svc` | Possibly not a full DN |
| User Search base | `ou=People,dc=starbase,dc=io` | Recreate exactly |
| User Search filter | `People` | Suspected malformed filter |
| User Search scope | `One Level` | Test against direct and nested entries |
| User identifying attribute | `uid=%u` | Test against `uid`; TNMS version behavior not established |
| Group Search base | `ou=groups,ou=ftndev,ou=environments,dc=starbase,dc=io` | Recreate exactly |
| Group Search filter | `objectClass=groupOfNames` | Test with parentheses as well |
| Group Search scope | `One Level` | Groups are direct children in this lab |
| Group identifying attribute | `cn` | Expected for sample groups |
| Group Member attribute | `memberOf` | Compare with `member` on group entries |

Reported-style group names: `fbn-tnms-admins`, `fbn-tnms-operator`. These are retained as **synthetic test identifiers**; rename them if further de-identification is desired.

## Lab directory tree

```text
dc=starbase,dc=io
├── ou=People
│   ├── uid=ftndev_tnms_ldap_bind_svc
│   ├── uid=tnmsadmin
│   └── uid=tnmsoperator
└── ou=environments
    └── ou=ftndev
        └── ou=groups
            ├── cn=fbn-tnms-admins
            └── cn=fbn-tnms-operator
```

## 1. OpenLDAP installation (Ubuntu/Debian example)

If already installed, inspect the existing configuration first. **Reconfiguring `slapd` can replace existing database data.**

```bash
sudo apt update
sudo apt install slapd ldap-utils
sudo dpkg-reconfigure slapd
```

For a **new disposable lab**, choose domain `starbase.io` (suffix `dc=starbase,dc=io`), organization `TNMS LDAP Lab`, and set an admin password. Confirm the administrator bind DN, usually `cn=admin,dc=starbase,dc=io`. On other Linux distributions, package and setup steps differ. Use the `cn=config` interface for live OpenLDAP changes; do not hand-edit `slapd.d` files.

## 2. Seed test entries

Save the following as `tnms-lab.ldif`. This deliberately contains no user passwords.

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
cn: TNMS LDAP Bind Service
sn: Service
uid: ftndev_tnms_ldap_bind_svc

dn: uid=tnmsadmin,ou=People,dc=starbase,dc=io
objectClass: inetOrgPerson
cn: TNMS Administrator
sn: Administrator
uid: tnmsadmin

dn: uid=tnmsoperator,ou=People,dc=starbase,dc=io
objectClass: inetOrgPerson
cn: TNMS Operator
sn: Operator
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

Import on the lab host:

```bash
ldapadd -x -H ldap://localhost:389 -D 'cn=admin,dc=starbase,dc=io' -W -f tnms-lab.ldif
```

Assign distinct lab passwords interactively, repeating for all three users:

```bash
ldappasswd -x -H ldap://localhost:389 -D 'cn=admin,dc=starbase,dc=io' -W -S 'uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io'
ldappasswd -x -H ldap://localhost:389 -D 'cn=admin,dc=starbase,dc=io' -W -S 'uid=tnmsadmin,ou=People,dc=starbase,dc=io'
ldappasswd -x -H ldap://localhost:389 -D 'cn=admin,dc=starbase,dc=io' -W -S 'uid=tnmsoperator,ou=People,dc=starbase,dc=io'
```

**ACL check:** the bind service account must have sufficient read/search access to user `uid` and object class, group `cn`, `objectClass`, and `member`. OpenLDAP defaults may vary. Avoid broad anonymous access in production.

## 3. Validate LDAP independently of TNMS

```bash
# Bind as service account
ldapwhoami -x -H ldap://localhost:389 -D 'uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io' -W

# Search for a test user as the service account
ldapsearch -x -H ldap://localhost:389 -D 'uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io' -W -b 'ou=People,dc=starbase,dc=io' -s one '(uid=tnmsadmin)' dn uid objectClass

# Search groups and membership
ldapsearch -x -H ldap://localhost:389 -D 'uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io' -W -b 'ou=groups,ou=ftndev,ou=environments,dc=starbase,dc=io' -s one '(objectClass=groupOfNames)' dn cn member
```

Expected: successful bind, user entry returned, two group entries with `member` DN values. Note: `memberOf` is a reverse attribute typically supplied by an OpenLDAP overlay, not the standard member list stored in a `groupOfNames` entry. Do **not** enable the overlay until the baseline `member` test is complete.

## 4. Recommended TNMS baseline

Configure TNMS to point to the **lab** OpenLDAP address, not a real external server:

| TNMS field | Baseline test value |
|---|---|
| Hostname | lab LDAP DNS name/IP |
| Port / SSL | `389` / unchecked, isolated network only |
| Search Account DN | `uid=ftndev_tnms_ldap_bind_svc,ou=People,dc=starbase,dc=io` |
| Password | service account's lab password |
| User Search base | `ou=People,dc=starbase,dc=io` |
| User Search filter | `(objectClass=inetOrgPerson)` |
| User Search scope | `One Level` |
| User identifying attribute | `uid` |
| Group Search base | `ou=groups,ou=ftndev,ou=environments,dc=starbase,dc=io` |
| Group Search filter | `(objectClass=groupOfNames)` |
| Group Search scope | `One Level` |
| Group identifying attribute | `cn` |
| Group Member attribute | `member` |

In **Administration > User Group Management**, create `fbn-tnms-admins` and `fbn-tnms-operator`, and assign appropriate test security policies. The TNMS Administration Manual says LDAP group names must match configured TNMS groups and authorized users must belong to an appropriate TNMS UserClass group. Verify exact mapping behavior on the installed TNMS release; a successful LDAP bind does not guarantee TNMS authorization.

## 5. Collect evidence from both servers

**TNMS:** Reproduce the error and record exact time/time zone. Inspect **Administration > Security Log**. For a file export, use **Administration > Log List > Export**, select the Security Log and a time filter around the attempt, and export. Also inspect **Administration > System > Event Log** if the Security Log lacks details. Redact secrets and personally identifying data.

**OpenLDAP (Ubuntu example):** To enable operation statistics, save `ldap-logging.ldif`:

```ldif
dn: cn=config
changetype: modify
replace: olcLogLevel
olcLogLevel: stats
```

Apply and monitor:

```bash
sudo ldapmodify -Y EXTERNAL -H ldapi:/// -f ldap-logging.ldif
sudo journalctl -u slapd -f
```

Depending on syslog configuration, messages may be in syslog instead of the systemd journal. Record bind/search requests and LDAP result codes, not just the TNMS pop-up. Keep logging scope appropriate for the lab.

## 6. Controlled test matrix

Run baseline first, then restore it after **each** test. Record whether TNMS accepts the settings, whether `tnmsadmin` can log in, whether its TNMS permissions are correct, and matching TNMS/OpenLDAP log entries.

| Test | Single change from baseline | Question |
|---|---|---|
| A | Search Account DN = `ftndev_tnms_ldap_bind_svc` | Does TNMS require full DN? |
| B | User Search filter = `People` | Is the filter rejected as invalid? |
| C | User identifying attribute = `uid=%u` | Does this TNMS version support interpolation here? |
| D | Group Member attribute = `memberOf` | Is TNMS reading group-side `member` or user-side reverse membership? |
| E | Change user/group scope to `Subtree` | Does nesting change results? |
| F | Group filter with/without parentheses | Does TNMS normalize filter syntax? |
| G | Change password to known incorrect lab password | What bind error is reported? |
| H | Use LDAPS 636 with valid lab CA/certificate | Can TLS be isolated from schema/search errors? |

For an additional nested-OU scope test, create a user or group under an extra child OU and compare `One Level` with `Subtree`. The current flat sample will not show a difference.

## 7. Interpretation and next steps

- **No connection on OpenLDAP:** check TNMS host, DNS, TCP/389, routing, firewall, and listener.
- **Bind failed:** verify full service account DN, password, and LDAP bind requirements.
- **Bind succeeds but search fails:** check base DN, filter syntax, scope, and ACLs.
- **Search succeeds but login fails:** check username lookup syntax, user password bind behavior, and TNMS user/group mapping.
- **Login succeeds but permissions fail:** check group object class, `member` vs `memberOf`, TNMS group names, and assigned policies.
- **Only LDAPS fails:** inspect CA truststore and server certificate SAN. TNMS documentation requires a trusted certificate and matching SAN for SSL/TLS.

After establishing the isolated baseline, secure the integration with TLS, least-privilege bind account ACLs, and non-demo credentials. Never enable unencrypted simple binds across an untrusted network.

## References for the next AI

- Ubuntu OpenLDAP installation: https://ubuntu.com/server/docs/how-to/openldap/install-openldap/
- OpenLDAP dynamic configuration: https://root.openldap.org/doc/admin27/slapdconf2.html
- OpenLDAP overlays: https://root.openldap.org/doc/admin27/overlays.html
- Nokia TNMS Administration Manual: sections **2.5.7.2 LDAP Authentication** and **3.6 Log Administration** (obtain from your authorized TNMS documentation library; version-specific behavior may differ).

## Information to request before making version-specific changes

1. OpenLDAP server OS/version and whether `slapd` uses `cn=config`.
2. TNMS server OS and TNMS release/build.
3. Network path and whether DNS points to the isolated lab host.
4. Sanitized TNMS Security Log and OpenLDAP bind/search log entries for the same timestamp.
5. Whether the failure occurs on **saving LDAP settings**, **user login**, or **group authorization**.
