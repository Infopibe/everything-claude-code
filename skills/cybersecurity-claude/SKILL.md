---
name: cybersecurity-claude
description: Comprehensive cybersecurity analysis and hardening for Claude Code projects. Use when performing threat modeling, vulnerability assessment, penetration testing planning, security architecture review, or implementing defense-in-depth strategies.
origin: ECC
---

# CyberSecurity with Claude

A comprehensive skill for leveraging Claude as a cybersecurity co-pilot — from threat modeling and vulnerability assessment to secure architecture design and incident response.

## When to Activate

- Performing threat modeling for new or existing systems
- Conducting security architecture reviews
- Planning penetration testing or red team exercises
- Implementing defense-in-depth strategies
- Reviewing code for security vulnerabilities (OWASP Top 10)
- Setting up security monitoring and alerting
- Hardening cloud infrastructure
- Responding to security incidents
- Configuring secure CI/CD pipelines
- Auditing API security and access controls

## Threat Modeling Framework

### STRIDE Analysis

For every system component, evaluate:

| Threat | Question | Mitigation |
|--------|----------|------------|
| **S**poofing | Can an attacker impersonate a user/service? | MFA, mutual TLS, JWT validation |
| **T**ampering | Can data be modified in transit/at rest? | HMAC, digital signatures, checksums |
| **R**epudiation | Can actions be denied? | Audit logs, non-repudiation controls |
| **I**nformation Disclosure | Can data leak? | Encryption (AES-256, TLS 1.3), DLP |
| **D**enial of Service | Can availability be disrupted? | Rate limiting, CDN, auto-scaling |
| **E**levation of Privilege | Can access controls be bypassed? | RBAC, least privilege, sandboxing |

### Attack Surface Mapping

```
1. External Interfaces
   ├── Public APIs → Authentication, rate limiting, input validation
   ├── Web Applications → XSS, CSRF, CSP headers
   ├── Mobile Apps → Certificate pinning, secure storage
   └── Third-party Integrations → OAuth scopes, webhook verification

2. Internal Interfaces
   ├── Service-to-Service → mTLS, service mesh, network policies
   ├── Database Access → Parameterized queries, encrypted connections
   ├── Message Queues → Message signing, access controls
   └── File Systems → Sandboxing, path traversal prevention

3. Human Interfaces
   ├── Admin Panels → MFA, IP allowlisting, audit logging
   ├── Developer Access → SSH keys, VPN, role-based access
   └── Support Tools → PII masking, session recording
```

## Security Architecture Patterns

### Zero Trust Architecture

```
Principle: "Never trust, always verify"

1. Identity Verification
   - Every request authenticated (no implicit trust)
   - Continuous authentication (not just at login)
   - Device health checks

2. Least Privilege Access
   - Just-in-time access provisioning
   - Time-bound permissions
   - Regular access reviews

3. Microsegmentation
   - Network segmentation per service
   - Encrypted east-west traffic
   - Service mesh with mTLS

4. Continuous Monitoring
   - Behavioral analytics
   - Anomaly detection
   - Real-time threat intelligence
```

### Defense in Depth

```
Layer 1: Perimeter    → WAF, DDoS protection, geo-blocking
Layer 2: Network      → Firewalls, IDS/IPS, network segmentation
Layer 3: Application  → Input validation, SAST/DAST, dependency scanning
Layer 4: Data         → Encryption at rest/transit, tokenization, DLP
Layer 5: Identity     → MFA, SSO, privileged access management
Layer 6: Monitoring   → SIEM, log aggregation, incident response
Layer 7: Recovery     → Backups, disaster recovery, business continuity
```

## Vulnerability Assessment Checklist

### OWASP Top 10 (2021)

- [ ] **A01: Broken Access Control** — Enforce server-side access checks, deny by default
- [ ] **A02: Cryptographic Failures** — Use strong algorithms (AES-256, RSA-2048+), no MD5/SHA1
- [ ] **A03: Injection** — Parameterized queries, ORM usage, input sanitization
- [ ] **A04: Insecure Design** — Threat modeling, secure design patterns, abuse cases
- [ ] **A05: Security Misconfiguration** — Hardened defaults, no default credentials
- [ ] **A06: Vulnerable Components** — Dependency scanning, automated updates
- [ ] **A07: Authentication Failures** — MFA, credential stuffing protection, session management
- [ ] **A08: Data Integrity Failures** — Software supply chain verification, signed updates
- [ ] **A09: Logging & Monitoring** — Comprehensive audit logs, alerting, SIEM integration
- [ ] **A10: SSRF** — Allowlist outbound connections, validate URLs, network segmentation

### API Security

- [ ] Authentication on all endpoints (OAuth 2.0, API keys)
- [ ] Rate limiting per client/endpoint
- [ ] Request size limits
- [ ] Input schema validation (JSON Schema, Zod)
- [ ] Response filtering (no internal data leakage)
- [ ] CORS configuration (specific origins, not `*`)
- [ ] TLS 1.2+ enforced
- [ ] API versioning strategy
- [ ] OpenAPI spec with security schemes
- [ ] Webhook signature verification

### Cloud Security (AWS/GCP/Azure)

- [ ] IAM roles with least privilege
- [ ] Service accounts with minimal permissions
- [ ] Secrets in vault (AWS Secrets Manager, GCP Secret Manager)
- [ ] VPC with private subnets for backend services
- [ ] Security groups / firewall rules reviewed
- [ ] Encryption enabled for all storage (S3, Cloud Storage, Blob)
- [ ] CloudTrail / Audit Logs enabled
- [ ] Automated compliance checks (Config Rules, Security Command Center)

## Secure Coding Patterns

### Input Validation

```typescript
// ❌ Dangerous — trusting user input
app.get('/user/:id', (req, res) => {
  db.query(`SELECT * FROM users WHERE id = ${req.params.id}`);
});

// ✅ Secure — parameterized query with validation
import { z } from 'zod';

const UserIdSchema = z.string().uuid();

app.get('/user/:id', (req, res) => {
  const result = UserIdSchema.safeParse(req.params.id);
  if (!result.success) return res.status(400).json({ error: 'Invalid ID' });
  db.query('SELECT * FROM users WHERE id = $1', [result.data]);
});
```

### Authentication

```typescript
// ❌ Dangerous — no rate limiting, timing attacks
app.post('/login', async (req, res) => {
  const user = await db.findUser(req.body.email);
  if (user.password === req.body.password) { /* ... */ }
});

// ✅ Secure — rate limited, constant-time comparison, hashed passwords
import { rateLimit } from 'express-rate-limit';
import { timingSafeEqual } from 'crypto';
import bcrypt from 'bcrypt';

const loginLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 5 });

app.post('/login', loginLimiter, async (req, res) => {
  const user = await db.findUser(req.body.email);
  if (!user) return res.status(401).json({ error: 'Invalid credentials' });
  const valid = await bcrypt.compare(req.body.password, user.passwordHash);
  if (!valid) return res.status(401).json({ error: 'Invalid credentials' });
  // Issue JWT with short expiry
});
```

### Secrets Management

```typescript
// ❌ NEVER do this
const API_KEY = 'sk-proj-abc123...';
const DB_PASSWORD = 'mysecretpassword';

// ✅ ALWAYS use environment variables
const API_KEY = process.env.API_KEY;
if (!API_KEY) throw new Error('API_KEY environment variable required');

// ✅ Or use a secret manager
import { SecretManagerServiceClient } from '@google-cloud/secret-manager';
const client = new SecretManagerServiceClient();
const [version] = await client.accessSecretVersion({ name: 'projects/my-project/secrets/api-key/versions/latest' });
```

## Incident Response Playbook

### Phase 1: Detection & Triage
1. Alert received (SIEM, monitoring, user report)
2. Assess severity (Critical / High / Medium / Low)
3. Assign incident commander
4. Create incident channel / war room

### Phase 2: Containment
1. Isolate affected systems
2. Preserve evidence (logs, memory dumps, disk images)
3. Block attack vectors (IP blocks, credential revocation)
4. Implement temporary mitigations

### Phase 3: Eradication
1. Identify root cause
2. Remove malicious artifacts
3. Patch vulnerabilities
4. Rotate all potentially compromised credentials

### Phase 4: Recovery
1. Restore from clean backups
2. Gradual service restoration
3. Enhanced monitoring during recovery
4. Verify system integrity

### Phase 5: Post-Incident
1. Document timeline and actions taken
2. Conduct blameless post-mortem
3. Update runbooks and playbooks
4. Implement preventive measures
5. Share lessons learned (internal / external as appropriate)

## Security Monitoring Checklist

- [ ] Centralized log aggregation (ELK, Splunk, Datadog)
- [ ] Real-time alerting for critical events
- [ ] Failed login attempt monitoring
- [ ] Privilege escalation detection
- [ ] Unusual data access patterns
- [ ] Network anomaly detection
- [ ] File integrity monitoring
- [ ] Certificate expiration monitoring
- [ ] Dependency vulnerability alerts (Dependabot, Snyk)
- [ ] Regular penetration testing schedule

## Claude as Security Co-Pilot

Claude can assist with:
- **Code Review**: Identify security vulnerabilities in pull requests
- **Threat Modeling**: Generate STRIDE analysis for system components
- **Security Documentation**: Create security policies, runbooks, and playbooks
- **Incident Response**: Assist with log analysis and root cause investigation
- **Compliance**: Map controls to frameworks (SOC 2, ISO 27001, GDPR)
- **Architecture Review**: Evaluate security of system designs
- **Penetration Testing**: Generate test cases and attack scenarios
- **Training**: Create security awareness materials and quizzes
