# Nessus Vulnerability Scan Report 

## Scan Target:
`127.0.0.1` (Localhost)

## Tool Used:
Tenable Nessus Essentials

## Vulnerabilities Identified (Summary)

### 1. SSL Certificate Cannot Be Trusted
- **Severity**: Medium
- **Description**: The SSL certificate is not signed by a trusted Certificate Authority.
- **Fix**: Replace with a trusted certificate.

### 2. SSL Self-Signed Certificate
- **Severity**: Medium
- **Description**: Self-signed certificates do not provide assurance of authenticity.
- **Fix**: Use a certificate from a trusted CA.

### 3. SMB Signing Not Required
- **Severity**: Medium
- **Description**: SMB communication is not protected from tampering.
- **Fix**: Enable SMB signing in the system settings.

### 4. SSL Certificate Expiry
- **Severity**: Medium
- **Description**: The certificate has expired or is near expiry.
- **Fix**: Renew or replace the expired certificate.

---

## Recommendations:
- Replace all self-signed/expired certificates.
- Enforce SMB signing.
- Review cipher suites and TLS settings.
- Regularly scan and patch vulnerable services.