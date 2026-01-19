# 🚀 Getting Started

This guide will help you get the Decompression Calculator up and running on your local machine.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (version 18 or higher)
  - Download from [nodejs.org](https://nodejs.org/)
  - Verify installation: `node --version`
- **npm** (comes with Node.js) or **yarn**
  - Verify installation: `npm --version`
- **Git** (for cloning the repository)
  - Download from [git-scm.com](https://git-scm.com/)

## 📥 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/decompression-calculator.git
cd decompression-calculator
```

### Step 2: Install Dependencies

```bash
npm install
```

This will install all required packages including:
- Vue 3 and related libraries
- TypeScript
- Vite build tool
- Carbon Design System
- Chart.js
- And more...

### Step 3: Start the Development Server

```bash
npm run dev
```

The application will start on `http://localhost:5173`

### Step 4: Open in Browser

Navigate to `http://localhost:5173` in your web browser. You should see the Decompression Calculator home page.

## 🐳 Docker Installation (Alternative)

If you prefer using Docker:

### Prerequisites
- Docker (version 20.10+)
- Docker Compose (version 2.0+)

### Quick Start

```bash
cd Container
docker-compose up -d
```

Access the application at `http://localhost`

For detailed Docker instructions, see the [Docker Setup](Docker-Setup) guide.

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory (optional for development):

```bash
cp .env.example .env
```

Available variables:
```env
# API Configuration
VITE_API_URL=http://localhost:3001

# Weather Service (optional)
VITE_WEATHER_API_KEY=your_api_key_here

# Encryption (optional)
VITE_ENCRYPTION_KEY=your_encryption_key_here
```

### Backend API (Optional)

To run the backend API locally:

```bash
# Install backend dependencies
npm install

# Start the API server
node server/api.js
```

The API will run on `http://localhost:3001`

## ✅ Verify Installation

### 1. Check the Home Page
- Navigate to `http://localhost:5173`
- You should see the welcome page with navigation

### 2. Test the Calculator
- Click on "Calculator" in the navigation
- Enter dive parameters:
  - Depth: 30 meters
  - Time: 25 minutes
  - Gas: Air
- Click "Calculate"
- You should see the dive profile and decompression schedule

### 3. Check Language Switching
- Click the language switcher (EN/FR)
- Interface should change language

## 🎯 Next Steps

Now that you have the application running:

1. **[User Guide](User-Guide)** - Learn how to use all features
2. **[Algorithm Details](Algorithm-Details)** - Understand the calculations
3. **[Developer Guide](Developer-Guide)** - Start contributing

## 📦 Available Scripts

### Development

```bash
# Start development server with hot reload
npm run dev

# Type checking
npm run type-check

# Lint code
npm run lint
```

### Production

```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

### Testing

```bash
# Run unit tests (when available)
npm run test

# Run tests with coverage
npm run test:coverage
```

## 🔍 Project Structure

```
decompression-calculator/
├── src/
│   ├── components/       # Vue components
│   │   ├── calculator/   # Calculator-specific components
│   │   ├── common/       # Shared components
│   │   └── visualizations/ # Charts and graphs
│   ├── utils/            # Utility functions
│   │   ├── buhlmann/     # Bühlmann algorithm
│   │   ├── rgbm/         # RGBM algorithm
│   │   └── vpmb/         # VPM-B algorithm
│   ├── types/            # TypeScript type definitions
│   ├── stores/           # Pinia state stores
│   ├── views/            # Page components
│   ├── i18n/             # Internationalization
│   └── router/           # Vue Router configuration
├── server/               # Backend API
├── public/               # Static assets
└── Container/            # Docker configuration
```

## 🐛 Troubleshooting

### Port Already in Use

If port 5173 is already in use:

```bash
# Kill the process using the port (Linux/Mac)
lsof -ti:5173 | xargs kill -9

# Or use a different port
npm run dev -- --port 3000
```

### Dependencies Installation Fails

```bash
# Clear npm cache
npm cache clean --force

# Remove node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Build Errors

```bash
# Clear Vite cache
rm -rf node_modules/.vite

# Rebuild
npm run build
```

### Module Not Found Errors

Ensure you're using Node.js 18 or higher:
```bash
node --version
```

If using an older version, upgrade Node.js.

## 💡 Tips for Beginners

### First Time with Vue?
- Check out the [Vue 3 Documentation](https://vuejs.org/)
- Learn about [Composition API](https://vuejs.org/guide/extras/composition-api-faq.html)

### First Time with TypeScript?
- Review [TypeScript Basics](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
- The project uses strict type checking

### First Time with Vite?
- Vite provides instant server start and fast HMR
- Learn more at [vitejs.dev](https://vitejs.dev/)

## 🔐 Security Note

For development:
- The default configuration is suitable for local development
- No sensitive data is stored by default

For production:
- See [Security Best Practices](Security-Best-Practices)
- Configure proper environment variables
- Enable HTTPS

## 📱 Mobile Development

To test on mobile devices:

1. Find your local IP address:
   ```bash
   # Linux/Mac
   ifconfig | grep "inet "
   
   # Windows
   ipconfig
   ```

2. Start the dev server with host flag:
   ```bash
   npm run dev -- --host
   ```

3. Access from mobile: `http://YOUR_IP:5173`

## 🌐 Browser Support

The application supports:
- ✅ Chrome/Edge (latest 2 versions)
- ✅ Firefox (latest 2 versions)
- ✅ Safari (latest 2 versions)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 📚 Additional Resources

- [Vue 3 Documentation](https://vuejs.org/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Carbon Design System](https://carbondesignsystem.com/)

## 🆘 Need Help?

- Check the [FAQ](FAQ) for common questions
- Visit [Troubleshooting](Troubleshooting) for solutions
- Open an issue on [GitHub](../../issues)

---

**Next**: [User Guide](User-Guide) - Learn how to use the calculator

**Previous**: [Home](Home) - Back to wiki home