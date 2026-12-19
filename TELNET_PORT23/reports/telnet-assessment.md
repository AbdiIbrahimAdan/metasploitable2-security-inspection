# Finding 03 — Unencrypted Telnet Service

**Target:** 192.168.56.102  
**Port:** TCP 23  
**Service:** Linux telnetd  
**Severity:** High (provisional, based on exposure and lack of encryption)

## Description

The target system exposes a Telnet service on TCP port 23.

Nmap enumeration identified the service as Linux telnetd. The Nmap telnet-encryption script reported that the server does not support encryption.

Telnet transmits session information without the encryption protections provided by modern remote administration protocols such as SSH.

## Testing Methodology

The following tests were performed:

1. Nmap service and version detection.
2. Telnet encryption enumeration.
3. Telnet banner detection.

## Evidence

**Service detection:**

`23/tcp open telnet Linux telnetd`

**Encryption enumeration:**

`Telnet server does not support encryption`

**Banner detection:**

The service returned Telnet protocol negotiation bytes.

## Potential Impact

Unencrypted Telnet communications may expose usernames, passwords, commands and other transmitted information to network observers.

An attacker with access to the relevant network traffic may be able to intercept sensitive session information.

## Recommendations

1. Disable Telnet if it is not required.
2. Replace Telnet with SSH for remote system administration.
3. Restrict remote administration services to trusted networks.
4. Monitor remote access activity.
5. Apply network segmentation and access-control policies.

## Testing Limitations

No credentials were guessed or attempted.

No successful Telnet login was performed.

The encryption finding is based on the Nmap enumeration result.

## Conclusion

The assessment confirmed that TCP port 23 exposes a Telnet service that does not support encryption. Replacing Telnet with SSH is strongly recommended.
