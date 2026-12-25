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
## Additional verification – Anonymous SMB access

### Test performed
Connected to the SMB service using the anonymous session option:

`smbclient -L //$TARGET -N`

### Results
- Anonymous login successful.
- Available shares discovered: `print$`, `tmp`, `opt`, `IPC$`, and `ADMIN$`.
- Successfully connected to the `tmp` share without credentials.
- Successfully listed directory contents.
- Confirmed the remote working directory as `\\192.168.56.102\tmp\`.

### Security significance
Unauthenticated users can enumerate SMB shares and browse the `tmp` directory. This creates an information-disclosure risk and may expose temporary files or runtime information.

Nmap additionally reported anonymous READ/WRITE permissions for `tmp`; write access has not yet been independently verified.

### Verification status
Anonymous share access: CONFIRMED.

Anonymous directory listing: CONFIRMED.

Anonymous write access: REPORTED BY NMAP; NOT INDEPENDENTLY VERIFIED.

No files were uploaded, modified, or deleted.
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
