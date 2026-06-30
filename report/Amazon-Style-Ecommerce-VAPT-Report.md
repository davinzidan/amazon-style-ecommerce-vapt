# Amazon-Style E-commerce VAPT Report

## Executive Summary

This report documents an ethical vulnerability assessment and penetration testing exercise against a locally hosted intentionally vulnerable e-commerce application. The goal is to demonstrate practical VAPT methodology for an Amazon-style shopping platform without testing any real Amazon, AWS, seller, payment, or customer systems.

## Authorization and Scope

| Item | Details |
| --- | --- |
| Target | OWASP Juice Shop local lab |
| Target URL | `http://localhost:3000` |
| Environment | Local Docker container on macOS |
| Testing Window | June 30, 2026 |
| Tester | Ahammed Zidan M |
| Out of Scope | Amazon.com, AWS production services, third-party domains, real customer data, real payment flows |

## Methodology

- Reconnaissance and application mapping
- Port and service enumeration against local target only
- Web application testing aligned to OWASP Top 10
- Manual validation of findings
- Evidence collection through screenshots
- Risk rating and remediation guidance

## Tools Used

| Tool | Purpose |
| --- | --- |
| Docker | Local lab hosting |
| Browser DevTools | Request and response inspection |
| Burp Suite Community | Proxy-based web testing |
| Nmap | Local service enumeration |
| Nikto | Web server checks |
| curl | Header and response validation |

## Findings Summary

| ID | Finding | Severity | Status |
| --- | --- | --- | --- |
| F-01 | Sensitive path disclosed through `robots.txt` | Medium | Confirmed |
| F-02 | Publicly reachable `/ftp/` directory | Medium | Confirmed |
| F-03 | Permissive CORS policy | Low | Confirmed |
| F-04 | Missing modern browser security headers | Low | Confirmed |
| F-05 | Scanner-induced application instability | Informational | Observed |

## Finding Details

### F-01: Sensitive Path Disclosed Through `robots.txt`

**Severity:** Medium

**Affected Asset:** `http://localhost:3000`

**Description:** The application exposes a `robots.txt` file that disallows `/ftp`. While `robots.txt` is intended for crawler guidance, disallowed entries can reveal sensitive or interesting paths to attackers.

**Evidence:**

```text
User-agent: *
Disallow: /ftp
```

Suggested screenshot: `screenshots/03-robots-txt-discloses-ftp.png`

**Impact:** Attackers can use disclosed paths to focus manual testing and discovery efforts on areas that may contain sensitive files or unintended directory listings.

**Recommendation:** Do not rely on `robots.txt` to hide sensitive paths. Remove sensitive entries from public crawler files and enforce proper server-side authorization.

### F-02: Publicly Reachable `/ftp/` Directory

**Severity:** Medium

**Affected Asset:** `http://localhost:3000/ftp/`

**Description:** The path disclosed by `robots.txt` is reachable and returns `HTTP/1.1 200 OK`, indicating that the resource is publicly accessible in the lab environment.

**Evidence:**

```text
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
```

Suggested screenshot: `screenshots/04-ftp-directory-accessible.png`

**Impact:** Publicly exposed file areas may leak documents, backups, configuration files, or other internal information.

**Recommendation:** Disable public directory exposure and require authentication/authorization for any file storage or download area.

### F-03: Permissive CORS Policy

**Severity:** Low

**Affected Asset:** `http://localhost:3000`

**Description:** The application responds with `Access-Control-Allow-Origin: *`, allowing browser-based cross-origin reads where other CORS conditions permit.

**Evidence:**

```text
Access-Control-Allow-Origin: *
```

Suggested screenshot: `screenshots/05-response-headers-cors.png`

**Impact:** A permissive CORS policy can increase risk when sensitive API responses are exposed or when authentication/session behavior is misconfigured.

**Recommendation:** Restrict CORS to trusted origins only and review cross-origin access requirements per endpoint.

### F-04: Missing Modern Browser Security Headers

**Severity:** Low

**Affected Asset:** `http://localhost:3000`

**Description:** Nikto reported missing headers such as `Strict-Transport-Security`, `Permissions-Policy`, `Referrer-Policy`, and `Content-Security-Policy`.

**Evidence:** Nikto reported missing browser security headers during the local scan.

Suggested screenshot: `screenshots/06-nikto-security-header-findings.png`

**Impact:** Missing headers can weaken browser-side protections against clickjacking variants, information leakage, mixed-content risks, and client-side injection impact.

**Recommendation:** Implement a hardened header baseline appropriate for the deployment context, including CSP, Referrer-Policy, Permissions-Policy, and HSTS where HTTPS is used.

### F-05: Scanner-Induced Application Instability

**Severity:** Informational

**Affected Asset:** Local Docker lab container

**Description:** During Nikto testing, the Juice Shop container exited with status `133`. This reinforces that automated scanners can be disruptive and should be rate-limited and scoped carefully, even in test environments.

**Evidence:**

```text
amazon-style-juice-shop Exited (133)
```

Suggested screenshot: `screenshots/07-container-exited-after-scan.png`

**Impact:** Aggressive scanning can reduce availability, interfere with test results, or cause noisy operational impact.

**Recommendation:** Use controlled scan windows, rate limits, monitoring, and explicit authorization before running scanners against any non-lab environment.

## Conclusion

This assessment is intended as a portfolio-safe demonstration of e-commerce VAPT methodology. It avoids unauthorized testing and focuses on reproducible findings in a controlled lab.

## Appendix: Commands Used

```bash
docker run -d --name amazon-style-juice-shop -p 3000:3000 bkimminich/juice-shop
curl -I http://localhost:3000
nmap -Pn -sV -p 3000 localhost
nikto -h http://localhost:3000 -nointeractive
curl -s http://localhost:3000/robots.txt
curl -s -I http://localhost:3000/ftp/
```
