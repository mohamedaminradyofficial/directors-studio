# AI Film Production Assistant

## Overview

This is an Arabic-language AI-powered film production assistant application designed to help directors and filmmakers analyze scripts, plan scenes, manage characters, and organize shot compositions. The application provides intelligent assistance throughout the film production workflow, from initial script analysis to detailed shot planning.

The platform uses Google's Gemini AI to automatically analyze uploaded scripts, extract scenes and characters, suggest camera angles and shot compositions, and provide conversational assistance for production decisions.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript using Vite as the build tool

**UI Framework**: Shadcn/ui component library built on Radix UI primitives with Tailwind CSS for styling

**Design System**: Material Design principles adapted for Arabic RTL (right-to-left) layout with custom Arabic typography using Tajawal, Cairo, and IBM Plex Sans Arabic fonts

**State Management**: 
- TanStack Query (React Query) for server state management and caching
- Simple in-memory store with localStorage fallback for current project tracking
- No complex global state management - relies on React Query's caching layer

**Routing**: Wouter for lightweight client-side routing

**Key UI Patterns**:
- RTL layout throughout the application
- Arabic-first interface with comprehensive support for Arabic typography
- Dark/light theme support with theme persistence
- Responsive sidebar navigation
- Component-based architecture with shadcn/ui components

### Backend Architecture

**Runtime**: Node.js with Express.js server

**Language**: TypeScript with ES modules

**API Pattern**: RESTful API with JSON responses

**Server Structure**:
- `server/index.ts` - Main Express server setup with request logging middleware
- `server/routes.ts` - API route definitions and handlers
- `server/gemini.ts` - Google Gemini AI integration layer
- `server/storage.ts` - Data storage abstraction with in-memory implementation

**Storage Layer**:
- Interface-based storage abstraction (`IStorage`)
- In-memory storage implementation (`MemStorage`) using Map data structures
- Designed to be swappable with database implementation (Drizzle ORM schema prepared)

**File Upload**: Multer middleware for handling script file uploads

### Data Storage Solutions

**Prepared ORM**: Drizzle ORM configured with PostgreSQL dialect

**Schema Definition**: Located in `shared/schema.ts` with tables for:
- Users (authentication placeholder)
- Projects (film production projects)
- Scenes (individual scenes from scripts)
- Characters (character information)
- Shots (camera shot planning)

**Current Implementation**: In-memory Map-based storage for development

**Migration Strategy**: Drizzle Kit configured for database migrations with schema push capability

**Data Models**:
- UUID-based primary keys
- Timestamp tracking for created/updated dates
- JSON fields for flexible AI-generated data storage
- Cascading deletes for project-related entities

### External Dependencies

**AI Service**: Google Gemini AI (via @google/genai SDK)
- Script analysis and scene extraction
- Character identification
- Shot composition suggestions
- Conversational AI assistant for production guidance
- Uses Gemini 2.5 Pro model with JSON-structured responses

**Database** (Prepared): 
- Neon Database serverless PostgreSQL (@neondatabase/serverless)
- Connect-pg-simple for session storage (configured but not actively used)

**UI Component Library**: 
- Radix UI primitives for accessible, unstyled components
- Shadcn/ui design system with custom theming
- Tailwind CSS for utility-first styling

**Build Tools**:
- Vite for frontend bundling and dev server
- esbuild for server-side bundling
- TypeScript compiler for type checking

**Development Tools**:
- Replit-specific plugins for dev experience (cartographer, dev banner, runtime error overlay)
- HMR (Hot Module Replacement) via Vite
- React Fast Refresh for component updates

**Form Handling**: React Hook Form with Zod schema validation

**Date Utilities**: date-fns for date manipulation

**File Upload**: Multer for multipart form data handling

**Session Management**: Express-session infrastructure (prepared but authentication not fully implemented)

**Key Integration Points**:
- Gemini API requires GEMINI_API_KEY environment variable
- Database requires DATABASE_URL environment variable
- File uploads stored temporarily in `uploads/` directory