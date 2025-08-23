# Algorithm Concept Map Application

## Overview

This is a full-stack educational web application that visualizes algorithms through an interactive concept map. The application provides an engaging way for students to learn about different algorithms including searching, sorting, graph algorithms, and optimization techniques. Users can click on algorithm nodes to view detailed explanations, analogies, complexity information, pseudocode, and real-world applications.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **UI Framework**: Shadcn/ui components built on Radix UI primitives with Tailwind CSS for styling
- **Routing**: Wouter for client-side routing (lightweight alternative to React Router)
- **State Management**: TanStack Query (React Query) for server state management
- **Styling**: Tailwind CSS with custom CSS variables for theming and design system consistency

### Component Structure
- **ConceptMap**: Main interactive visualization component that orchestrates the entire concept map
- **Node**: Individual algorithm nodes with different sizes (central, category, sub) and interactive behaviors
- **ConnectionLines**: SVG-based connections between related algorithms using gradients
- **DetailPanel**: Slide-out panel displaying comprehensive algorithm information
- **InstructionPanel**: User guidance and usage instructions
- **Legend**: Category color coding reference

### Backend Architecture
- **Framework**: Express.js with TypeScript running on Node.js
- **Development Setup**: Custom Vite integration for hot module replacement in development
- **Storage Layer**: Pluggable storage interface with in-memory implementation (MemStorage)
- **API Structure**: RESTful API endpoints prefixed with `/api`
- **Error Handling**: Centralized error handling middleware with proper HTTP status codes

### Data Management
- **ORM**: Drizzle ORM configured for PostgreSQL with type-safe database operations
- **Schema**: User management schema with username/password authentication
- **Database**: PostgreSQL with Neon serverless driver for cloud deployment
- **Migrations**: Drizzle Kit for database schema migrations and management

### Development Experience
- **Type Safety**: Full TypeScript coverage across client, server, and shared code
- **Path Aliases**: Configured path mapping for clean imports (@/, @shared/, @assets/)
- **Hot Reload**: Vite HMR integration with Express server for rapid development
- **Build Process**: Separate client and server build processes with ESBuild for server bundling

### UI/UX Design Decisions
- **Design System**: Consistent color palette using CSS custom properties for theming
- **Responsive Design**: Mobile-first approach with responsive breakpoints
- **Accessibility**: Proper ARIA labels, keyboard navigation, and semantic HTML
- **Animation**: Smooth transitions and hover effects using CSS transforms and Tailwind utilities
- **Visual Hierarchy**: Different node sizes and colors to represent algorithm categories and relationships

### Code Organization
- **Monorepo Structure**: Client, server, and shared code in separate directories
- **Shared Types**: Common TypeScript interfaces and schemas accessible to both client and server
- **Component Modularity**: Small, focused React components with single responsibilities
- **Custom Hooks**: Reusable logic for mobile detection and toast notifications

## External Dependencies

### UI and Styling
- **Radix UI**: Comprehensive set of unstyled, accessible UI primitives for complex components
- **Tailwind CSS**: Utility-first CSS framework for rapid styling and consistent design
- **Lucide React**: Modern icon library with tree-shaking support
- **Class Variance Authority**: Type-safe variant handling for component styling

### Development and Build Tools
- **Vite**: Fast build tool and development server with ES modules support
- **TypeScript**: Static type checking and enhanced developer experience
- **ESBuild**: Fast JavaScript bundler for server-side code compilation
- **PostCSS**: CSS processing with Tailwind and Autoprefixer plugins

### Database and Backend
- **Neon Database**: Serverless PostgreSQL platform for cloud database hosting
- **Drizzle ORM**: Lightweight, type-safe ORM with excellent TypeScript integration
- **Connect PG Simple**: PostgreSQL session store for Express sessions
- **Express**: Minimal web framework for Node.js API development

### State Management and Forms
- **TanStack Query**: Powerful data fetching and caching library for React
- **React Hook Form**: Performant forms library with minimal re-renders
- **Hookform Resolvers**: Schema validation integration for form handling
- **Zod**: TypeScript-first schema validation library

### Replit Integration
- **Replit Vite Plugins**: Runtime error overlay and cartographer for enhanced debugging
- **Development Banner**: Replit-specific development environment indicators

The application uses a modern, type-safe stack optimized for educational content delivery with smooth user interactions and comprehensive algorithm information presentation.