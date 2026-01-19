# 🚀 Deployment Guide

Complete guide for deploying the Decompression Calculator to production.

## Table of Contents

1. [Deployment Options](#deployment-options)
2. [Vercel Deployment (Frontend)](#vercel-deployment-frontend)
3. [Railway Deployment (Backend)](#railway-deployment-backend)
4. [Docker Deployment](#docker-deployment)
5. [Environment Configuration](#environment-configuration)
6. [Post-Deployment](#post-deployment)
7. [Monitoring](#monitoring)
8. [Troubleshooting](#troubleshooting)

---

## Deployment Options

### Recommended Stack

**Frontend:**
- ✅ Vercel (Recommended)
- Netlify
- GitHub Pages
- AWS S3 + CloudFront

**Backend:**
- ✅ Railway (Recommended)
- Render
- Heroku
- AWS EC2/ECS
- DigitalOcean

**Database (Future):**
- PostgreSQL
- MongoDB
- Redis (caching)

---

## Vercel Deployment (Frontend)

### Prerequisites

- GitHub account
- Vercel account (free tier available)
- Repository pushed to GitHub

### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

### Step 2: Login to Vercel

```bash
vercel login
```

### Step 3: Configure Project

Create `vercel.json` in project root:

```json
{
  "version": 2,
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "https://your-backend.railway.app/api/:path*"
    }
  ],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        }
      ]
    }
  ]
}
```

### Step 4: Deploy

```bash
# Deploy to preview
vercel

# Deploy to production
vercel --prod
```

### Step 5: Configure Environment Variables

In Vercel Dashboard:

1. Go to **Settings** → **Environment Variables**
2. Add variables:

```env
VITE_API_URL=https://your-backend.railway.app
VITE_WEATHER_API_KEY=your_weather_api_key
VITE_ENCRYPTION_KEY=your_encryption_key
```

3. Redeploy:

```bash
vercel --prod
```

### Step 6: Custom Domain (Optional)

1. Go to **Settings** → **Domains**
2. Add your custom domain
3. Configure DNS records as instructed
4. Wait for SSL certificate provisioning

---

## Railway Deployment (Backend)

### Prerequisites

- GitHub account
- Railway account
- Backend code in repository

### Step 1: Create Railway Project

1. Go to [railway.app](https://railway.app)
2. Click **"New Project"**
3. Select **"Deploy from GitHub repo"**
4. Choose your repository

### Step 2: Configure Build

Railway auto-detects Node.js projects. Verify settings:

**Start Command:**
```bash
node server/api.js
```

**Build Command:**
```bash
npm install
```

### Step 3: Environment Variables

In Railway Dashboard → **Variables**:

```env
NODE_ENV=production
PORT=3001
ALLOWED_ORIGINS=https://your-frontend.vercel.app
SESSION_SECRET=generate_strong_secret_here
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

**Generate SESSION_SECRET:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### Step 4: Deploy

Railway automatically deploys on push to main branch.

**Manual Deploy:**
1. Click **"Deploy"** in Railway dashboard
2. Wait for build to complete
3. Note the generated URL

### Step 5: Configure Health Checks

Railway automatically monitors your service. Configure custom health check:

**Endpoint:** `/api/health`
**Interval:** 30 seconds

---

## Docker Deployment

### Prerequisites

- Docker 20.10+
- Docker Compose 2.0+

### Step 1: Build Images

```bash
cd Container
docker-compose build
```

### Step 2: Configure Environment

Create `.env` file:

```env
NODE_ENV=production
PORT=3001
ALLOWED_ORIGINS=https://your-domain.com
SESSION_SECRET=your_secret_here
```

### Step 3: Start Services

```bash
docker-compose up -d
```

### Step 4: Verify Deployment

```bash
# Check running containers
docker-compose ps

# View logs
docker-compose logs -f

# Test frontend
curl http://localhost

# Test backend
curl http://localhost:3001/api/health
```

### Step 5: Production Configuration

**docker-compose.prod.yml:**

```yaml
version: '3.8'

services:
  frontend:
    build:
      context: ..
      dockerfile: Container/Dockerfile.frontend
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./ssl:/etc/nginx/ssl:ro
    environment:
      - NODE_ENV=production
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M

  backend:
    build:
      context: ..
      dockerfile: Container/Dockerfile.backend
    ports:
      - "3001:3001"
    volumes:
      - diver-data:/app/data
    env_file:
      - .env
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G

volumes:
  diver-data:

networks:
  default:
    name: decompression-network
```

**Deploy:**
```bash
docker-compose -f docker-compose.prod.yml up -d
```

---

## Environment Configuration

### Frontend Environment Variables

```env
# API Configuration
VITE_API_URL=https://api.your-domain.com

# Weather Service
VITE_WEATHER_API_KEY=your_api_key

# Encryption (optional)
VITE_ENCRYPTION_KEY=your_encryption_key

# Analytics (optional)
VITE_GA_TRACKING_ID=UA-XXXXXXXXX-X

# Feature Flags
VITE_ENABLE_WEATHER=true
VITE_ENABLE_DIVE_SITES=true
```

### Backend Environment Variables

```env
# Server Configuration
NODE_ENV=production
PORT=3001

# CORS
ALLOWED_ORIGINS=https://your-domain.com,https://www.your-domain.com

# Security
SESSION_SECRET=your_strong_secret_here

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Logging
LOG_LEVEL=info

# Database (future)
DATABASE_URL=postgresql://user:pass@host:5432/db
```

### Security Best Practices

1. **Never commit secrets to Git**
   ```bash
   # Add to .gitignore
   .env
   .env.local
   .env.production
   ```

2. **Use strong secrets**
   ```bash
   # Generate secure random strings
   openssl rand -base64 32
   ```

3. **Rotate secrets regularly**
   - Change SESSION_SECRET every 90 days
   - Update API keys as needed

4. **Use environment-specific configs**
   - Development: `.env.development`
   - Staging: `.env.staging`
   - Production: `.env.production`

---

## Post-Deployment

### Step 1: Verify Deployment

**Frontend Checks:**
```bash
# Check if site is accessible
curl -I https://your-domain.com

# Verify API proxy
curl https://your-domain.com/api/health
```

**Backend Checks:**
```bash
# Health check
curl https://api.your-domain.com/api/health

# Test diver info endpoint
curl https://api.your-domain.com/api/diver-info
```

### Step 2: Performance Testing

**Lighthouse Audit:**
1. Open Chrome DevTools
2. Go to Lighthouse tab
3. Run audit
4. Target scores:
   - Performance: > 90
   - Accessibility: > 90
   - Best Practices: > 90
   - SEO: > 90

**Load Testing:**
```bash
# Install Apache Bench
apt-get install apache2-utils

# Test with 100 requests, 10 concurrent
ab -n 100 -c 10 https://your-domain.com/
```

### Step 3: Security Audit

**Check Security Headers:**
```bash
curl -I https://your-domain.com
```

Expected headers:
- `Strict-Transport-Security`
- `X-Content-Type-Options`
- `X-Frame-Options`
- `X-XSS-Protection`

**SSL Test:**
Visit [SSL Labs](https://www.ssllabs.com/ssltest/) and test your domain.
Target: A+ rating

### Step 4: Configure Monitoring

**Vercel Analytics:**
1. Enable in Vercel dashboard
2. View real-time metrics

**Railway Metrics:**
1. View in Railway dashboard
2. Monitor CPU, memory, network

**Sentry (Error Tracking):**
```bash
npm install @sentry/vue
```

```typescript
// src/main.ts
import * as Sentry from "@sentry/vue";

Sentry.init({
  app,
  dsn: "YOUR_SENTRY_DSN",
  environment: import.meta.env.MODE,
  integrations: [
    new Sentry.BrowserTracing(),
    new Sentry.Replay()
  ],
  tracesSampleRate: 1.0,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
});
```

### Step 5: Setup Backups

**Backup Diver Data:**
```bash
# Create backup script
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
docker run --rm \
  -v decompression-calculator_diver-data:/data \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/diver-data-$DATE.tar.gz -C /data .
```

**Automated Backups:**
```bash
# Add to crontab
0 2 * * * /path/to/backup-script.sh
```

---

## Monitoring

### Application Monitoring

**Uptime Monitoring:**
- [UptimeRobot](https://uptimerobot.com/) (Free)
- [Pingdom](https://www.pingdom.com/)
- [StatusCake](https://www.statuscake.com/)

**Configure Checks:**
- URL: `https://your-domain.com`
- Interval: 5 minutes
- Alert: Email/SMS on downtime

### Performance Monitoring

**Real User Monitoring (RUM):**
```typescript
// Track page load times
window.addEventListener('load', () => {
  const perfData = performance.getEntriesByType('navigation')[0];
  console.log('Page load time:', perfData.loadEventEnd);
});
```

**Custom Metrics:**
```typescript
// Track calculation time
const startTime = performance.now();
calculateDiveProfile(params);
const endTime = performance.now();
console.log('Calculation time:', endTime - startTime);
```

### Log Aggregation

**Vercel Logs:**
```bash
vercel logs your-deployment-url
```

**Railway Logs:**
```bash
railway logs
```

**Centralized Logging (Optional):**
- Logtail
- Papertrail
- Datadog

---

## Troubleshooting

### Common Issues

#### Issue: Build Fails on Vercel

**Symptoms:**
- Build error in Vercel dashboard
- "Module not found" errors

**Solutions:**
```bash
# Clear cache and rebuild
vercel --force

# Check Node version
# Update vercel.json
{
  "buildCommand": "npm run build",
  "installCommand": "npm install",
  "framework": "vite"
}
```

#### Issue: API CORS Errors

**Symptoms:**
- "CORS policy" errors in browser console
- API requests fail from frontend

**Solutions:**
```javascript
// server/api.js
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS.split(','),
  credentials: true
}));
```

Update `ALLOWED_ORIGINS` in Railway:
```env
ALLOWED_ORIGINS=https://your-domain.vercel.app,https://your-custom-domain.com
```

#### Issue: Environment Variables Not Working

**Symptoms:**
- Features not working as expected
- "undefined" in console

**Solutions:**
1. Verify variables in platform dashboard
2. Ensure variables start with `VITE_` for frontend
3. Redeploy after adding variables
4. Check variable names (case-sensitive)

#### Issue: High Memory Usage

**Symptoms:**
- Container crashes
- Out of memory errors

**Solutions:**
```yaml
# docker-compose.yml
services:
  backend:
    deploy:
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M
```

#### Issue: Slow Response Times

**Symptoms:**
- API requests take > 1 second
- Page loads slowly

**Solutions:**
1. Enable caching:
```javascript
// Add caching headers
app.use((req, res, next) => {
  res.set('Cache-Control', 'public, max-age=3600');
  next();
});
```

2. Optimize images:
```bash
npm install vite-plugin-imagemin
```

3. Enable compression:
```javascript
const compression = require('compression');
app.use(compression());
```

### Rollback Procedure

**Vercel:**
```bash
# List deployments
vercel ls

# Rollback to previous
vercel rollback [deployment-url]
```

**Railway:**
1. Go to deployment history
2. Click "Redeploy" on previous version

**Docker:**
```bash
# Stop current version
docker-compose down

# Checkout previous version
git checkout previous-tag

# Rebuild and start
docker-compose up -d --build
```

---

## Maintenance

### Regular Tasks

**Daily:**
- ✅ Check error logs
- ✅ Monitor uptime
- ✅ Review performance metrics

**Weekly:**
- ✅ Review security alerts
- ✅ Check dependency updates
- ✅ Backup data

**Monthly:**
- ✅ Update dependencies
- ✅ Security audit
- ✅ Performance optimization
- ✅ Review and rotate secrets

### Update Procedure

```bash
# 1. Update dependencies
npm update

# 2. Test locally
npm run build
npm run preview

# 3. Run tests
npm run test

# 4. Commit and push
git add package.json package-lock.json
git commit -m "chore: update dependencies"
git push

# 5. Verify deployment
# Check Vercel/Railway dashboards
```

---

## Scaling

### Horizontal Scaling

**Vercel:**
- Automatic scaling included
- No configuration needed

**Railway:**
- Upgrade plan for more resources
- Add replicas in dashboard

**Docker:**
```yaml
# docker-compose.yml
services:
  backend:
    deploy:
      replicas: 3
```

### Vertical Scaling

**Increase Resources:**
```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
```

### CDN Configuration

**Cloudflare:**
1. Add site to Cloudflare
2. Update nameservers
3. Enable caching rules
4. Configure SSL

---

## Checklist

### Pre-Deployment

- [ ] All tests passing
- [ ] Environment variables configured
- [ ] Secrets generated and stored securely
- [ ] Build succeeds locally
- [ ] Documentation updated

### Deployment

- [ ] Frontend deployed to Vercel
- [ ] Backend deployed to Railway
- [ ] Environment variables set
- [ ] Custom domain configured (if applicable)
- [ ] SSL certificate active

### Post-Deployment

- [ ] Site accessible
- [ ] API responding
- [ ] Security headers present
- [ ] Performance metrics acceptable
- [ ] Monitoring configured
- [ ] Backups scheduled
- [ ] Error tracking active

---

## Resources

- [Vercel Documentation](https://vercel.com/docs)
- [Railway Documentation](https://docs.railway.app)
- [Docker Documentation](https://docs.docker.com)
- [Nginx Configuration](https://nginx.org/en/docs/)

---

**Next**: [Security Best Practices](Security-Best-Practices) - Secure your deployment

**Previous**: [API Reference](API-Reference) - API documentation