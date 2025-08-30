# Overview

This is a Turkish cooking game application built with a modern React frontend and Express backend. The game teaches users to cook desserts through step-by-step interactive tutorials with timed cooking stages, ingredient selection, and scoring systems. Players can learn various Turkish dessert recipes like chocolate cake through an engaging, gamified cooking experience with audio feedback and visual progress tracking.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript and Vite for fast development and building
- **Styling**: Tailwind CSS with custom design system using CSS variables for theming
- **UI Components**: Radix UI primitives with custom styled components for accessibility and consistency
- **State Management**: Zustand stores for game state, audio controls, and cooking progress
- **3D Graphics**: React Three Fiber ecosystem (@react-three/fiber, @react-three/drei) for potential 3D cooking visualizations
- **Routing**: File-based routing with custom 404 handling
- **Query Management**: TanStack Query for server state management and API interactions

## Backend Architecture
- **Framework**: Express.js server with TypeScript support
- **Build System**: ESBuild for production bundling with Node.js target
- **Development**: TSX for TypeScript execution in development
- **Storage Interface**: Abstract IStorage interface with MemStorage implementation for user data
- **API Design**: RESTful endpoints under `/api` prefix with centralized route registration
- **Development Server**: Vite integration for HMR and asset serving during development

## Data Storage Solutions
- **Database**: PostgreSQL configured with Drizzle ORM
- **Schema Management**: Drizzle Kit for migrations and schema management
- **Connection**: Neon Database serverless PostgreSQL adapter
- **Schema Definition**: Shared schema definitions between client and server with Zod validation
- **Current Implementation**: In-memory storage with MemStorage class for development/testing

## Authentication and Authorization
- **Session Management**: Connect-pg-simple for PostgreSQL-based session storage
- **User Schema**: Users table with username/password fields and unique constraints
- **Validation**: Zod schemas for type-safe user input validation
- **Current State**: Basic user model defined, authentication system prepared but not yet implemented

## External Dependencies
- **Database Service**: Neon Database (serverless PostgreSQL)
- **Audio Assets**: Local audio files for background music and sound effects (background.mp3, hit.mp3, success.mp3)
- **Fonts**: Fontsource Inter font family for consistent typography
- **3D Assets**: Support for GLTF/GLB 3D models and various audio formats
- **Development Tools**: Replit-specific error overlay plugin for enhanced debugging
- **Shader Support**: GLSL shader support via vite-plugin-glsl for advanced graphics