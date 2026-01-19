# 🔧 Troubleshooting Guide

Detailed solutions for common problems with the Decompression Calculator.

## Table of Contents

1. [Installation Issues](#installation-issues)
2. [Runtime Errors](#runtime-errors)
3. [Calculation Problems](#calculation-problems)
4. [UI/Display Issues](#uidisplay-issues)
5. [API/Backend Issues](#apibackend-issues)
6. [Performance Issues](#performance-issues)
7. [Browser-Specific Issues](#browser-specific-issues)
8. [Docker Issues](#docker-issues)

---

## Installation Issues

### npm install fails

**Symptoms:**
- Error messages during `npm install`
- Missing dependencies
- Permission errors

**Solutions:**

**1. Clear npm cache:**
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

**2. Check Node.js version:**
```bash
node --version  # Should be 18+
```

If outdated, update Node.js from [nodejs.org](https://nodejs.org/)

**3. Fix permissions (Linux/Mac):**
```bash
sudo chown -R $USER:$USER ~/.npm
sudo chown -R $USER:$USER node_modules
```

**4. Use different registry:**
```bash
npm config set registry https://registry.npmjs.org/
npm install
```

**5. Install with legacy peer deps:**
```bash
npm install --legacy-peer-deps
```

---

### Port already in use

**Symptoms:**
- Error: "Port 5173 is already in use"
- Dev server won't start

**Solutions:**

**1. Kill process using the port:**

**Linux/Mac:**
```bash
lsof -ti:5173 | xargs kill -9
```

**Windows:**
```bash
netstat -ano | findstr :5173
taskkill /PID <PID> /F
```

**2. Use different port:**
```bash
npm run dev -- --port 3000
```

**3. Update vite.config.ts:**
```typescript
export default defineConfig({
  server: {
    port: 3000
  }
});
```

---

### Build fails

**Symptoms:**
- `npm run build` fails
- TypeScript errors
- Module not found errors

**Solutions:**

**1. Clear Vite cache:**
```bash
rm -rf node_modules/.vite
npm run build
```

**2. Fix TypeScript errors:**
```bash
npm run type-check
```

Review and fix reported errors.

**3. Check imports:**
```typescript
// ❌ Wrong
import Component from './Component'

// ✅ Correct
import Component from './Component.vue'
```

**4. Verify tsconfig.json:**
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler"
  }
}
```

**5. Clean install:**
```bash
rm -rf node_modules dist package-lock.json
npm install
npm run build
```

---

## Runtime Errors

### White screen / App won't load

**Symptoms:**
- Blank white screen
- No content displays
- Console shows errors

**Solutions:**

**1. Check browser console (F12):**
Look for error messages and stack traces.

**2. Clear browser cache:**
- Chrome: Ctrl+Shift+Delete
- Firefox: Ctrl+Shift+Delete
- Safari: Cmd+Option+E

**3. Disable browser extensions:**
Try in incognito/private mode.

**4. Check JavaScript is enabled:**
Browser settings → Enable JavaScript

**5. Verify build output:**
```bash
npm run build
ls -la dist/
```

Ensure `dist/` contains `index.html` and assets.

---

### "Cannot read property of undefined" errors

**Symptoms:**
- Runtime errors in console
- Features not working
- Unexpected behavior

**Solutions:**

**1. Add null checks:**
```typescript
// ❌ Unsafe
const depth = profile.segments[0].depth;

// ✅ Safe
const depth = profile?.segments?.[0]?.depth ?? 0;
```

**2. Initialize state properly:**
```typescript
const profile = ref<DiveProfile | null>(null);

// Check before using
if (profile.value) {
  // Use profile.value
}
```

**3. Verify API responses:**
```typescript
const response = await fetch('/api/data');
const data = await response.json();

if (!data || !data.success) {
  throw new Error('Invalid response');
}
```

---

### Memory leaks

**Symptoms:**
- Browser becomes slow over time
- High memory usage
- Tab crashes

**Solutions:**

**1. Clean up watchers:**
```typescript
import { watch, onUnmounted } from 'vue';

const stopWatch = watch(source, callback);

onUnmounted(() => {
  stopWatch();
});
```

**2. Remove event listeners:**
```typescript
onMounted(() => {
  window.addEventListener('resize', handleResize);
});

onUnmounted(() => {
  window.removeEventListener('resize', handleResize);
});
```

**3. Clear intervals/timeouts:**
```typescript
const intervalId = setInterval(update, 1000);

onUnmounted(() => {
  clearInterval(intervalId);
});
```

---

## Calculation Problems

### Incorrect decompression results

**Symptoms:**
- Unexpected stop depths
- Wrong decompression times
- NDL doesn't match expectations

**Solutions:**

**1. Verify input parameters:**
- Depth in meters (not feet)
- Time in minutes
- Gas percentages sum to 100%
- Gradient factors are reasonable (30/70 typical)

**2. Check gas mix:**
```typescript
// Verify gas mix totals 100%
const total = gasMix.oxygen + gasMix.nitrogen + gasMix.helium;
if (Math.abs(total - 100) > 0.01) {
  console.error('Invalid gas mix');
}
```

**3. Compare with known profiles:**
Test with standard profiles:
- 30m for 25 min on Air with GF 30/70
- Should require decompression stops

**4. Review algorithm constants:**
Check `src/utils/buhlmann/constants.ts` for correct ZHL-16C values.

**5. Enable debug logging:**
```typescript
// In decompression.ts
console.log('Tissue pressures:', tissues);
console.log('Ceiling:', ceiling);
console.log('M-values:', mValues);
```

---

### Gas switching not working

**Symptoms:**
- No gas switches suggested
- Wrong gas selected
- MOD calculations incorrect

**Solutions:**

**1. Verify MOD calculation:**
```typescript
function calculateMOD(oxygenFraction: number, maxPPO2: number = 1.4): number {
  return ((maxPPO2 / oxygenFraction) - 1) * 10;
}

// Test
console.log(calculateMOD(0.32, 1.4)); // Should be ~34m
```

**2. Check gas inventory:**
```typescript
// Ensure deco gases are configured
const gasInventory = {
  bottomGas: { oxygen: 21, nitrogen: 79, helium: 0 },
  decoGases: [
    { oxygen: 50, nitrogen: 50, helium: 0 },  // EAN50
    { oxygen: 100, nitrogen: 0, helium: 0 }   // O2
  ]
};
```

**3. Verify switch depth logic:**
```typescript
// Gas switch should occur at or below MOD
const switchDepth = calculateMOD(toGas.oxygen, 1.6);
console.log('Switch depth:', switchDepth);
```

---

### Repetitive dive calculations wrong

**Symptoms:**
- Second dive doesn't account for first
- Tissue loading incorrect
- Surface interval not working

**Solutions:**

**1. Verify tissue state persistence:**
```typescript
// After first dive
const tissuesAfterDive = calculateDiveProfile(params1).tissues;

// During surface interval
const tissuesAfterSI = calculateDesaturation(
  tissuesAfterDive,
  surfaceIntervalMinutes
);

// Second dive starts with these tissues
const secondDiveProfile = calculateDiveProfile(
  params2,
  tissuesAfterSI  // Pass residual tissues
);
```

**2. Check desaturation calculation:**
```typescript
function calculateDesaturation(
  tissues: TissueCompartment[],
  time: number
): TissueCompartment[] {
  return tissues.map(tissue => ({
    ...tissue,
    nitrogenPressure: calculateTissueLoading(
      tissue.nitrogenPressure,
      0.79,  // Surface nitrogen pressure
      time,
      tissue.nitrogenHalfTime
    )
  }));
}
```

---

## UI/Display Issues

### Chart not rendering

**Symptoms:**
- Empty chart area
- "Cannot read property 'getContext'" error
- Chart.js errors

**Solutions:**

**1. Verify Chart.js installation:**
```bash
npm list chart.js vue-chartjs
```

**2. Check canvas element:**
```vue
<template>
  <canvas ref="chartCanvas"></canvas>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';

const chartCanvas = ref<HTMLCanvasElement | null>(null);

onMounted(() => {
  if (!chartCanvas.value) {
    console.error('Canvas not found');
    return;
  }
  // Initialize chart
});
</script>
```

**3. Ensure data is available:**
```typescript
watch(() => props.data, (newData) => {
  if (newData && chart) {
    chart.data = newData;
    chart.update();
  }
});
```

**4. Check for CSS conflicts:**
```css
canvas {
  max-width: 100%;
  height: auto !important;
}
```

---

### Responsive layout broken

**Symptoms:**
- Layout doesn't adapt to screen size
- Elements overlap
- Mobile view broken

**Solutions:**

**1. Check viewport meta tag:**
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**2. Use responsive Tailwind classes:**
```vue
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
  <!-- Content -->
</div>
```

**3. Test responsive breakpoints:**
```typescript
// composables/useBreakpoint.ts
import { ref, onMounted, onUnmounted } from 'vue';

export function useBreakpoint() {
  const isMobile = ref(window.innerWidth < 768);
  
  const handleResize = () => {
    isMobile.value = window.innerWidth < 768;
  };
  
  onMounted(() => {
    window.addEventListener('resize', handleResize);
  });
  
  onUnmounted(() => {
    window.removeEventListener('resize', handleResize);
  });
  
  return { isMobile };
}
```

---

### Language switching not working

**Symptoms:**
- Text doesn't change language
- Missing translations
- Fallback language not working

**Solutions:**

**1. Check i18n configuration:**
```typescript
// src/i18n/index.ts
import { createI18n } from 'vue-i18n';
import en from './locales/en.json';
import fr from './locales/fr.json';

const i18n = createI18n({
  legacy: false,
  locale: 'en',
  fallbackLocale: 'en',
  messages: { en, fr }
});
```

**2. Verify translation keys:**
```vue
<template>
  <!-- ✅ Correct -->
  <h1>{{ $t('calculator.title') }}</h1>
  
  <!-- ❌ Wrong -->
  <h1>{{ $t('calculator-title') }}</h1>
</template>
```

**3. Check JSON structure:**
```json
{
  "calculator": {
    "title": "Dive Calculator",
    "depth": "Depth"
  }
}
```

**4. Add missing translations:**
If key is missing, add to both `en.json` and `fr.json`.

---

## API/Backend Issues

### API requests fail with CORS errors

**Symptoms:**
- "CORS policy" errors in console
- API requests blocked
- Network errors

**Solutions:**

**1. Configure CORS on backend:**
```javascript
// server/api.js
const cors = require('cors');

app.use(cors({
  origin: process.env.ALLOWED_ORIGINS.split(','),
  credentials: true
}));
```

**2. Update environment variables:**
```env
# Backend .env
ALLOWED_ORIGINS=http://localhost:5173,https://your-domain.com
```

**3. Check proxy configuration:**
```typescript
// vite.config.ts
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:3001',
        changeOrigin: true
      }
    }
  }
});
```

---

### Rate limit exceeded

**Symptoms:**
- "Too many requests" error
- 429 status code
- API temporarily blocked

**Solutions:**

**1. Wait for rate limit reset:**
Check `X-RateLimit-Reset` header for reset time.

**2. Reduce request frequency:**
```typescript
import { debounce } from 'lodash-es';

const debouncedSave = debounce(saveDiverInfo, 1000);
```

**3. Implement request caching:**
```typescript
const cache = new Map();

async function fetchWithCache(url: string) {
  if (cache.has(url)) {
    return cache.get(url);
  }
  
  const response = await fetch(url);
  const data = await response.json();
  cache.set(url, data);
  
  return data;
}
```

**4. Contact admin for limit increase:**
If legitimate use case requires higher limits.

---

### Backend not responding

**Symptoms:**
- Connection timeout
- 503 Service Unavailable
- No response from API

**Solutions:**

**1. Check backend is running:**
```bash
# Local development
curl http://localhost:3001/api/health

# Production
curl https://your-api.railway.app/api/health
```

**2. Check logs:**
```bash
# Railway
railway logs

# Docker
docker-compose logs backend

# Local
# Check terminal where server is running
```

**3. Restart backend:**
```bash
# Docker
docker-compose restart backend

# Railway
# Redeploy in dashboard

# Local
# Ctrl+C and restart: node server/api.js
```

---

## Performance Issues

### Slow calculations

**Symptoms:**
- Calculations take > 1 second
- UI freezes during calculation
- Browser becomes unresponsive

**Solutions:**

**1. Use Web Workers:**
```typescript
// workers/calculation.worker.ts
self.onmessage = (e) => {
  const result = calculateDiveProfile(e.data);
  self.postMessage(result);
};

// In component
const worker = new Worker(
  new URL('../workers/calculation.worker.ts', import.meta.url)
);

worker.postMessage(parameters);
worker.onmessage = (e) => {
  profile.value = e.data;
};
```

**2. Optimize algorithm:**
```typescript
// Cache repeated calculations
const mValueCache = new Map();

function getMValue(compartment: number, depth: number): number {
  const key = `${compartment}-${depth}`;
  if (mValueCache.has(key)) {
    return mValueCache.get(key);
  }
  
  const value = calculateMValue(compartment, depth);
  mValueCache.set(key, value);
  return value;
}
```

**3. Reduce calculation frequency:**
```typescript
import { debounce } from 'lodash-es';

const calculate = debounce((params) => {
  profile.value = calculateDiveProfile(params);
}, 300);
```

---

### Slow page load

**Symptoms:**
- Initial page load takes > 3 seconds
- Large bundle size
- Slow network requests

**Solutions:**

**1. Code splitting:**
```typescript
// router/index.ts
const routes = [
  {
    path: '/calculator',
    component: () => import('../views/CalculatorPage.vue')
  }
];
```

**2. Optimize images:**
```bash
npm install vite-plugin-imagemin -D
```

```typescript
// vite.config.ts
import viteImagemin from 'vite-plugin-imagemin';

export default defineConfig({
  plugins: [
    viteImagemin({
      gifsicle: { optimizationLevel: 7 },
      optipng: { optimizationLevel: 7 },
      mozjpeg: { quality: 80 }
    })
  ]
});
```

**3. Enable compression:**
```javascript
// server/api.js
const compression = require('compression');
app.use(compression());
```

**4. Use CDN for assets:**
```html
<link rel="preconnect" href="https://cdn.example.com">
```

---

## Browser-Specific Issues

### Safari issues

**Symptoms:**
- Features work in Chrome but not Safari
- Date/time issues
- LocalStorage problems

**Solutions:**

**1. Use compatible date formats:**
```typescript
// ❌ May fail in Safari
new Date('2026-01-19 11:00:00')

// ✅ Works in all browsers
new Date('2026-01-19T11:00:00Z')
```

**2. Check for Safari-specific bugs:**
```typescript
const isSafari = /^((?!chrome|android).)*safari/i.test(navigator.userAgent);

if (isSafari) {
  // Safari-specific workaround
}
```

---

### Internet Explorer (not supported)

**Symptoms:**
- App doesn't work in IE
- Syntax errors

**Solution:**
Internet Explorer is not supported. Please use a modern browser:
- Chrome
- Firefox
- Safari
- Edge

---

## Docker Issues

### Container won't start

**Symptoms:**
- `docker-compose up` fails
- Container exits immediately
- Port binding errors

**Solutions:**

**1. Check logs:**
```bash
docker-compose logs
```

**2. Verify ports are available:**
```bash
# Check if port is in use
netstat -an | grep LISTEN | grep 80
netstat -an | grep LISTEN | grep 3001
```

**3. Rebuild images:**
```bash
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

**4. Check environment variables:**
```bash
docker-compose config
```

---

### Volume permission issues

**Symptoms:**
- Cannot write to volume
- Permission denied errors
- Data not persisting

**Solutions:**

**1. Fix volume permissions:**
```bash
docker-compose down
docker volume rm decompression-calculator_diver-data
docker-compose up -d
```

**2. Check Dockerfile user:**
```dockerfile
# Dockerfile.backend
USER node
```

**3. Set correct ownership:**
```bash
docker-compose exec backend chown -R node:node /app/data
```

---

## Getting More Help

### Diagnostic Information

When reporting issues, include:

```bash
# System info
node --version
npm --version
git --version

# Browser info
# Open browser console and run:
navigator.userAgent

# Package versions
npm list --depth=0

# Error logs
# Copy from browser console or terminal
```

### Where to Get Help

1. **Check documentation:**
   - [User Guide](User-Guide)
   - [Developer Guide](Developer-Guide)
   - [FAQ](FAQ)

2. **Search existing issues:**
   - [GitHub Issues](../../issues)

3. **Ask the community:**
   - [GitHub Discussions](../../discussions)

4. **Report a bug:**
   - [New Issue](../../issues/new)

---

**Previous**: [FAQ](FAQ) - Frequently asked questions

**Home**: [Wiki Home](Home) - Back to wiki home