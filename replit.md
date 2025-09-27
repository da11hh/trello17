# NotionFlow - Workspace Management Application

## Overview
NotionFlow is a comprehensive workspace and project management application, similar to Notion, built with React frontend and Express backend. It provides features for managing pages, databases, kanban boards, and collaborative workspaces.

## Project Architecture
- **Frontend**: React with Vite, TypeScript, Tailwind CSS, and Radix UI components
- **Backend**: Express.js server with TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: Passport.js with local and OpenID Connect support
- **Real-time**: WebSocket support for live collaboration
- **File Storage**: Multer for file uploads

## Recent Changes (September 27, 2025)
- ✅ Successfully imported GitHub repository to Replit environment
- ✅ Configured PostgreSQL database connection
- ✅ Installed all npm dependencies (554 packages)
- ✅ Pushed database schema using Drizzle migrations
- ✅ Set up development workflow with concurrently running frontend (port 5000) and backend (port 3001)
- ✅ Verified application functionality with screenshot testing
- ✅ Configured deployment settings for autoscale hosting
- ✅ Seeded development data with default user and workspace

## Development Setup
- **Frontend Server**: http://0.0.0.0:5000 (Vite dev server)
- **Backend Server**: http://0.0.0.0:3001 (Express API server)
- **Development Mode**: Authentication disabled for easier development
- **Database**: PostgreSQL via Replit Database with automatic environment variables

## Key Features
- Multi-workspace support with role-based access
- Block-based page editor (similar to Notion blocks)
- Kanban board management with cards, lists, and labels
- Database views with custom fields and entries
- Real-time collaboration via WebSockets
- File attachment support
- Activity tracking and comments system
- Advanced search and filtering capabilities

## User Preferences
- Language: Portuguese (Brazilian) interface elements
- Development workspace: "Meu Workspace" (My Workspace)
- Authentication: Disabled for development environment
- Database seeding: Automatic on startup

## Deployment Configuration
- Target: Autoscale deployment
- Build: `npm run build` (Vite frontend + esbuild backend)
- Start: `npm start` (production Node.js server)
- Port: 5000 (single server serves both static files and API in production)