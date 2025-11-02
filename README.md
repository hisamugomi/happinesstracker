# Fullstack Next.js Todo App with Supabase

A simple fullstack application built with Next.js, TypeScript, Tailwind CSS, and Supabase.

## Features

- ✅ Next.js 15 with App Router
- ✅ TypeScript
- ✅ Tailwind CSS
- ✅ Supabase integration
- ✅ API routes for backend functionality
- ✅ Real-time todo management

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Set up Supabase

1. Go to [supabase.com](https://supabase.com) and create a new project
2. Wait for the project to be set up
3. Go to Settings > API in your Supabase dashboard
4. Copy your project URL and anon key

### 3. Configure Environment Variables

Update the `.env.local` file with your Supabase credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 4. Set up Database Schema

In your Supabase dashboard:

1. Go to the SQL Editor
2. Run this SQL to create the todos table:

```sql
CREATE TABLE todos (
  id SERIAL PRIMARY KEY,
  text TEXT NOT NULL,
  completed BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 5. Run the Application

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## API Routes

- `GET /api/todos` - Fetch all todos
- `POST /api/todos` - Create a new todo

## Project Structure

```
src/
├── app/
│   ├── api/todos/
│   │   └── route.ts      # API routes for todos
│   ├── page.tsx          # Main page component
│   └── layout.tsx        # Root layout
├── lib/
│   └── supabase.ts       # Supabase client configuration
```

## Technologies Used

- **Frontend**: Next.js, React, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes (Node.js)
- **Database**: Supabase (PostgreSQL)
- **Deployment**: Ready for Vercel, Netlify, or any Node.js hosting
