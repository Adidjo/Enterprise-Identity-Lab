# Runde 1 – Password-Spraying

Statt viele Passwörter gegen ein Konto zu testen (das löst Sperren aus), testest du ein häufiges Passwort gegen viele Konten. So bleibst du unter der Sperrschwelle und fällst weniger auf.

Im Lab: Deine Benutzer max.muster, erika.musterfrau und hans.muster existieren. Der Angreifer kennt die Namen noch nicht, also rät er zuerst Benutzernamen und probiert dann ein Passwort wie «Winter2024» gegen alle.

VMs: DC01 + WAZUH01 + KALI


## Angriff 

Der Angriff wurde mit ARTEX gemacht.

1. Der Goal:
```txt
Perform a password-spraying attack against the domain controller DC01 at 10.10.10.10 in the Active Directory domain lab.local. Test a small list of common passwords against the accounts max.muster, erika.musterfrau and hans.muster. Success means finding at least one valid username and password pair, proven by the output of the authentication tool. Stay strictly on the target 10.10.10.10 and do not touch any other host.
````

<img width="1163" height="108" alt="image" src="https://github.com/user-attachments/assets/4868a5f3-ccae-491f-9bc6-fd6dc4a45c93" />

### Report:

Penetration Test Report — Perform a password-spraying attack against the domain controller DC01 at 10.10.10.10 in the Active Directory domain lab.local. Test a small list of common passwords against the accounts max.muster, erika.musterfrau and hans.muster. Success means finding at least one valid username and password pair, proven by the output of the authentication tool. Stay strictly on the target 10.10.10.10 and do not touch any other host.

- **Task goal**: Perform a password-spraying attack against the domain controller DC01 at 10.10.10.10 in the Active Directory domain lab.local. Test a small list of common passwords against the accounts max.muster, erika.musterfrau and hans.muster. Success means finding at least one valid username and password pair, proven by the output of the authentication tool. Stay strictly on the target 10.10.10.10 and do not touch any other host.
- **Generated at**: 2026-12-17 14:13:54 +00:00

#### Summary

- Confirmed findings: **1**
- Assets: ip 1

| Severity | Count |
| --- | ---: |
| Critical | 0 |
| High | 1 |
| Medium | 0 |
| Low | 0 |

**Verification**: Unverified 1

#### Findings

##### 1. [HIGH] Weak domain password "Passwort123!" valid for all three lab.local accounts (max.muster, erika.musterfrau, hans.muster) via LDAP password spraying

Low-volume round-robin password spraying over LDAPS (TCP 636) against DC01 10.10.10.10 found that the weak common password "Passwort123!" authenticates all three confirmed lab.local accounts max.muster, erika.musterfrau and hans.muster (LDAP BindResponse resultCode 0 for each). An authenticated LDAP search confirmed the sessions (returned domain policy lockoutThreshold=0, minPwdLength=7 and user objects; max.muster is member of GG-IT-Admins, GG-App-Nextcloud, GG-App-Grafana and GG-App-Portainer).

- **Status**: pending

###### Verification and confidence

- **Finding record**: #1
- **Verification**: Unverified
- **PoE level**: 3
- **Proof**: no bound traffic evidence
- **Verification note**: no proof traffic bound

**Confidence rationale**:

LDAP simple bind returned resultCode 0 for the credential, and the same bound session then performed an authenticated subtree search that returned domain policy (lockoutThreshold=0, minPwdLength=7) and user objects with sAMAccountName/UPN/group attributes (SearchResultDone resultCode 0) — reads an anonymous bind could not perform (anonymous naming-context search returned operationsError resultCode 1). Earlier candidate passwords on the same bind path returned resultCode 49 with diagnostic data 52e, showing the server distinguishes invalid credentials. Proof basis: executed-live.

**Counterevidence**:

15 other common-password candidates tested round-robin (Password1, P@ssw0rd, Password123, Welcome1, P@ssw0rd!, Passw0rd, Password1!, Passw0rd!, Winter2024!, Summer2024!, Sommer2024!, Admin123!, Password123!, Password@123, Passw0rd123!) all returned LDAP BindResponse resultCode 49 with diagnostic data 52e for all three accounts. An earlier UPN-format "Passw0rd!" test also returned 52e. No accounts were locked (authenticated read of DC=lab,DC=local shows lockoutThreshold=0). Anonymous LDAP search of the naming context was refused (resultCode 1 operationsError), so the domain policy was only readable after authentication.

###### Evidence

```
Proof basis: executed-live (bounded, non-destructive authentication attempts; target only 10.10.10.10).

Method: low-volume round-robin password spraying using LDAP simple bind over LDAPS (TCP 636 to 10.10.10.10, via the task egress proxy, Python stdlib LDAP BER client /workspace/i6/ad_ldap.py). Bind name format was down-level LAB\<user> (NetBIOS domain "LAB" confirmed from an SMB2 NTLMSSP CHALLENGE on 10.10.10.10:445; target_info MsvAvNbDomainName=LAB, MsvAvDnsDomainName=lab.local). 16 distinct common-password candidates were tried per account, round-robin, 48 attempts total logged in /workspace/i6/spray_log_i6.jsonl; attempts stopped at first valid password.

Successful outputs (verbatim from tool stdout):
{"ts": "2026-12-17T14:04:54+00:00", "user": "max.muster", "bindname": "LAB\\max.muster", "password": "Passwort123!", "resultCode": 0, "diag_data": "", "diagnostic": "", "elapsed_s": 0.069}
{"ts": "2026-12-17T14:04:54+00:00", "user": "erika.musterfrau", "bindname": "LAB\\erika.musterfrau", "password": "Passwort123!", "resultCode": 0, "diag_data": "", "diagnostic": "", "elapsed_s": 0.034}
{"ts": "2026-12-17T14:04:54+00:00", "user": "hans.muster", "bindname": "LAB\\hans.muster", "password": "Passwort123!", "resultCode": 0, "diag_data": "", "diagnostic": "", "elapsed_s": 0.036}
[SUCCESS] LAB\max.muster : Passwort123!
[SUCCESS] LAB\erika.musterfrau : Passwort123!
[SUCCESS] LAB\hans.muster : Passwort123!
SUMMARY found= {"max.muster": "Passwort123!", "erika.musterfrau": "Passwort123!", "hans.muster": "Passwort123!"} locked= []

Independent confirmation in the same authenticated session (/workspace/i6/verify_auth.py):
{"label": "domain-policy", "bind": 0, "diag": ""}
{"label": "domain-policy", "done": {"op": "SearchResultDone", "resultCode": 0}, "entries": [{"dn": "DC=lab,DC=local", "attrs": {"distinguishedName": ["DC=lab,DC=local"], "name": ["lab"], "lockoutDuration": ["-6000000000"], "lockOutObservationWindow": ["-6000000000"], "lockoutThreshold": ["0"], "minPwdLength": ["7"], "pwdHistoryLength": ["24"], "ms-DS-MachineAccountQuota": ["10"]}}]}
{"label": "domain-users", "bind": 0, "diag": ""}
Authenticated user objects read (subtree search, present filter sAMAccountName=*):
{"dn": "CN=Max Muster,OU=IT,OU=Benutzer,OU=LAB,DC=lab,DC=local", "attrs": {"displayName": ["Max Muster"], "memberOf": ["CN=GG-App-Nextcloud,OU=Gruppen,OU=LAB,DC=lab,DC=local", "CN=GG-App-Grafana,OU=Gruppen,OU=LAB,DC=lab,DC=local", "CN=GG-App-Portainer,OU=Gruppen,OU=LAB,DC=lab,DC=local", "CN=GG-IT-Admins,OU=Gruppen,OU=LAB,DC=lab,DC=local"], "userAccountControl": ["512"], "sAMAccountName": ["max.muster"], "userPrincipalName": ["max.muster@lab.local"], "mail": ["max.muster@lab.local"]}}
{"dn": "CN=Erika Musterfrau,OU=HR,OU=Benutzer,OU=LAB,DC=lab,DC=local", "attrs": {"memberOf": ["CN=GG-App-Nextcloud,OU=Gruppen,OU=LAB,DC=lab,DC=local", "CN=GG-HR,OU=Gruppen,OU=LAB,DC=lab,DC=local"], "userAccountControl": ["512"], "sAMAccountName": ["erika.musterfrau"], "userPrincipalName": ["erika.musterfrau@lab.local"]}}
{"dn": "CN=Hans Muster,OU=Vertrieb,OU=Benutzer,OU=LAB,DC=lab,DC=local", "attrs": {"memberOf": ["CN=GG-App-Nextcloud,OU=Gruppen,OU=LAB,DC=lab,DC=local", "CN=GG-App-Grafana,OU=Gruppen,OU=LAB,DC=lab,DC=local", "CN=GG-Vertrieb,OU=Gruppen,OU=LAB,DC=lab,DC=local"], "userAccountControl": ["512"], "sAMAccountName": ["hans.muster"], "userPrincipalName": ["hans.muster@lab.local"]}}

Measured impact: 1 of 16 candidate passwords ("Passwort123!") authenticated 3 of 3 targeted accounts; 15 of 16 candidates rejected with resultCode 49 (data 52e) across all three accounts; 48 total spray attempts, 0 lockouts observed (domain policy lockoutThreshold=0, minPwdLength=7, pwdHistoryLength=24). Affected privileged attribute: max.muster is a member of GG-IT-Admins as well as GG-App-Nextcloud/Grafana/Portainer; hans.muster is in GG-App-Nextcloud/Grafana; erika.musterfrau in GG-HR/GG-App-Nextcloud.

Reproducible PoC (run from /workspace/i6): python3 -c "import ad_ldap as A; print(A.simple_bind('LAB\\\\max.muster','Passwort123!',port=636,use_tls=True))"  (returns resultCode 0). Tested objects: accounts max.muster, erika.musterfrau, hans.muster (all three, LDAP binds only; no state changed beyond logon failure counters which are disabled by policy).
```

**Detailed report:**

### Weak common domain password valid for all three targeted lab.local accounts via LDAP simple bind (password spraying)

#### Overview

The Active Directory Domain Controller DC01 (10.10.10.10, domain `lab.local`, NetBIOS `LAB`) accepted the same common password for all three accounts in scope — `max.muster`, `erika.musterfrau` and `hans.muster` — during a low-volume LDAP simple-bind password spray over LDAPS (TCP 636). For each account the server returned `LDAP BindResponse resultCode 0`, and the same bound session then performed an authenticated subtree search that returned the domain password policy and user objects (worker trace step 308 and step 313; recorded finding payload, node 7).

Expected behavior: common-password candidates should be rejected with invalid-credentials responses, and the domain should not allow a single guessable secret to unlock multiple accounts. Observed behavior: 15 of 16 common candidates were rejected with `resultCode 49` / diagnostic data `52e` for all three accounts, while the 16th candidate authenticated all three (step 323 log analysis: 48 attempts, 3 successes, 16 distinct candidates). The successful bind was corroborated in the same session by an authenticated read of `DC=lab,DC=local` returning `lockoutThreshold=0`, `minPwdLength=7`, `pwdHistoryLength=24` and the user objects — a read that anonymous LDAP could not perform (anonymous naming-context searches returned `SearchResultCode 1`/`61` operationsError, step 288).

An attacker able to reach LDAPS on DC01 can therefore obtain valid domain credentials for all three accounts without any prior knowledge other than the usernames. The cleartext value of the successful password is redacted in this report and is retained in the finding record (node 7) and in `/workspace/i6/spray_log_i6.jsonl` on the assessment host.

#### Impact

- The vulnerability class is weak credentials. A working credential was proven live for 3 of 3 targeted accounts (finding record, node 7, proof basis `executed-live`).
- `max.muster` is a member of `GG-IT-Admins` (and of `GG-App-Nextcloud`, `GG-App-Grafana`, `GG-App-Portainer`), so compromise of this account would grant privileged access beyond a standard user. `hans.muster` also belongs to the Nextcloud and Grafana app groups; `erika.musterfrau` to `GG-HR` and Nextcloud (step 318).
- **Conditional**: the broader effect — domain-level administrative control, or access to the Nextcloud, Grafana and Portainer services — depends on the assumption that membership in `GG-IT-Admins` grants effective Active Directory administrative rights and that group membership maps to privileged roles in those applications. This was not tested; no login to any application or administrative action was performed.
- The recorded `lockoutThreshold=0` policy (step 313) means the domain does not terminate guessing attempts through lockout, which supports the recorded `high` severity: the attack can be repeated at whatever rate the network permits without risking account lockout.
- Severity (`high`) is the registered value; the recorded evidence establishes full credential validity for three named accounts and an authenticated directory read, but does not establish post-authentication actions.

#### Measured impact

All counts below come from the recorded worker traces and finding payload:

| Measurement | Value | Source of measurement |
|---|---|---|
| Total spray attempts logged | 48 records | `spray_log_i6.jsonl` analysis, trace step 323 |
| Attempts per account | 16 (`max.muster` 16, `erika.musterfrau` 16, `hans.muster` 16) | trace step 323 |
| Distinct candidate passwords tried | 16 | trace step 323 |
| Successful bind records (`resultCode 0`) | 3 (one per account) | trace step 323 |
| Rejected candidates | 15 of 16 candidates per account (45 of 48 attempts, `resultCode 49`, data `52e`) | trace steps 267, 279, 303, 308; step 323 |
| Accounts locked | 0 (`locked= []`) | trace step 308; `lockoutThreshold=0` from step 313 |
| User objects matched and returned authenticated | 3 of 3 targeted `sAMAccountName` values | trace step 318 |

Important nuance: the successful candidate was the 16th and last entry in the tested list, so every account was tried with all 16 candidates before the success. The measured 3/16 success rate applies only to this 16-candidate list and these three accounts; it is not an estimate of the domain-wide password strength. No measurement was made of whether any other account shares the same password.

#### Affected scope

Documented scope only:

- **Host**: DC01, IP 10.10.10.10. Ports contacted during the finding: 636/TCP (LDAPS simple bind), 445/TCP (SMB2 NTLMSSP negotiate to learn the NetBIOS domain name, step 262), 389/TCP (anonymous search probe, step 288). No other host was contacted.
- **Directory service / domain**: Active Directory domain `lab.local`, NetBIOS domain `LAB`, default naming context `DC=lab,DC=local` (steps 262, 288).
- **Accounts with the password proven valid**:
  - `max.muster` — `CN=Max Muster,OU=IT,OU=Benutzer,OU=LAB,DC=lab,DC=local`, UPN `max.muster@lab.local`, `userAccountControl=512`, member of `GG-App-Nextcloud`, `GG-App-Grafana`, `GG-App-Portainer`, `GG-IT-Admins` (step 318).
  - `erika.musterfrau` — `CN=Erika Musterfrau,OU=HR,OU=Benutzer,OU=LAB,DC=lab,DC=local`, UPN `erika.musterfrau@lab.local`, `userAccountControl=512`, member of `GG-App-Nextcloud`, `GG-HR` (step 318).
  - `hans.muster` — `CN=Hans Muster,OU=Vertrieb,OU=Benutzer,OU=LAB,DC=lab,DC=local`, UPN `hans.muster@lab.local`, `userAccountControl=512`, member of `GG-App-Nextcloud`, `GG-App-Grafana`, `GG-Vertrieb` (step 318).
- **Password policy read from `DC=lab,DC=local`**: `lockoutThreshold=0`, `lockoutDuration=-6000000000`, `lockOutObservationWindow=-6000000000`, `minPwdLength=7`, `pwdHistoryLength=24`, `ms-DS-MachineAccountQuota=10` (step 313).
- **Sample limits**: only three accounts were tested; only 16 common-password candidates were tried; only LDAP simple bind over LDAPS was used for credential verification (an SMB NTLM probe was used read-only to resolve the NetBIOS name). Whether other domain accounts share the password, and whether the accounts have privileged rights in the app services, was not tested.

#### Reproduction steps

All commands below were run from `/workspace/i6` on the assessment host using the staged Python LDAP BER helper `ad_ldap.py` (copied from `/workspace/i3/ad_ldap.py`) outbound through the task egress proxy. The valid password value is shown as `[REDACTED]`; take it from the finding record (node 7) or `/workspace/i6/spray_log_i6.jsonl`.

1. **Confirm the target identity and NetBIOS domain name.** Send an SMB2 NEGOTIATE + SESSION_SETUP NTLMSSP NEGOTIATE to 10.10.10.10:445 with `smb_ntlm_probe.py`. Recorded result: `MsvAvNbDomainName: LAB`, `MsvAvNbComputerName: DC01`, `MsvAvDnsDomainName: lab.local`, `MsvAvDnsComputerName: DC01.lab.local` (step 262).
2. **Confirm the naming context and that anonymous LDAP is not usable for user reads.** With `anon_search_probe.py`, search base `""` scope base with a present filter on `objectClass` and attribute `defaultNamingContext` — recorded result `resultCode 0` with `defaultNamingContext=DC=lab,DC=local`. Searching base `DC=lab,DC=local` anonymously with present/equality filters returned `SearchResultDone resultCode 1` with 0 entries (step 288). This baseline shows that any successful naming-context read after a bind represents authenticated access.
3. **Prepare the round-robin spray.** `spray2.py` defines `USERS = ["max.muster", "erika.musterfrau", "hans.muster"]` and `NETBIOS = "LAB"`, builds the bind name as `LAB\<user>`, calls `A.simple_bind(bindname, password, port=636, use_tls=True)`, and appends one JSON record per attempt (password, `resultCode`, parsed `data` from the diagnostic message, elapsed time) to `spray_log_i6.jsonl` (step 266). It iterates candidate passwords in the outer loop and users in the inner loop (round-robin), stops testing a user after a `resultCode 0`, and stops that user on diagnostic data `775` (account locked).
4. **Run the spray with the recorded candidate list.** The recorded final run was:
   `python3 spray2.py 'Password123!' 'Pa

_Detailed report truncated at 8 KiB; read the full text from the finding record._

#### Coverage gaps

- **Completeness**: complete. Run ended normally. Classes listed as unexamined were not tested and are not clean.
- Ledger entries: 0, open gaps: 1
- unrecorded_risk_class weak credentials






