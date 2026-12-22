# SMB Security Assessment – Metasploitable 2

## Assessment scope
- Target: Metasploitable 2
- Target IP: `192.168.56.102`
- Tester: Kali Linux
- Ports assessed: TCP 139 and 445
- Tools: Nmap and its SMB enumeration scripts

## Findings

1. **SMB service exposure:** TCP ports 139 and 445 are open.
2. **Legacy protocol:** SMBv1 (NT LM 0.12) is supported.
3. **Guest access:** Guest authentication is supported.
4. **SMB signing:** Message signing is disabled.
5. **Share permissions:** Nmap reports anonymous READ/WRITE access to the `tmp` and `IPC$` shares.
6. **Samba version:** Enumeration identifies Samba 3.0.20-Debian.

## Security impact

The combination of legacy SMB support, guest access, disabled message signing, and reported anonymous write permissions creates a potentially significant security exposure.

## Recommendations

- Disable SMBv1 and use SMB2 or SMB3.
- Disable unnecessary guest access.
- Restrict share permissions using least privilege.
- Require SMB signing where appropriate.
- Upgrade outdated Samba installations.
- Restrict SMB access to trusted network segments.

## Assessment status

Initial reconnaissance and enumeration completed. Read-only share verification is pending. No exploitation or modification of target files was performed.
