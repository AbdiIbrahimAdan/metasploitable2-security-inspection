# Finding 02 — Outdated SSH Service and Legacy Cryptographic Algorithms

**Target:** 192.168.56.102  
**Port:** TCP 22  
**Service:** OpenSSH 4.7p1 Debian 8ubuntu1  
**Severity:** Medium (provisional)

## Description

The SSH service exposes an outdated OpenSSH version and supports several legacy cryptographic algorithms.

Enumeration identified weak or deprecated algorithm options, including:

- diffie-hellman-group1-sha1
- diffie-hellman-group14-sha1
- ssh-dss
- arcfour
- 3des-cbc
- blowfish-cbc
- hmac-md5
- hmac-sha1

The server also advertises password and public-key authentication.

## Testing Methodology

The following Nmap tests were performed:

1. SSH service and version detection.
2. SSH cryptographic algorithm enumeration.
3. SSH host-key enumeration.
4. SSH authentication-method enumeration.

## Evidence

**Service detection:**
OpenSSH 4.7p1 Debian 8ubuntu1.

**Cryptographic configuration:**
Legacy key-exchange, encryption and MAC algorithms were identified.

**Host keys:**
- DSA: 1024 bits.
- RSA: 2048 bits.

**Authentication:**
- Public-key authentication supported.
- Password authentication supported.

## Potential Impact

Legacy cryptographic algorithms may weaken SSH connection security and expose communications to cryptographic attacks under certain conditions.

Outdated SSH software may also contain known security vulnerabilities.

Password authentication may increase exposure to password-based attacks if weak credentials or inadequate access controls are present.

## Recommendations

1. Upgrade OpenSSH to a currently supported version.
2. Disable obsolete key-exchange algorithms, including group1-sha1.
3. Disable weak ciphers such as arcfour and legacy CBC options.
4. Disable obsolete DSA host keys and review RSA signature compatibility.
5. Prefer modern cryptographic algorithms.
6. Enforce strong authentication policies.
7. Consider disabling password authentication where operationally appropriate and using securely managed SSH keys.
8. Restrict SSH access to trusted networks and monitor authentication attempts.

## Testing Limitations

No password guessing, brute-force testing or exploitation was performed.

The version banner does not independently establish that a specific software vulnerability is exploitable.

## Conclusion

The SSH service exposes an outdated software version and supports legacy cryptographic algorithms. Updating the SSH implementation and hardening its configuration are recommended.
