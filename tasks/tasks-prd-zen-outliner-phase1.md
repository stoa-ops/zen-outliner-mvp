# Task List: Zen Outliner Phase 1 Implementation

Generated from: `prd-zen-outliner-phase1.md`

## Relevant Files

*Note: This is a greenfield project, so all files listed below will need to be created from scratch.*

### Project Configuration
- `package.json` - Project dependencies including React, TypeScript, Tailwind, Supabase client
- `package-lock.json` - Lock file for consistent dependency versions
- `tsconfig.json` - TypeScript configuration for strict typing
- `tailwind.config.js` - Tailwind CSS configuration with custom theme
- `vite.config.ts` - Vite build configuration for React + TypeScript
- `jest.config.js` - Jest configuration for testing
- `.env.example` - Environment variables template
- `.env.local` - Local environment variables (Supabase keys)
- `vercel.json` - Vercel deployment configuration
- `README.md` - Project documentation and setup instructions

### Frontend Structure
- `index.html` - Main HTML entry point
- `src/main.tsx` - React application entry point
- `src/App.tsx` - Main application component with routing and providers
- `src/App.test.tsx` - Unit tests for App component
- `src/vite-env.d.ts` - Vite environment type definitions

### Core Components
- `src/components/Outliner/OutlinerEditor.tsx` - Main outliner editing interface
- `src/components/Outliner/OutlinerEditor.test.tsx` - Unit tests for OutlinerEditor
- `src/components/Outliner/OutlinerNode.tsx` - Individual node component with editing
- `src/components/Outliner/OutlinerNode.test.tsx` - Unit tests for OutlinerNode
- `src/components/Outliner/Breadcrumbs.tsx` - Navigation breadcrumbs for zoomed views
- `src/components/Outliner/Breadcrumbs.test.tsx` - Unit tests for Breadcrumbs
- `src/components/UI/SearchBar.tsx` - Search functionality component
- `src/components/UI/SearchBar.test.tsx` - Unit tests for SearchBar
- `src/components/UI/ThemeToggle.tsx` - Light/dark theme toggle
- `src/components/UI/ThemeToggle.test.tsx` - Unit tests for ThemeToggle
- `src/components/UI/StatusIndicator.tsx` - Online/offline status indicator
- `src/components/UI/StatusIndicator.test.tsx` - Unit tests for StatusIndicator

### Hooks and Context
- `src/hooks/useOutliner.ts` - Core outliner state management hook
- `src/hooks/useOutliner.test.ts` - Unit tests for useOutliner hook
- `src/hooks/useKeyboardShortcuts.ts` - Keyboard shortcuts handling
- `src/hooks/useKeyboardShortcuts.test.ts` - Unit tests for keyboard shortcuts
- `src/hooks/useAutoSave.ts` - Auto-save functionality with 2-second interval
- `src/hooks/useAutoSave.test.ts` - Unit tests for auto-save
- `src/hooks/useSearch.ts` - Search functionality across outline
- `src/hooks/useSearch.test.ts` - Unit tests for search hook
- `src/hooks/useOfflineSync.ts` - Offline/online sync management
- `src/hooks/useOfflineSync.test.ts` - Unit tests for offline sync
- `src/context/ThemeContext.tsx` - Theme context provider (light/dark)
- `src/context/ThemeContext.test.tsx` - Unit tests for ThemeContext
- `src/context/AuthContext.tsx` - Supabase authentication context
- `src/context/AuthContext.test.tsx` - Unit tests for AuthContext

### Data Layer and Services
- `src/types/outliner.ts` - TypeScript interfaces for nodes and documents
- `src/services/supabase.ts` - Supabase client configuration
- `src/services/database.ts` - Database operations for nodes and documents
- `src/services/database.test.ts` - Unit tests for database service
- `src/services/auth.ts` - Supabase authentication service
- `src/services/auth.test.ts` - Unit tests for auth service
- `src/services/storage.ts` - IndexedDB service for offline storage
- `src/services/storage.test.ts` - Unit tests for storage service
- `src/services/realtime.ts` - Real-time collaboration service
- `src/services/realtime.test.ts` - Unit tests for real-time service

### Utilities
- `src/utils/nodeOperations.ts` - Node manipulation utilities (indent, outdent, reorder)
- `src/utils/nodeOperations.test.ts` - Unit tests for node operations
- `src/utils/keyboardHelpers.ts` - Keyboard interaction utilities
- `src/utils/keyboardHelpers.test.ts` - Unit tests for keyboard helpers
- `src/utils/formatting.ts` - Markdown formatting utilities
- `src/utils/formatting.test.ts` - Unit tests for formatting
- `src/utils/searchHelpers.ts` - Search utilities and highlighting
- `src/utils/searchHelpers.test.ts` - Unit tests for search helpers
- `src/utils/conflictResolution.ts` - Utilities for handling sync conflicts
- `src/utils/conflictResolution.test.ts` - Unit tests for conflict resolution

### Styling
- `src/styles/globals.css` - Global styles and Tailwind imports
- `src/styles/components.css` - Component-specific styles
- `src/styles/themes.css` - Light and dark theme definitions

### Database Schema (SQL)
- `supabase/migrations/001_initial_schema.sql` - Initial database schema
- `supabase/migrations/002_rls_policies.sql` - Row level security policies
- `supabase/seed.sql` - Sample data for development

### Notes

- This is a greenfield project requiring complete setup from scratch
- Using Vite for optimal React + TypeScript development experience
- Supabase for backend, authentication, real-time features, and PostgreSQL database
- IndexedDB for local-first offline capabilities
- All components should have co-located test files
- Follow feature priority: Zoom functionality, infinite nesting, auto-save, drag & drop, search
- Use `npm test` or `npx jest [optional/path/to/test/file]` to run tests
- Deploy to Vercel for optimal React performance

## Tasks

- [ ] 1.0 Project Setup and Configuration
  - [ ] 1.1 Initialize new React + TypeScript project with Vite
  - [ ] 1.2 Configure package.json with all required dependencies (React, TypeScript, Tailwind, Supabase, Jest)
  - [ ] 1.3 Set up TypeScript configuration (tsconfig.json) with strict typing
  - [ ] 1.4 Configure Tailwind CSS with custom theme for outliner styling
  - [ ] 1.5 Set up Jest testing framework with React Testing Library
  - [ ] 1.6 Configure Vite build settings for optimal performance
  - [ ] 1.7 Create environment variables template (.env.example) for Supabase keys
  - [ ] 1.8 Set up Vercel deployment configuration (vercel.json)
  - [ ] 1.9 Create comprehensive README.md with setup instructions
  - [ ] 1.10 Initialize git repository and create initial commit

- [ ] 2.0 Supabase Backend Setup and Database Schema
  - [ ] 2.1 Create new Supabase project and obtain API keys
  - [ ] 2.2 Design database schema for hierarchical node structure
  - [ ] 2.3 Create initial migration (001_initial_schema.sql) with documents and nodes tables
  - [ ] 2.4 Implement efficient parent-child relationships with proper indexing
  - [ ] 2.5 Set up Row Level Security (RLS) policies for user data protection
  - [ ] 2.6 Create database functions for node operations (reordering, hierarchy updates)
  - [ ] 2.7 Enable real-time subscriptions for collaborative editing
  - [ ] 2.8 Create seed data for development and testing
  - [ ] 2.9 Test database schema with sample hierarchical data
  - [ ] 2.10 Configure Supabase client in React application

- [ ] 3.0 Core Data Models and Local Storage
  - [ ] 3.1 Define TypeScript interfaces for Node, Document, and User types
  - [ ] 3.2 Create interfaces for outline state management (zoom, selection, etc.)
  - [ ] 3.3 Implement IndexedDB service for offline storage
  - [ ] 3.4 Create utility functions for data serialization/deserialization
  - [ ] 3.5 Build node operation utilities (create, update, delete, move)
  - [ ] 3.6 Implement hierarchical data structure manipulation functions
  - [ ] 3.7 Create data validation functions for user input
  - [ ] 3.8 Set up local storage for user preferences (theme, font size)
  - [ ] 3.9 Implement data migration utilities for schema updates
  - [ ] 3.10 Write comprehensive unit tests for all data utilities

- [ ] 4.0 Authentication System with Supabase Auth
  - [ ] 4.1 Set up Supabase Auth configuration
  - [ ] 4.2 Create AuthContext for managing authentication state
  - [ ] 4.3 Implement sign-up functionality with email validation
  - [ ] 4.4 Implement sign-in functionality with error handling
  - [ ] 4.5 Create password reset functionality
  - [ ] 4.6 Implement session management and token refresh
  - [ ] 4.7 Create protected route components for authenticated users
  - [ ] 4.8 Build authentication UI components (login, signup forms)
  - [ ] 4.9 Implement user profile management
  - [ ] 4.10 Add authentication error handling and user feedback
  - [ ] 4.11 Write unit tests for authentication flows

- [ ] 5.0 Basic Outliner UI and Node Components
  - [ ] 5.1 Create main App.tsx with routing and context providers
  - [ ] 5.2 Build OutlinerEditor component as main interface container
  - [ ] 5.3 Create OutlinerNode component for individual nodes
  - [ ] 5.4 Implement basic text editing with contentEditable
  - [ ] 5.5 Add visual hierarchy with proper indentation styling
  - [ ] 5.6 Create expand/collapse functionality for nodes
  - [ ] 5.7 Implement basic keyboard navigation (arrow keys)
  - [ ] 5.8 Add focus management and visual focus indicators
  - [ ] 5.9 Create minimal, clean UI layout without sidebar clutter
  - [ ] 5.10 Implement responsive design for desktop and tablet
  - [ ] 5.11 Write unit tests for core UI components

- [ ] 6.0 Zoom Functionality (Priority #1 Feature)
  - [ ] 6.1 Design zoom state management system
  - [ ] 6.2 Implement zoom into node functionality
  - [ ] 6.3 Create Breadcrumbs component for navigation
  - [ ] 6.4 Add breadcrumb click navigation to parent levels
  - [ ] 6.5 Implement keyboard shortcuts for zoom in/out (Ctrl+., Ctrl+,)
  - [ ] 6.6 Handle zoom state persistence during auto-save
  - [ ] 6.7 Create smooth transitions for zoom operations
  - [ ] 6.8 Implement zoom indicator in UI
  - [ ] 6.9 Add zoom functionality to context menu
  - [ ] 6.10 Handle edge cases (zooming into empty nodes, deep nesting)
  - [ ] 6.11 Write comprehensive tests for zoom functionality

- [ ] 7.0 Infinite Nesting with Keyboard Shortcuts (Priority #2 Feature)
  - [ ] 7.1 Implement Tab key for indenting nodes (creating children)
  - [ ] 7.2 Implement Shift+Tab for outdenting nodes (promoting to parent level)
  - [ ] 7.3 Add Enter key functionality for creating new sibling nodes
  - [ ] 7.4 Implement Shift+Enter for creating new nodes at same level
  - [ ] 7.5 Create keyboard shortcuts for node manipulation (Ctrl+Up/Down for moving)
  - [ ] 7.6 Add support for unlimited nesting depth
  - [ ] 7.7 Implement proper focus management during indentation changes
  - [ ] 7.8 Handle keyboard shortcuts conflicts and priority
  - [ ] 7.9 Add visual feedback for keyboard operations
  - [ ] 7.10 Create keyboard shortcuts help system
  - [ ] 7.11 Write unit tests for all keyboard shortcuts

- [ ] 8.0 Auto-save and Data Persistence (Priority #3 Feature)
  - [ ] 8.1 Implement useAutoSave hook with 2-second interval
  - [ ] 8.2 Create debounced save functionality to prevent excessive API calls
  - [ ] 8.3 Add auto-save status indicator in UI
  - [ ] 8.4 Implement optimistic updates for immediate feedback
  - [ ] 8.5 Create save conflict detection and resolution
  - [ ] 8.6 Handle auto-save during offline mode
  - [ ] 8.7 Implement save queue for offline changes
  - [ ] 8.8 Add manual save functionality (Ctrl+S)
  - [ ] 8.9 Create save error handling and retry mechanisms
  - [ ] 8.10 Implement undo/redo functionality with save states
  - [ ] 8.11 Write unit tests for auto-save behavior

- [ ] 9.0 Drag and Drop Reordering (Priority #4 Feature)
  - [ ] 9.1 Implement drag and drop library integration (React DnD or native)
  - [ ] 9.2 Create draggable node handles and visual indicators
  - [ ] 9.3 Implement drag preview with node content
  - [ ] 9.4 Add drop zones for different hierarchy levels
  - [ ] 9.5 Handle drag and drop within same level reordering
  - [ ] 9.6 Implement drag and drop across different hierarchy levels
  - [ ] 9.7 Add visual feedback during drag operations
  - [ ] 9.8 Implement drag and drop constraints and validation
  - [ ] 9.9 Handle drag and drop state management and updates
  - [ ] 9.10 Create keyboard alternatives for drag and drop (accessibility)
  - [ ] 9.11 Write unit tests for drag and drop functionality

- [ ] 10.0 Search Functionality (Priority #5 Feature)
  - [ ] 10.1 Create SearchBar component with input and controls
  - [ ] 10.2 Implement useSearch hook for search state management
  - [ ] 10.3 Build search algorithm to find matches across entire outline
  - [ ] 10.4 Add search result highlighting within nodes
  - [ ] 10.5 Implement navigation between search results (Next/Previous)
  - [ ] 10.6 Create search results counter and status display
  - [ ] 10.7 Add keyboard shortcuts for search (Ctrl+F, Enter, Escape)
  - [ ] 10.8 Implement case-insensitive and partial matching
  - [ ] 10.9 Handle search within zoomed views and breadcrumb paths
  - [ ] 10.10 Add search performance optimization for large outlines
  - [ ] 10.11 Write unit tests for search functionality

- [ ] 11.0 Real-time Collaborative Editing
  - [ ] 11.1 Set up Supabase real-time subscriptions
  - [ ] 11.2 Implement real-time document change broadcasting
  - [ ] 11.3 Create conflict resolution for simultaneous edits
  - [ ] 11.4 Add collaborative cursors showing other users' positions
  - [ ] 11.5 Implement user presence indicators
  - [ ] 11.6 Handle real-time node creation, deletion, and updates
  - [ ] 11.7 Create real-time sync for structural changes (drag/drop, indent)
  - [ ] 11.8 Add connection status management
  - [ ] 11.9 Implement graceful degradation when real-time connection fails
  - [ ] 11.10 Create user avatar and identification system
  - [ ] 11.11 Write integration tests for real-time features

- [ ] 12.0 Theme System and Responsive Design
  - [ ] 12.1 Create ThemeContext for light/dark theme management
  - [ ] 12.2 Implement ThemeToggle component
  - [ ] 12.3 Design light theme color palette and styles
  - [ ] 12.4 Design dark theme color palette and styles
  - [ ] 12.5 Add CSS custom properties for theme variables
  - [ ] 12.6 Implement user preference persistence for theme selection
  - [ ] 12.7 Create font size and line spacing customization
  - [ ] 12.8 Add responsive breakpoints for tablet optimization
  - [ ] 12.9 Implement system theme detection and auto-switching
  - [ ] 12.10 Create theme transition animations
  - [ ] 12.11 Write unit tests for theme functionality

- [ ] 13.0 Offline Support and Sync Management
  - [ ] 13.1 Implement online/offline detection
  - [ ] 13.2 Create StatusIndicator component for connection status
  - [ ] 13.3 Build offline change queue and storage
  - [ ] 13.4 Implement sync manager for uploading offline changes
  - [ ] 13.5 Add conflict resolution for offline/online data conflicts
  - [ ] 13.6 Create 48-hour offline capability with IndexedDB
  - [ ] 13.7 Implement data compression for offline storage
  - [ ] 13.8 Add sync progress indicators and user feedback
  - [ ] 13.9 Handle partial sync failures and retry mechanisms
  - [ ] 13.10 Create offline mode user experience optimizations
  - [ ] 13.11 Write integration tests for offline/online scenarios

- [ ] 14.0 Performance Optimization and Testing
  - [ ] 14.1 Implement virtualization for large outlines (10,000+ nodes)
  - [ ] 14.2 Add performance monitoring and keystroke response measurement
  - [ ] 14.3 Optimize rendering performance with React.memo and useMemo
  - [ ] 14.4 Implement debouncing for search and auto-save operations
  - [ ] 14.5 Add lazy loading for deeply nested structures
  - [ ] 14.6 Create comprehensive end-to-end tests for user flows
  - [ ] 14.7 Implement error boundaries and error handling
  - [ ] 14.8 Add performance benchmarking and load testing
  - [ ] 14.9 Optimize bundle size and code splitting
  - [ ] 14.10 Create accessibility testing and ARIA labels
  - [ ] 14.11 Perform final QA testing and bug fixes
