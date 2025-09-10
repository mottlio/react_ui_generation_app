# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Development
- `npm run dev` - Start development server with Turbopack
- `npm run dev:daemon` - Start dev server in background, logs to logs.txt
- `npm run build` - Build for production
- `npm run start` - Start production server

### Database
- `npm run setup` - Install dependencies, generate Prisma client, run migrations
- `npm run db:reset` - Reset database (force migrate reset)

### Testing & Quality
- `npm test` - Run tests with Vitest
- `npm run lint` - Run ESLint

## Architecture

This is an AI-powered React component generator built with:

### Core Stack
- **Next.js 15** with App Router and Turbopack
- **React 19** with TypeScript
- **Tailwind CSS v4** for styling
- **Prisma** with SQLite for data persistence
- **Anthropic Claude** via Vercel AI SDK for component generation

### Key Architecture Concepts

#### Virtual File System
- Components are generated into a virtual file system (`src/lib/file-system.ts`)
- No actual files are written to disk during generation
- `VirtualFileSystem` class manages in-memory file operations
- Files are serialized/deserialized for persistence via database

#### AI Integration
- Chat interface powered by `@ai-sdk/react` and Vercel AI SDK
- API route at `/api/chat` handles AI interactions
- Custom tools: `file-manager` and `str-replace` for file operations
- JSX transformation via Babel for live preview (`src/lib/transform/jsx-transformer.ts`)

#### Context Architecture
- `ChatProvider` manages AI conversation state
- `FileSystemProvider` manages virtual file operations
- Both contexts work together for real-time component generation

#### Database Schema
- `User` model for authentication
- `Project` model stores serialized messages and file data as JSON
- Anonymous users supported (userId can be null)

### Directory Structure
```
src/
├── app/                 # Next.js App Router pages
├── components/          # React components
│   ├── auth/           # Authentication forms
│   ├── chat/           # Chat interface components
│   ├── editor/         # Code editor and file tree
│   ├── preview/        # Component preview frame
│   └── ui/             # Reusable UI components (shadcn/ui style)
├── lib/
│   ├── contexts/       # React contexts for state management
│   ├── tools/          # AI tools (file-manager, str-replace)
│   ├── transform/      # JSX transformation utilities
│   └── prompts/        # AI generation prompts
├── actions/            # Server actions for database operations
└── generated/prisma/   # Generated Prisma client (custom output path)
```

### Development Notes
- Uses path alias `@/*` pointing to `src/*`
- Prisma client generated to `src/generated/prisma/` (not default location)
- Environment variable `ANTHROPIC_API_KEY` optional (falls back to static code generation)
- Tests use Vitest with jsdom environment
- Monaco Editor integration for code editing
- Live preview uses iframe sandboxing
- Use comments sparingly. Only comment complex code.