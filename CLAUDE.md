# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It uses Claude AI (via Anthropic API) to generate React components in real-time within a virtual file system, displaying them in an interactive preview pane.

## Development Commands

### Setup
```bash
npm run setup
```
Installs dependencies, generates Prisma client, and runs database migrations.

### Running the App
```bash
npm run dev           # Start development server with Turbopack
npm run dev:daemon    # Start dev server in background, logs to logs.txt
npm run build         # Build for production
npm run start         # Start production server
```

### Testing
```bash
npm test              # Run all tests with Vitest
```

### Database
```bash
npx prisma generate              # Regenerate Prisma client after schema changes
npx prisma migrate dev           # Create and apply new migration
npm run db:reset                 # Reset database (WARNING: deletes all data)
npx prisma studio                # Open Prisma Studio GUI
```

### Linting
```bash
npm run lint          # Run ESLint
```

## Architecture

### Virtual File System

The core of UIGen is the **VirtualFileSystem** (`src/lib/file-system.ts`), which maintains all generated files in memory rather than writing to disk. This is critical to understand:

- All component files exist only in memory as a Map structure
- Files are serialized to JSON and stored in the database (Prisma `Project.data` field)
- The virtual FS supports standard file operations: create, read, update, delete, rename
- Paths are normalized with leading slashes (e.g., `/App.jsx`)

### Context Architecture

The app uses a dual-context pattern with React Context:

1. **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`)
   - Wraps the VirtualFileSystem class
   - Provides file operations (CRUD) to components
   - Handles tool calls from AI responses
   - Triggers UI refreshes on file changes via `refreshTrigger`

2. **ChatContext** (`src/lib/contexts/chat-context.tsx`)
   - Manages AI chat using Vercel AI SDK (`useChat` hook)
   - Sends VirtualFileSystem state with each message
   - Intercepts tool calls and forwards to FileSystemContext
   - Tracks anonymous user work for persistence prompts

### AI Tool System

The AI uses two custom tools defined in `src/lib/tools/`:

1. **str_replace_editor** (`str-replace.ts`)
   - Commands: `view`, `create`, `str_replace`, `insert`
   - Used by AI to read, create, and edit files
   - Works with VirtualFileSystem instance

2. **file_manager** (`file-manager.ts`)
   - Commands: `rename`, `delete`
   - Used by AI to manage file structure
   - Supports moving files and recursive directory operations

### JSX Transformation & Preview

The preview system (`src/components/preview/PreviewFrame.tsx`) works as follows:

1. **Transform** (`src/lib/transform/jsx-transformer.ts`):
   - Babel transforms JSX/TSX to JavaScript in the browser
   - Creates blob URLs for each transformed file
   - Generates an import map mapping file paths to blob URLs
   - Handles `@/` import alias (points to root `/`)
   - Extracts and collects CSS imports
   - Provides syntax error reporting with file paths

2. **Preview**:
   - Generates complete HTML document with import map
   - Loads React from esm.sh CDN
   - Uses iframe with `srcdoc` for isolation
   - Entry point is `/App.jsx` (or `/index.jsx` as fallback)
   - Includes Tailwind CSS via CDN
   - Displays syntax errors inline if transformation fails

### Database Schema

Uses Prisma with SQLite (location: `prisma/dev.db`):

- **User**: Email/password authentication (bcrypt hashed)
- **Project**: Stores project name, messages (JSON), and file data (JSON)
  - `messages`: Array of chat messages
  - `data`: Serialized VirtualFileSystem state
  - `userId`: Optional (supports anonymous users)

Prisma client is generated to: `src/generated/prisma`

### Authentication

JWT-based auth system (`src/lib/auth.ts`):
- Uses `jose` library for JWT operations
- Session tokens stored in HTTP-only cookies
- Anonymous users can create projects (userId is null)
- Tracks anonymous work to prompt for sign-up

### Mock Provider

When no `ANTHROPIC_API_KEY` is set, the app uses a **MockLanguageModel** (`src/lib/provider.ts`) that:
- Returns static pre-generated components (Counter, ContactForm, Card)
- Simulates multi-step tool calling
- Provides a demo experience without API costs
- Limits to 4 steps to prevent repetition

## Important Patterns

### Import Alias
All local imports use the `@/` alias pointing to the project root:
```typescript
import { FileNode } from '@/lib/file-system';
import Counter from '@/components/Counter';
```

### AI System Prompt
The generation prompt (`src/lib/prompts/generation.tsx`) enforces:
- Every project must have `/App.jsx` as default export
- Use Tailwind CSS classes, not inline styles
- No HTML files (App.jsx is the entry point)
- All imports use `@/` alias for local files
- Projects operate on root route of virtual FS

### File Operations Flow
1. AI generates tool call → ChatContext intercepts
2. ChatContext forwards to FileSystemContext.handleToolCall
3. FileSystemContext executes on VirtualFileSystem
4. refreshTrigger increments, causing re-renders
5. PreviewFrame detects change and rebuilds preview

### Anonymous Work Tracking
When user is not authenticated, messages and files are stored in localStorage (`src/lib/anon-work-tracker.ts`). This allows prompting users to sign up without losing their work.

## Testing

Tests use Vitest with React Testing Library. Test files are located alongside source files with `__tests__` directories:
- `src/components/chat/__tests__/`
- `src/lib/contexts/__tests__/`
- `src/lib/transform/__tests__/`

## Tech Stack Summary

- **Framework**: Next.js 15 (App Router), React 19
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **Database**: Prisma + SQLite
- **AI**: Anthropic Claude (Haiku 4.5) via Vercel AI SDK
- **UI Components**: Radix UI primitives
- **Code Editor**: Monaco Editor
- **Testing**: Vitest + React Testing Library
- **Build**: Turbopack (Next.js dev server)

## Key Files Reference

- `src/app/api/chat/route.ts` - AI streaming endpoint
- `src/lib/file-system.ts` - Virtual file system implementation
- `src/lib/transform/jsx-transformer.ts` - Babel transformation logic
- `src/components/preview/PreviewFrame.tsx` - Live preview rendering
- `src/app/[projectId]/page.tsx` - Main project workspace
- `prisma/schema.prisma` - Database schema
