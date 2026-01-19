# 🔒 Security Best Practices

Comprehensive security guidelines for the Decompression Calculator application.

## Table of Contents

1. [Security Overview](#security-overview)
2. [Frontend Security](#frontend-security)
3. [Backend Security](#backend-security)
4. [Data Protection](#data-protection)
5. [Authentication & Authorization](#authentication--authorization)
6. [Network Security](#network-security)
7. [Dependency Management](#dependency-management)
8. [Security Auditing](#security-auditing)
9. [Incident Response](#incident-response)

---

## Security Overview

### Security Principles

1. **Defense in Depth** - Multiple layers of security
2. **Least Privilege** - Minimal access rights
3. **Fail Secure** - Secure defaults
4. **Keep it Simple** - Avoid complexity
5. **Never Trust Input** - Validate everything

### Threat Model

**Potential Threats:**
- XSS (Cross-Site Scripting)
- CSRF (Cross-Site Request Forgery)
- SQL Injection (future database)
- Man-in-the-Middle attacks
- Data breaches
- DDoS attacks

---

## Frontend Security

### Content Security Policy (CSP)

Implement strict CSP headers:

```html
<!-- index.html -->
<meta http-equiv="Content-Security-Policy" 
      content="
        default-src 'self';
        script-src 'self' 'unsafe-inline' 'unsafe-eval';
        style-src 'self' 'unsafe-inline';
        img-src 'self' data: https:;
        font-src 'self' data:;
        connect-src 'self' https://api.your-domain.com;
        frame-ancestors 'none';
        base-uri 'self';
        form-action 'self';
      ">
```

**Nginx Configuration:**
```nginx
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';" always;
```

### XSS Prevention

**1. Sanitize User Input:**

```typescript
// utils/sanitize.ts
export function sanitizeInput(input: string): string {
  return input
    .replace(/</g, '<')
    .replace(/>/g, '>')
    .replace(/"/g, '"')
    .replace(/'/g, '&#x27;')
    .replace(/\//g, '&#x2F;');
}
```

**2. Use Vue's Built-in Protection:**

```vue
<!-- ✅ Safe - Vue escapes by default -->
<div>{{ userInput }}</div>

<!-- ⚠️ Dangerous - Only use with trusted content -->
<div v-html="trustedContent"></div>
```

**3. Validate Data Types:**

```typescript
interface DiverInfo {
  firstName: string;
  lastName: string;
  phoneNumber: string;
}

function validateDiverInfo(data: unknown): DiverInfo {
  if (typeof data !== 'object' || data === null) {
    throw new Error('Invalid data');
  }
  
  const info = data as Record<string, unknown>;
  
  if (typeof info.firstName !== 'string' ||
      typeof info.lastName !== 'string' ||
      typeof info.phoneNumber !== 'string') {
    throw new Error('Invalid field types');
  }
  
  return info as DiverInfo;
}
```

### CSRF Protection

**1. Use SameSite Cookies:**

```javascript
// server/api.js
app.use(session({
  cookie: {
    sameSite: 'strict',
    secure: true,
    httpOnly: true
  }
}));
```

**2. Implement CSRF Tokens:**

```typescript
// Generate token
const csrfToken = crypto.randomBytes(32).toString('hex');

// Include in requests
fetch('/api/diver-info', {
  method: 'POST',
  headers: {
    'X-CSRF-Token': csrfToken
  },
  body: JSON.stringify(data)
});
```

### Secure Local Storage

**1. Encrypt Sensitive Data:**

```typescript
// utils/encryption.ts
import CryptoJS from 'crypto-js';

const ENCRYPTION_KEY = import.meta.env.VITE_ENCRYPTION_KEY;

export function encryptData(data: string): string {
  return CryptoJS.AES.encrypt(data, ENCRYPTION_KEY).toString();
}

export function decryptData(encryptedData: string): string {
  const bytes = CryptoJS.AES.decrypt(encryptedData, ENCRYPTION_KEY);
  return bytes.toString(CryptoJS.enc.Utf8);
}
```

**2. Never Store Sensitive Data in Plain Text:**

```typescript
// ❌ Bad
localStorage.setItem('diverInfo', JSON.stringify(diverInfo));

// ✅ Good
const encrypted = encryptData(JSON.stringify(diverInfo));
localStorage.setItem('diverInfo', encrypted);
```

### Secure Communication

**1. Always Use HTTPS:**

```typescript
// Redirect HTTP to HTTPS
if (location.protocol !== 'https:' && 
    import.meta.env.PROD) {
  location.replace(`https:${location.href.substring(location.protocol.length)}`);
}
```

**2. Validate API Responses:**

```typescript
async function fetchDiverInfo() {
  const response = await fetch('/api/diver-info');
  
  if (!response.ok) {
    throw new Error('Failed to fetch');
  }
  
  const data = await response.json();
  
  // Validate response structure
  if (!data.success || !data.data) {
    throw new Error('Invalid response');
  }
  
  return validateDiverInfo(data.data);
}
```

---

## Backend Security

### Input Validation

**1. Use express-validator:**

```javascript
// server/api.js
const { body, validationResult } = require('express-validator');

app.post('/api/diver-info',
  [
    body('firstName')
      .trim()
      .isLength({ min: 1, max: 50 })
      .escape()
      .matches(/^[a-zA-Z\s-]+$/),
    body('lastName')
      .trim()
      .isLength({ min: 1, max: 50 })
      .escape()
      .matches(/^[a-zA-Z\s-]+$/),
    body('phoneNumber')
      .trim()
      .matches(/^[\d\s\+\-\(\)]+$/),
    body('padiNumber')
      .trim()
      .isLength({ min: 1, max: 20 })
      .escape()
  ],
  (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ 
        success: false, 
        errors: errors.array() 
      });
    }
    
    // Process valid data
  }
);
```

**2. Sanitize All Inputs:**

```javascript
// server/middleware/security.js
function sanitizeInput(req, res, next) {
  if (req.body) {
    Object.keys(req.body).forEach(key => {
      if (typeof req.body[key] === 'string') {
        req.body[key] = req.body[key]
          .replace(/[<>]/g, '')
          .trim();
      }
    });
  }
  next();
}

app.use(sanitizeInput);
```

### Security Headers

**1. Use Helmet.js:**

```javascript
const helmet = require('helmet');

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      scriptSrc: ["'self'"],
      imgSrc: ["'self'", "data:", "https:"]
    }
  },
  hsts: {
    maxAge: 31536000,
    includeSubDomains: true,
    preload: true
  }
}));
```

**2. Custom Security Headers:**

```javascript
app.use((req, res, next) => {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');
  res.setHeader('Permissions-Policy', 'camera=(), microphone=(), geolocation=()');
  next();
});
```

### Rate Limiting

**1. Implement Rate Limiting:**

```javascript
const rateLimit = require('express-rate-limit');

// General rate limit
const generalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
  message: 'Too many requests, please try again later.'
});

// Strict rate limit for sensitive endpoints
const strictLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 10,
  message: 'Too many requests, please try again later.'
});

app.use('/api/', generalLimiter);
app.use('/api/diver-info', strictLimiter);
```

**2. IP-based Blocking:**

```javascript
const blockedIPs = new Set();

function blockIP(req, res, next) {
  const ip = req.ip || req.connection.remoteAddress;
  
  if (blockedIPs.has(ip)) {
    return res.status(403).json({
      success: false,
      message: 'Access denied'
    });
  }
  
  next();
}

app.use(blockIP);
```

### CORS Configuration

```javascript
const cors = require('cors');

const corsOptions = {
  origin: function (origin, callback) {
    const allowedOrigins = process.env.ALLOWED_ORIGINS.split(',');
    
    if (!origin || allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  credentials: true,
  optionsSuccessStatus: 200
};

app.use(cors(corsOptions));
```

### Error Handling

**1. Don't Expose Stack Traces:**

```javascript
// server/middleware/security.js
function errorHandler(err, req, res, next) {
  console.error(err.stack);
  
  // Don't expose internal errors in production
  if (process.env.NODE_ENV === 'production') {
    res.status(500).json({
      success: false,
      message: 'Internal server error'
    });
  } else {
    res.status(500).json({
      success: false,
      message: err.message,
      stack: err.stack
    });
  }
}

app.use(errorHandler);
```

**2. Log Security Events:**

```javascript
function logSecurityEvent(event, details) {
  console.log(JSON.stringify({
    timestamp: new Date().toISOString(),
    event,
    details,
    ip: details.ip,
    userAgent: details.userAgent
  }));
}

// Log failed authentication attempts
app.post('/api/login', (req, res) => {
  if (!isValidCredentials(req.body)) {
    logSecurityEvent('FAILED_LOGIN', {
      ip: req.ip,
      userAgent: req.get('user-agent')
    });
  }
});
```

---

## Data Protection

### Encryption at Rest

**1. Encrypt Sensitive Files:**

```javascript
const crypto = require('crypto');
const fs = require('fs');

const algorithm = 'aes-256-gcm';
const key = Buffer.from(process.env.ENCRYPTION_KEY, 'hex');

function encryptFile(filePath) {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv(algorithm, key, iv);
  
  const input = fs.readFileSync(filePath);
  const encrypted = Buffer.concat([
    cipher.update(input),
    cipher.final()
  ]);
  
  const authTag = cipher.getAuthTag();
  
  return {
    iv: iv.toString('hex'),
    authTag: authTag.toString('hex'),
    data: encrypted.toString('hex')
  };
}

function decryptFile(encryptedData) {
  const decipher = crypto.createDecipheriv(
    algorithm,
    key,
    Buffer.from(encryptedData.iv, 'hex')
  );
  
  decipher.setAuthTag(Buffer.from(encryptedData.authTag, 'hex'));
  
  const decrypted = Buffer.concat([
    decipher.update(Buffer.from(encryptedData.data, 'hex')),
    decipher.final()
  ]);
  
  return decrypted;
}
```

**2. Secure File Permissions:**

```bash
# Set restrictive permissions on sensitive files
chmod 600 diver.env
chmod 600 .env

# Ensure proper ownership
chown app:app diver.env
```

### Data Minimization

**1. Only Store Necessary Data:**

```typescript
// ❌ Bad - Storing too much
interface DiverInfo {
  firstName: string;
  lastName: string;
  ssn: string;  // Don't store SSN!
  creditCard: string;  // Don't store payment info!
  medicalHistory: string;  // Don't store medical data!
}

// ✅ Good - Minimal data
interface DiverInfo {
  firstName: string;
  lastName: string;
  phoneNumber: string;
  padiNumber: string;
}
```

**2. Implement Data Retention:**

```javascript
// Delete old data automatically
function cleanupOldData() {
  const thirtyDaysAgo = Date.now() - (30 * 24 * 60 * 60 * 1000);
  
  // Delete data older than 30 days
  // Implementation depends on storage method
}

// Run cleanup daily
setInterval(cleanupOldData, 24 * 60 * 60 * 1000);
```

### Secure Data Transmission

**1. Use TLS 1.3:**

```javascript
// server/api.js
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('ssl/private-key.pem'),
  cert: fs.readFileSync('ssl/certificate.pem'),
  minVersion: 'TLSv1.3'
};

https.createServer(options, app).listen(443);
```

**2. Implement Certificate Pinning (Advanced):**

```typescript
// For mobile apps or critical applications
const expectedFingerprint = 'AA:BB:CC:DD:EE:FF...';

function validateCertificate(cert: any) {
  const fingerprint = cert.fingerprint256;
  return fingerprint === expectedFingerprint;
}
```

---

## Authentication & Authorization

### Future Authentication Implementation

**1. JWT Tokens:**

```javascript
const jwt = require('jsonwebtoken');

function generateToken(user) {
  return jwt.sign(
    { id: user.id, email: user.email },
    process.env.JWT_SECRET,
    { expiresIn: '1h' }
  );
}

function verifyToken(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({
      success: false,
      message: 'No token provided'
    });
  }
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({
      success: false,
      message: 'Invalid token'
    });
  }
}

app.use('/api/protected', verifyToken);
```

**2. Password Hashing:**

```javascript
const bcrypt = require('bcrypt');

async function hashPassword(password) {
  const saltRounds = 12;
  return await bcrypt.hash(password, saltRounds);
}

async function verifyPassword(password, hash) {
  return await bcrypt.compare(password, hash);
}
```

**3. Multi-Factor Authentication:**

```javascript
const speakeasy = require('speakeasy');

// Generate secret
const secret = speakeasy.generateSecret({
  name: 'Decompression Calculator'
});

// Verify token
function verifyMFA(token, secret) {
  return speakeasy.totp.verify({
    secret: secret.base32,
    encoding: 'base32',
    token: token,
    window: 2
  });
}
```

---

## Network Security

### Firewall Configuration

**1. UFW (Ubuntu):**

```bash
# Enable firewall
sudo ufw enable

# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Deny all other incoming
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**2. Docker Network Isolation:**

```yaml
# docker-compose.yml
networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # No external access

services:
  frontend:
    networks:
      - frontend
  
  backend:
    networks:
      - frontend
      - backend
  
  database:
    networks:
      - backend  # Only accessible from backend
```

### DDoS Protection

**1. Cloudflare:**
- Enable "Under Attack Mode" when needed
- Configure rate limiting rules
- Enable bot protection

**2. Application-Level Protection:**

```javascript
const slowDown = require('express-slow-down');

const speedLimiter = slowDown({
  windowMs: 15 * 60 * 1000,
  delayAfter: 50,
  delayMs: 500
});

app.use('/api/', speedLimiter);
```

---

## Dependency Management

### Regular Updates

**1. Automated Dependency Updates:**

```json
// package.json
{
  "scripts": {
    "audit": "npm audit",
    "audit:fix": "npm audit fix",
    "update": "npm update",
    "outdated": "npm outdated"
  }
}
```

**2. Dependabot Configuration:**

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

### Vulnerability Scanning

**1. npm audit:**

```bash
# Check for vulnerabilities
npm audit

# Fix automatically
npm audit fix

# Force fix (may break things)
npm audit fix --force
```

**2. Snyk Integration:**

```bash
# Install Snyk
npm install -g snyk

# Authenticate
snyk auth

# Test for vulnerabilities
snyk test

# Monitor project
snyk monitor
```

### Lock File Management

```bash
# Always commit lock files
git add package-lock.json

# Verify integrity
npm ci  # Use in CI/CD instead of npm install
```

---

## Security Auditing

### Regular Security Checks

**1. Security Checklist:**

```bash
#!/bin/bash
# scripts/security-check.sh

echo "Running security checks..."

# Check for outdated dependencies
npm outdated

# Run vulnerability scan
npm audit

# Check for exposed secrets
git secrets --scan

# Verify SSL certificate
openssl s_client -connect your-domain.com:443 -servername your-domain.com

# Check security headers
curl -I https://your-domain.com | grep -i "security\|x-frame\|x-xss\|strict-transport"

echo "Security check complete!"
```

**2. Automated Security Testing:**

```yaml
# .github/workflows/security.yml
name: Security Audit

on:
  schedule:
    - cron: '0 0 * * 0'  # Weekly
  push:
    branches: [ main ]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run npm audit
        run: npm audit
      - name: Run Snyk
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

### Penetration Testing

**1. OWASP ZAP:**

```bash
# Run automated scan
docker run -t owasp/zap2docker-stable zap-baseline.py \
  -t https://your-domain.com
```

**2. Manual Testing Checklist:**

- [ ] Test XSS vulnerabilities
- [ ] Test CSRF protection
- [ ] Test authentication bypass
- [ ] Test authorization flaws
- [ ] Test input validation
- [ ] Test rate limiting
- [ ] Test error handling
- [ ] Test file upload (if applicable)

---

## Incident Response

### Incident Response Plan

**1. Detection:**
- Monitor logs for suspicious activity
- Set up alerts for security events
- Review error reports regularly

**2. Containment:**
```bash
# Block malicious IP
sudo ufw deny from <IP_ADDRESS>

# Disable compromised account
# (Implementation depends on auth system)

# Take affected service offline if needed
docker-compose down
```

**3. Investigation:**
- Review access logs
- Check for data breaches
- Identify attack vector
- Document findings

**4. Recovery:**
```bash
# Restore from backup
docker run --rm \
  -v decompression-calculator_diver-data:/data \
  -v $(pwd)/backups:/backup \
  alpine tar xzf /backup/diver-data-backup.tar.gz -C /data

# Update secrets
# Redeploy application
# Verify integrity
```

**5. Post-Incident:**
- Update security measures
- Patch vulnerabilities
- Improve monitoring
- Document lessons learned

### Security Contacts

```
Security Team: security@your-domain.com
Emergency: +1-XXX-XXX-XXXX
PGP Key: [Public Key]
```

---

## Security Checklist

### Development

- [ ] Input validation on all user inputs
- [ ] Output encoding to prevent XSS
- [ ] CSRF protection implemented
- [ ] Secure session management
- [ ] Error messages don't expose sensitive info
- [ ] Secrets not in source code
- [ ] Dependencies up to date

### Deployment

- [ ] HTTPS enabled
- [ ] Security headers configured
- [ ] Rate limiting active
- [ ] Firewall configured
- [ ] Monitoring enabled
- [ ] Backups automated
- [ ] Secrets rotated

### Ongoing

- [ ] Weekly dependency updates
- [ ] Monthly security audits
- [ ] Quarterly penetration testing
- [ ] Annual security review
- [ ] Incident response plan tested

---

## Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [Mozilla Web Security Guidelines](https://infosec.mozilla.org/guidelines/web_security)
- [Security Headers](https://securityheaders.com/)
- [SSL Labs](https://www.ssllabs.com/ssltest/)

---

**Next**: [FAQ](FAQ) - Frequently asked questions

**Previous**: [Deployment Guide](Deployment-Guide) - Deployment instructions