# Amazon-Style E-commerce VAPT Report

This project documents a legal, portfolio-safe VAPT assessment of an intentionally vulnerable e-commerce lab.

![OWASP Juice Shop Homepage](screenshots/02-juice-shop-homepage.png)

## Scope

- Target: OWASP Juice Shop running locally
- URL: http://localhost:3000
- Theme: Amazon-style e-commerce security assessment methodology
- Testing type: Authorized local lab testing only

## Key Findings

| ID | Finding | Severity | Evidence |
| --- | --- | --- | --- |
| F-01 | Sensitive path disclosed through `robots.txt` | Medium | `screenshots/03-robots-txt-discloses-ftp.png` |
| F-02 | Publicly reachable `/ftp/` directory | Medium | `screenshots/04-ftp-directory-accessible.png` |
| F-03 | Permissive CORS policy | Low | `screenshots/05-response-headers-cors.png` |
| F-04 | Missing modern browser security headers | Low | `screenshots/06-nikto-security-header-findings.png` |

## Evidence Preview

| Evidence | Screenshot |
| --- | --- |
| Local Docker lab running | ![Docker container running](screenshots/01-docker-container-running.png) |
| `robots.txt` discloses `/ftp` | ![robots.txt finding](screenshots/03-robots-txt-discloses-ftp.png) |
| `/ftp/` directory listing exposed | ![FTP directory listing](screenshots/04-ftp-directory-accessible.png) |
| Response headers and permissive CORS | ![Response headers](screenshots/05-response-headers-cors.png) |
| Nikto security header findings | ![Nikto findings](screenshots/06-nikto-security-header-findings.png) |
| Nmap local service scan | ![Nmap scan](screenshots/07-nmap-local-service-scan.png) |

## Deliverables

- `report/Amazon-Style-Ecommerce-VAPT-Report.md`
- `screenshots/` evidence folder
- `portfolio/project-card.md`
- `linkedin/linkedin-post.md`

## Reproduction Commands

```bash
docker run -d --name amazon-style-juice-shop -p 3000:3000 bkimminich/juice-shop
curl -I http://localhost:3000
curl -s http://localhost:3000/robots.txt
curl -s -I http://localhost:3000/ftp/
nmap -Pn -sV -p 3000 localhost
nikto -h http://localhost:3000 -nointeractive
```

## Ethics

This project does not test Amazon, AWS, or any third-party production asset. It uses a local lab to demonstrate e-commerce VAPT skills safely.
