# Amazon-Style E-commerce VAPT Report

This project documents a legal, portfolio-safe VAPT assessment of an intentionally vulnerable e-commerce lab.

## Scope

- Target: OWASP Juice Shop running locally
- URL: http://localhost:3000
- Theme: Amazon-style e-commerce security assessment methodology
- Testing type: Authorized local lab testing only

## Deliverables

- `report/Amazon-Style-Ecommerce-VAPT-Report.md`
- `screenshots/` evidence folder
- `portfolio/project-card.md`
- `linkedin/linkedin-post.md`

## Screenshot Checklist

Take screenshots at these points:

1. `screenshots/01-docker-container-running.png` - Terminal showing `docker ps` with `amazon-style-juice-shop`.
2. `screenshots/02-juice-shop-homepage.png` - Browser open at `http://localhost:3000`.
3. `screenshots/03-robots-txt-discloses-ftp.png` - Browser or terminal showing `http://localhost:3000/robots.txt` with `Disallow: /ftp`.
4. `screenshots/04-ftp-directory-accessible.png` - Browser showing `http://localhost:3000/ftp/`.
5. `screenshots/05-response-headers-cors.png` - Terminal showing `curl -I http://localhost:3000` with `Access-Control-Allow-Origin: *`.
6. `screenshots/06-nikto-security-header-findings.png` - Terminal showing Nikto missing header findings.
7. `screenshots/07-nmap-local-service-scan.png` - Terminal showing `nmap -Pn -sV -p 3000 localhost`.
8. `screenshots/08-report-preview.png` - Final Markdown/PDF report preview.

## Ethics

This project does not test Amazon, AWS, or any third-party production asset. It uses a local lab to demonstrate e-commerce VAPT skills safely.
