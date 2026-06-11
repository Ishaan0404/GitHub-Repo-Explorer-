# GitHub Repo Explorer

A full-stack application to search GitHub profiles and explore repositories with an intuitive interface. The backend proxies the GitHub API with intelligent caching and error handling, while the frontend provides a responsive React experience.

![React](https://img.shields.io/badge/React-18.3-blue?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-18+-green?logo=node.js)
![Express](https://img.shields.io/badge/Express-4.21-black?logo=express)
![Vite](https://img.shields.io/badge/Vite-5.4-purple?logo=vite)

## 🎯 Features

- **Profile Search**: Search for any GitHub user and view their public profile
- **Repository Browser**: Browse user repositories with sorting and pagination
- **Smart Sorting**: Sort repositories by:
  - Stars (most popular)
  - Name (alphabetical)
  - Last Updated (most recent)
- **Server-Side Caching**: Reduce API calls with intelligent TTL-based caching
- **Recent Searches**: Track and reuse recent searches
- **Error Handling**: User-friendly error messages and network error handling
- **Loading States**: Skeleton screens for better UX during data fetching
- **Accessibility**: ARIA labels and semantic HTML for screen reader support
- **Rate Limit Protection**: Optional GitHub token support to increase API limits from 60 to 5000 req/hour
- **Pagination**: Navigate through large repository lists efficiently

## 🏗️ Architecture

### Frontend (React + Vite)
- **Location**: `client/`
- **Build Tool**: Vite for fast development and optimized production builds
- **State Management**: React hooks with custom hooks for data fetching
- **Styling**: CSS with responsive design
- **Components**:
  - `SearchBar`: User input for GitHub usernames
  - `ProfileCard`: Display user profile information
  - `RepoList`: Paginated repository listing
  - `LanguageBar`: Language breakdown visualization
  - `Skeletons`: Loading state UI
  - `SortControl`: Repository sorting options
  - `ErrorState`: Error message display
  - `WelcomeState`: Initial welcome screen
  - `RecentSearches`: Quick access to previous searches

### Backend (Express.js)
- **Location**: `server/`
- **Framework**: Express.js with ES modules
- **Caching**: TTL-based in-memory cache (`TtlCache` class)
- **Error Handling**: Centralized error middleware
- **CORS**: Configured for frontend origin
- **Health Check**: `/api/health` endpoint for uptime monitoring

### API Routes
```
GET /api/health                      - Health check
GET /api/github/users/:username      - Get user profile
GET /api/github/users/:username/repos - Get paginated, sorted repos
```

## 📦 Tech Stack

### Frontend
- **React 18.3**: UI library
- **Vite 5.4**: Build tool and dev server
- **ES6+**: Modern JavaScript

### Backend
- **Node.js 18+**: Runtime
- **Express 4.21**: Web framework
- **CORS**: Cross-origin resource sharing
- **Dotenv**: Environment variable management

### Testing
- **Vitest**: Unit testing framework
- **Supertest**: HTTP assertion library
- **React Testing**: Component testing (if added)

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ installed
- npm or yarn package manager
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ishaan-rana-main
   ```

2. **Install dependencies** (monorepo workspace)
   ```bash
   npm install
   ```

3. **Create `.env` files**

   **Server (`server/.env`)**:
   ```
   # Server port (default: 4000)
   PORT=4000
   
   # Client origin for CORS (required for production)
   CLIENT_ORIGIN=http://localhost:5173
   
   # GitHub API token (optional, increases rate limit)
   GITHUB_TOKEN=your_github_token_here
   
   # Cache TTL in milliseconds (default: 60000)
   CACHE_TTL_MS=60000
   ```

   **Client (`client/.env`)**:
   ```
   # API base URL (production backend URL)
   VITE_API_BASE_URL=http://localhost:4000
   ```

## 💻 Development

### Run Both Frontend and Backend
```bash
npm run dev
```
This uses `concurrently` to run:
- Backend: http://localhost:4000
- Frontend: http://localhost:5173

### Run Individually
```bash
# Frontend only
npm run dev:client

# Backend only
npm run dev:server
```

### Build for Production
```bash
npm run build
```
Builds the React frontend to `client/dist/`

### Start Production Server
```bash
npm start
```

## 🧪 Testing

```bash
# Run all tests
npm run test

# Watch mode
npm run test:watch
```

Tests include:
- Cache functionality (`cache.test.js`)
- GitHub service integration (`githubService.test.js`)
- Route handlers (`github.test.js`)

## 📊 API Documentation

### Get User Profile
```
GET /api/github/users/:username

Response:
{
  "user": {
    "login": "octocat",
    "name": "The Octocat",
    "avatar_url": "https://...",
    "bio": "There once was...",
    "location": "San Francisco",
    "followers": 3938,
    "following": 9,
    "public_repos": 2,
    ...
  }
}
```

### Get User Repositories
```
GET /api/github/users/:username/repos?sort=updated&page=1&perPage=30

Query Parameters:
- sort: "updated" | "stars" | "name" (default: "updated")
- page: page number, 1-based (default: 1)
- perPage: items per page, max 100 (default: 30)

Response:
{
  "repos": [...],
  "pagination": {
    "page": 1,
    "perPage": 30,
    "total": 42,
    "totalPages": 2
  },
  "sort": "updated"
}
```

### Health Check
```
GET /api/health

Response:
{ "status": "ok" }
```

## 🌐 Deployment

### Deploy Frontend to Vercel

1. **Connect your repository to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New" → "Project"
   - Import your Git repository

2. **Configure build settings**
   - **Framework**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `client/dist`
   - **Install Command**: `npm install`

3. **Add Environment Variables**
   In Vercel Project Settings → Environment Variables:
   ```
   VITE_API_BASE_URL=https://your-backend-url.com
   ```

4. **Deploy**
   - Vercel auto-deploys on push to main branch
   - Or manually deploy via Vercel CLI:
   ```bash
   npm i -g vercel
   vercel --prod
   ```

### Deploy Backend to Render

The project includes `render.yaml` for automated backend deployment.

1. **Push your code to GitHub**

2. **Connect to Render**
   - Go to [render.com](https://render.com)
   - Click "New" → "Blueprint"
   - Select your repository
   - Choose the branch to deploy from

3. **Set Environment Variables**
   Render will prompt for:
   - `CLIENT_ORIGIN`: Your deployed Vercel frontend URL (e.g., `https://your-app.vercel.app`)
   - `GITHUB_TOKEN`: (Optional) Your GitHub personal access token

4. **Deploy**
   - Render auto-deploys on push
   - Uses the `render.yaml` configuration

### Environment Variables for Production

**Backend (Render)**:
```
PORT=4000 (set automatically)
CLIENT_ORIGIN=https://your-app.vercel.app
GITHUB_TOKEN=ghp_xxxxxxxxxxxx (optional)
CACHE_TTL_MS=60000
```

**Frontend (Vercel)**:
```
VITE_API_BASE_URL=https://your-backend.onrender.com
```

## 🔑 Getting a GitHub Token

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Click "Generate new token" → "Generate new token (classic)"
3. No scopes needed (reading public data only)
4. Copy the token and set as `GITHUB_TOKEN` environment variable

This increases your rate limit from 60 to 5000 requests/hour.

## 📁 Project Structure

```
.
├── client/                          # React frontend
│   ├── src/
│   │   ├── App.jsx                 # Main app component
│   │   ├── main.jsx                # Entry point
│   │   ├── index.css               # Global styles
│   │   ├── api/
│   │   │   └── githubApi.js        # Backend API client
│   │   ├── components/             # React components
│   │   ├── hooks/                  # Custom React hooks
│   │   └── utils/                  # Utility functions
│   ├── index.html
│   ├── vite.config.js
│   ├── vercel.json                 # Vercel deployment config
│   └── package.json
│
├── server/                          # Express backend
│   ├── src/
│   │   ├── app.js                  # Express app setup
│   │   ├── index.js                # Server entry point
│   │   ├── config.js               # Configuration management
│   │   ├── cache.js                # TTL cache implementation
│   │   ├── errors.js               # Error classes
│   │   ├── middleware/
│   │   │   └── errorHandler.js     # Global error handling
│   │   ├── routes/
│   │   │   └── github.js           # API routes
│   │   ├── services/
│   │   │   └── githubService.js    # GitHub API service
│   │   ├── utils/
│   │   │   └── repos.js            # Repository utilities
│   │   ├── cache.test.js
│   │   ├── github.test.js
│   │   └── githubService.test.js
│   └── package.json
│
├── render.yaml                      # Render deployment config
├── package.json                     # Root workspace config
└── README.md                        # This file
```

## 🔄 Data Flow

1. **User searches** in React frontend
2. **Frontend calls** `/api/github/users/:username` on backend
3. **Backend checks cache** for recent data
4. **If cached**: Returns cached response
5. **If not cached**: Calls GitHub API, caches result, returns response
6. **Frontend displays** user profile and repositories

## ⚙️ Configuration

All configuration is centralized in `server/src/config.js`:

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | 4000 | Server port |
| `CLIENT_ORIGIN` | http://localhost:5173 | CORS allowed origins |
| `GITHUB_TOKEN` | (empty) | GitHub API token |
| `CACHE_TTL_MS` | 60000 | Cache expiration time (ms) |

## 🛠️ Troubleshooting

### "Cannot find module" errors
```bash
# Ensure all dependencies are installed
npm install

# Clean install
rm -rf node_modules package-lock.json
npm install
```

### CORS errors in browser
- Ensure `CLIENT_ORIGIN` environment variable matches your frontend URL
- In development, should be `http://localhost:5173`

### 404 on user searches
- Verify backend is running on configured port
- Check `VITE_API_BASE_URL` is set correctly in frontend
- Verify GitHub username exists and is public

### Rate limit exceeded
- Set `GITHUB_TOKEN` environment variable with a valid token
- Check cache `TTL_MS` settings (higher = fewer API calls)

## 📝 Environment Files Reference

### `.env` (Server)
```env
# Server Configuration
PORT=4000
NODE_ENV=development

# CORS Configuration
CLIENT_ORIGIN=http://localhost:5173,https://my-app.vercel.app

# GitHub Integration
GITHUB_TOKEN=
CACHE_TTL_MS=60000
```

### `.env` (Client)
```env
# API Configuration
VITE_API_BASE_URL=http://localhost:4000
```

## 🤝 Contributing

1. Create a feature branch: `git checkout -b feature/my-feature`
2. Commit changes: `git commit -m 'Add my feature'`
3. Push to branch: `git push origin feature/my-feature`
4. Open a pull request

## 📄 License

This project is open source and available under the MIT License.

## 🔗 Useful Links

- [GitHub API Documentation](https://docs.github.com/en/rest)
- [React Documentation](https://react.dev)
- [Express.js Guide](https://expressjs.com)
- [Vite Documentation](https://vitejs.dev)
- [Vercel Documentation](https://vercel.com/docs)
- [Render Documentation](https://render.com/docs)

---

**Built with ❤️ by Ishaan Rana**
