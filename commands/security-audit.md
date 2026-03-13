# Security Audit

Comprehensive cybersecurity audit for the project:

1. Run threat modeling analysis using STRIDE methodology

2. Scan for vulnerabilities:

**OWASP Top 10:**
- A01: Broken Access Control — check authorization on all endpoints
- A02: Cryptographic Failures — verify strong algorithms, no MD5/SHA1
- A03: Injection — SQL, NoSQL, OS command, LDAP injection vectors
- A04: Insecure Design — threat modeling gaps, missing abuse cases
- A05: Security Misconfiguration — default credentials, verbose errors
- A06: Vulnerable Components — dependency scanning with `npm audit` / `pip audit`
- A07: Authentication Failures — credential stuffing, session management
- A08: Data Integrity Failures — supply chain verification, signed updates
- A09: Logging & Monitoring — audit log coverage, alerting gaps
- A10: SSRF — outbound connection validation, URL allowlisting

3. Check infrastructure security:
- Secrets management (no hardcoded credentials)
- TLS configuration
- CORS policy
- Rate limiting
- Security headers (CSP, HSTS, X-Frame-Options)
- Container security (if applicable)

4. Dependency audit:
- Run `npm audit` or equivalent
- Check for known CVEs
- Verify package integrity
- Review transitive dependencies

5. Generate Security Assessment Report with:
- Executive summary with overall risk level
- Findings sorted by severity (CRITICAL → LOW)
- Specific remediation steps for each finding
- Architecture recommendations
- Compliance notes (SOC 2, ISO 27001 mapping if relevant)

6. Use the `cybersecurity-analyst` agent for detailed analysis

Report format: Use CVSS-like severity ratings (CRITICAL/HIGH/MEDIUM/LOW) for each finding.
