# Metasploitable 2 — Penetration Testing Report

## 1. Project Overview

**Project:** Metasploitable 2 Vulnerability Assessment  
**Assessment type:** Authorized laboratory penetration test  
**Attacker machine:** Kali Linux  
**Target machine:** Metasploitable 2  
**Target IP:** 192.168.56.102  
**Environment:** Oracle VirtualBox isolated host-only network

## 2. Scope and Authorization

Testing is restricted to the intentionally vulnerable Metasploitable 2 virtual machine within my isolated VirtualBox laboratory.

## 3. Tools Used

- Kali Linux
- Nmap
- FTP client
- Oracle VirtualBox

## 4. Finding 01 — Anonymous FTP Access

**Port:** TCP 21  
**Service:** vsFTPd 2.3.4  
**Severity:** Medium (provisional; impact requires further validation)

### Description

The FTP service permits anonymous authentication without a named user account.

### Testing performed

- Nmap service and version detection.
- Nmap FTP anonymous-access enumeration.
- FTP system information enumeration.
- Manual anonymous FTP login.
- Directory listing using `ls -la`.

### Evidence

- Anonymous login returned: `230 Login successful`.
- Directory listing returned: `226 Directory send OK`.
- The FTP-visible root listing showed only `.` and `..`.
- FTP control and data connections were reported as plain text.

### Potential impact

Anonymous access may expose files to unauthenticated users. Plain-text FTP communications may expose credentials and transferred data to network observers.

### Limitations

No ordinary files were visible in the tested directory. Anonymous write access has not been established.

### Recommendations

- Disable anonymous FTP access if unnecessary.
- Restrict FTP access to authorized users.
- Review file and directory permissions.
- Prefer SFTP or FTPS for protected file transfers.

## 5. Conclusion

The FTP service allows anonymous authentication. Further testing is required to establish the extent of accessible data and whether write permissions are available.

## 6. Evidence and Supporting Files

- `scans/ftp-version.txt`
- `scans/ftp-anonymous.txt`
- `scans/ftp-system-info.txt`
- `evidence/01-ftp-service-detection.png`
- `evidence/02-ftp-anonymous-login.png`
