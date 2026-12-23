# Resume AI Analyzer & Job Matcher

AI-powered resume analysis and job matching platform built with Next.js 16, Supabase, and Google Gemini.

## Features

1. **Authentication & User Scope**
   - Email and password through Supabase Auth
   - Demo mode that accepts any login when Supabase is not configured

2. **Resume Management (Upload Screen)**
   - PDF drag-and-drop upload
   - Text extraction on the server

3. **Job Discovery (Find Jobs Screen)**
   - Search by keyword and location
   - Real-time job listings via Firecrawl API
   - Display results in designed cards

4. **AI Resume Analysis**
   - Split-screen comparison of resume vs job description
   - Match score percentage and missing keywords
   - AI-powered rewrite suggestions

## Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript, Tailwind CSS v4
- **Backend**: Next.js API Routes
- **Database**: Supabase (PostgreSQL, Auth, Storage)
- **AI**: Google Gemini API
- **Job Scraping**: Firecrawl API

## Getting Started

### Prerequisites

- Node.js 20+
- npm or pnpm
- Supabase account
- Google Gemini API key
- Firecrawl API key (optional)

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables in `.env.local`:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   GOOGLE_GEMINI_API_KEY=your_gemini_api_key
   FIRECRAWL_API_KEY=your_firecrawl_api_key
   ```

4. Run the development server:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000)

## Project Structure

```
src/
├── app/
│   ├── api/                 # API routes
│   ├── dashboard/
│   │   ├── upload/          # Resume upload page
│   │   ├── find-jobs/       # Job search page
│   │   └── analysis/        # Resume analysis page
│   ├── login/ and register/ # Sign-in pages
│   ├── globals.css          # Global styles
│   ├── layout.tsx           # Root layout
│   └── page.tsx             # Home page
└── lib/
    ├── supabaseClient.ts    # Supabase client and helpers
    ├── firecrawl.ts         # Job search
    └── gemini.ts            # Google Gemini AI helpers
```

## Design System

The application uses a brutalist-minimalist aesthetic with the following design tokens:

### Colors
- Background Primary: #F9F5EA (cream)
- Background Secondary: #F5E6CF (tan)
- Text Primary: #000000
- Accent Gold: #FFD99E
- Accent Red: #F75756
- Accent Green: #2B9064

### Typography
- Font: Intel One Mono (monospace)
- Sizes: 12px, 14px, 18px, 20px, 22px, 24px, 28px, 30px, 34px

## Database Schema (planned)

The app does not read or write these tables yet.

### Tables
- `profiles` - User profiles with resume text
- `resumes` - Resume file metadata
- `job_matches` - Saved job matches with analysis

## API Routes

- `POST /api/upload` - Upload resume PDF
- `POST /api/analyze` - Analyze resume against job description
- `POST /api/jobs/search` - Search jobs via Firecrawl
- `POST /api/auth/login` and `POST /api/auth/register` - Sign in and sign up

## License

MIT