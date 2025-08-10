# 3D Furniture Designer Application

## Overview

This project is a 3D furniture designer application built with React, Three.js (via React Three Fiber), and Express.js. It allows users to create and customize furniture layouts in a 3D environment with drag-and-drop functionality, real-time manipulation, and workspace management.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **3D Graphics**: React Three Fiber (@react-three/fiber) with Three.js
- **3D Utilities**: React Three Drei (@react-three/drei) for common 3D components
- **UI Components**: Radix UI primitives with custom components
- **Styling**: Tailwind CSS with CSS custom properties for theming
- **State Management**: Zustand for global state management
- **Build Tool**: Vite with custom configuration for 3D assets

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript with ES modules
- **Development**: tsx for development server
- **Production**: esbuild for bundling

### Database Architecture
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Database**: PostgreSQL (configured via Neon Database)
- **Schema**: Simple user management system with username/password
- **Development Storage**: In-memory storage implementation for development

## Key Components

### 3D Scene Management
- **Scene3D**: Main 3D viewport using Canvas from React Three Fiber
- **FurnitureItem**: Individual 3D furniture objects with collision detection
- **Room**: 3D room boundaries with floor textures and invisible collision walls
- **Camera Controls**: OrbitControls for user navigation (rotate, pan, zoom)

### UI Components
- **FurnitureDesigner**: Main application layout with sidebars and 3D viewport
- **FurnitureLibrary**: Sidebar with categorized furniture templates
- **PropertyPanel**: Right sidebar for editing selected furniture properties
- **WorkspaceControls**: Workspace management (save, load, create new)
- **CameraControls**: Quick camera view controls

### State Management Stores
- **useFurniture**: Manages furniture items, selection, and CRUD operations
- **useWorkspace**: Handles workspace configurations and room dimensions
- **useGame**: Game state management (ready, playing, ended phases)
- **useAudio**: Audio system management with mute/unmute functionality

### Furniture System
- **Templates**: Predefined furniture types (chairs, tables, sofas, etc.)
- **Categories**: Organized furniture library (Seating, Tables, Storage, etc.)
- **Properties**: Dimensions, position, rotation, scale, color, material
- **Collision Detection**: Prevents furniture overlap and boundary violations

## Data Flow

1. **User Interaction**: User selects furniture from library or manipulates existing items
2. **State Update**: Zustand stores update with new furniture data
3. **3D Rendering**: React Three Fiber re-renders 3D scene with updated positions
4. **Property Panel**: UI reflects current selection state and properties
5. **Workspace Persistence**: Changes can be saved to workspace configurations

### Collision Detection Flow
1. **Position Change**: User drags furniture or updates position
2. **Validation**: System checks for collisions with other furniture and room boundaries
3. **Feedback**: Invalid positions are prevented or highlighted
4. **State Update**: Valid positions update the furniture state

### Workspace Management Flow
1. **Create**: New workspace initializes with default room dimensions
2. **Save**: Current furniture layout and room config saved to workspace
3. **Load**: Workspace data restores furniture positions and room setup
4. **Delete**: Removes workspace from saved configurations

## External Dependencies

### 3D Graphics
- **Three.js**: Core 3D graphics library
- **React Three Fiber**: React renderer for Three.js
- **React Three Drei**: Helper components and utilities
- **React Three Postprocessing**: Visual effects and shaders

### UI Framework
- **Radix UI**: Accessible component primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Icon library
- **Class Variance Authority**: Component variant management

### Database & Backend
- **Drizzle ORM**: TypeScript ORM for database operations
- **Neon Database**: Serverless PostgreSQL database
- **Express.js**: Web application framework
- **Session Management**: connect-pg-simple for PostgreSQL session store

### Development Tools
- **Vite**: Build tool with HMR and asset handling
- **TypeScript**: Type safety and enhanced developer experience
- **ESBuild**: Fast JavaScript bundler for production
- **PostCSS**: CSS processing with Tailwind

## Deployment Strategy

### Development Environment
- **Server**: tsx runs Express server with hot reload
- **Client**: Vite dev server with HMR
- **Database**: Drizzle schema with push migrations
- **Assets**: Local serving of 3D models and textures

### Production Build
1. **Frontend**: Vite builds React app to `dist/public`
2. **Backend**: ESBuild bundles Express server to `dist/index.js`
3. **Assets**: 3D models, textures, and fonts included in build
4. **Environment**: PostgreSQL database via DATABASE_URL environment variable

### Key Configuration Files
- **drizzle.config.ts**: Database connection and migration settings
- **vite.config.ts**: Build configuration with 3D asset support
- **tailwind.config.ts**: Theme configuration with custom properties
- **tsconfig.json**: TypeScript configuration with path mapping

The application is designed as a single-page application with a Node.js backend, suitable for deployment on platforms like Replit, Vercel, or similar hosting services that support full-stack applications.