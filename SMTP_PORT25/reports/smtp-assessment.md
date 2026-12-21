# Finding 04 — SMTP Service Information Disclosure and Configuration Assessment

**Target:** 192.168.56.102  
**Port:** TCP 25  
**Service:** Postfix SMTP  
**Severity:** Informational

## Description

The target system exposes an SMTP service on TCP port 25.

Nmap service detection identified the service as Postfix SMTP and disclosed the hostname `metasploitable.localdomain`.

SMTP capability enumeration identified several advertised features, including VRFY, ETRN and STARTTLS.

An SMTP open-relay assessment did not identify an open relay.

## Testing Methodology

The following tests were performed:

1. SMTP service and version detection.
2. SMTP command and capability enumeration.
3. SMTP NTLM information enumeration.
4. SMTP open-relay testing.

## Evidence

**Service detection:**

`25/tcp open smtp Postfix smtpd`

**Hostname disclosure:**

`metasploitable.localdomain`

**Advertised capabilities:**

PIPELINING, SIZE, VRFY, ETRN, STARTTLS, ENHANCEDSTATUSCODES, 8BITMIME and DSN.

**Open-relay test:**

`Server doesn't seem to be an open relay, all tests failed`

## Security Observations

1. The SMTP service exposes its hostname.
2. VRFY is advertised and may provide information about valid mail accounts depending on server configuration.
3. STARTTLS is advertised, but TLS enforcement and certificate configuration have not yet been validated.
4. No open relay was identified by the Nmap test.

## Potential Impact

If VRFY provides detailed account information, it could assist an attacker in identifying valid email accounts.

Insufficiently configured SMTP encryption could expose email communications or authentication information in transit.

These potential weaknesses require further validation.

## Recommendations

1. Restrict SMTP access to authorised networks where appropriate.
2. Disable or restrict VRFY if account enumeration is not required.
3. Configure and validate TLS securely.
4. Require encryption for relevant mail-submission and authentication workflows.
5. Maintain and update the Postfix software.
6. Monitor SMTP connections and suspicious mail activity.

## Testing Limitations

No real emails were sent.

No open relay was confirmed.

The NTLM information script returned no useful information.

STARTTLS support was observed, but TLS enforcement was not tested.

## Conclusion

The SMTP service is exposed and provides useful server capability information. 
The Nmap open-relay test did not identify an open relay. Further review of VRFY responses and TLS configuration is recommended.


