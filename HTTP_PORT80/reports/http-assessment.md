# Finding 06 — Outdated Web Server and Potential Information Disclosure

**Target:** 192.168.56.102  
**Port:** TCP 80  
**Service:** Apache HTTP Server 2.2.8 (Ubuntu)  
**Additional technology:** PHP 5.2.4  
**Severity:** Medium (provisional)

## Description

The target exposes an HTTP service running Apache 2.2.8 on Ubuntu.

HTTP response headers disclose the PHP version as 5.2.4-2ubuntu5.10. The server also advertises DAV/2 functionality.

Nmap HTTP enumeration identified several potentially interesting paths, including:

- /tikiwiki/
- /test/
- /phpinfo.php
- /phpMyAdmin/
- /doc/
- /icons/
- /index/

The Nmap HTTP methods script identified GET, HEAD, POST and OPTIONS.

## Testing Methodology

1. HTTP service and version detection.
2. HTTP method enumeration.
3. HTTP response-header inspection.
4. Web directory and application enumeration.

## Evidence

**Apache identification:**

Apache httpd 2.2.8 (Ubuntu) DAV/2.

**PHP identification:**

PHP/5.2.4-2ubuntu5.10.

**HTTP methods:**

GET, HEAD, POST and OPTIONS.

**Discovered paths:**

/phpinfo.php, /phpMyAdmin/, /tikiwiki/, /test/, /doc/, /icons/ and /index/.

## Potential Impact

Outdated server software may contain known security vulnerabilities.

Accessible PHP information pages could expose sensitive server configuration information.

Unnecessary directory listings could reveal application files and directory structure.

Exposed database administration interfaces may increase the attack surface if not properly restricted.

## Recommendations

1. Upgrade Apache and PHP to supported versions.
2. Remove unnecessary test and diagnostic files.
3. Disable public access to PHP information pages.
4. Disable directory listing where it is unnecessary.
5. Restrict database administration interfaces to authorised administrators.
6. Review WebDAV configuration and disable it if unnecessary.
7. Apply appropriate access controls and security monitoring.

## Testing Limitations

Directory discovery results have not yet been individually validated.

No web application exploitation was performed.

The presence of old software versions does not independently establish exploitability.

## Conclusion

The web server exposes outdated software version information and several potentially sensitive application paths.
Further validation is necessary to determine whether these paths disclose sensitive information or expose exploitable application functionality.
