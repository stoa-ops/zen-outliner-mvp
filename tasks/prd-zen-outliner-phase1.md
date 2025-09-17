# Product Requirements Document: Zen Outliner Phase 1

## Introduction/Overview

Zen Outliner is a web-based outlining tool designed for distraction-free thinking and agile content organization. The tool addresses the stagnant market for quality outlining tools since Dynalist's development was abandoned. This PRD covers Phase 1 implementation, focusing on core outlining functionality with a clean, minimal interface that gets out of the user's way and enables hierarchical thinking without cognitive overhead.

**Problem:** Knowledge workers, writers, researchers, and product managers lack a simple yet powerful tool for hierarchical thinking that doesn't overwhelm with unnecessary features.

**Solution:** A fast, responsive outlining tool that captures the essence of what made Dynalist and Workflowy popular, built with modern web technologies and real-time collaboration capabilities.

## Goals

1. **Primary Goal:** Launch a fully functional outlining tool with core Phase 1 features that supports real-time collaboration
2. **Performance Goal:** Achieve keystroke response time under 50ms and initial page load under 2 seconds
3. **User Experience Goal:** Provide distraction-free interface that enables focused hierarchical thinking
4. **Technical Goal:** Implement local-first architecture with seamless real-time sync using Supabase
5. **Business Goal:** Establish foundation for freemium monetization model

## User Stories

**Core Outlining:**
- As a writer, I want to create infinite nested bullet points so that I can organize my ideas hierarchically
- As a researcher, I want to zoom into any node to focus on specific subsections without losing context
- As a product manager, I want to expand/collapse nodes so that I can manage information density
- As a student, I want to drag and drop items to reorder them so that I can restructure my notes easily
- As any user, I want breadcrumb navigation when zoomed so that I always know my current location

**Editing Experience:**
- As a user, I want markdown-style formatting (bold, italic, strikethrough, code) so that I can emphasize important content
- As a user, I want keyboard-first interaction so that I can work efficiently without reaching for the mouse
- As a user, I want auto-save every 2 seconds so that I never lose my work
- As a user, I want undo/redo functionality so that I can experiment with changes confidently
- As a user, I want to search across my entire outline so that I can quickly find specific content

**Interface & Experience:**
- As a user, I want a clean, minimal UI with no sidebar clutter so that I can focus on my content
- As a user, I want responsive design that works on desktop and tablet so that I can work anywhere
- As a user, I want dark and light theme options so that I can work comfortably in different environments
- As a user, I want customizable font size and line spacing so that I can optimize readability for my needs

## Functional Requirements

### Core Outlining Features
1. The system must allow infinite nesting of bullet points with keyboard shortcuts (Tab to indent, Shift+Tab to outdent)
2. The system must enable users to zoom into any node to focus on subsections
3. The system must provide expand/collapse functionality for all nodes (using arrow keys or mouse clicks)
4. The system must support drag and drop reordering of items within the same level and across levels
5. The system must display breadcrumb navigation when users are zoomed into a subsection
6. The system must allow users to navigate back to parent levels using breadcrumbs or keyboard shortcuts

### Editing Experience
7. The system must support markdown-style formatting: **bold**, *italic*, ~~strikethrough~~, and `code`
8. The system must be keyboard-first with shortcuts for all major operations (Enter for new node, etc.)
9. The system must auto-save document changes every 2 seconds to prevent data loss
10. The system must provide undo/redo functionality with keyboard shortcuts (Ctrl/Cmd+Z, Ctrl/Cmd+Y)
11. The system must include search functionality that finds matches across the entire outline structure
12. The system must highlight search matches and allow navigation between results

### Interface Design
13. The system must provide a clean, minimal interface without sidebar clutter
14. The system must be responsive and work effectively on desktop and tablet devices
15. The system must offer both dark and light theme options
16. The system must allow users to customize font size and line spacing
17. The system must maintain consistent visual hierarchy through typography and spacing

### Technical Requirements
18. The system must use React + TypeScript + Tailwind CSS for the frontend
19. The system must use Supabase for backend services, database, and authentication
20. The system must implement local-first architecture with IndexedDB for offline capability
21. The system must provide real-time collaborative editing using Supabase real-time features
22. The system must support offline functionality for up to 48 hours with online/offline status indicator
23. The system must be deployed on Vercel for optimal React performance
24. The system must support documents with up to 10,000+ nodes without performance degradation

### Authentication & Data Management
25. The system must use Supabase Auth for user authentication and session management
26. The system must store user documents and nodes in Supabase PostgreSQL database
27. The system must sync local changes with the cloud when connectivity is restored
28. The system must handle conflict resolution for concurrent edits gracefully

## Non-Goals (Out of Scope)

- Rich media attachments (images, videos, files)
- Complex formatting beyond basic Markdown
- Task management features (due dates, assignments, checkboxes)
- Integration with external services (initially)
- Native mobile apps (web-first approach)
- Multiple documents per account (single document focus for MVP)
- Document folders and organization
- Export functionality (beyond basic copy-paste)
- Comment system on individual nodes
- Advanced search with filters
- Bulk operations (move, delete, format multiple items)
- Keyboard shortcuts customization
- Multi-user collaboration beyond real-time editing
- Share links with permissions

## Design Considerations

- **Visual Hierarchy:** Use consistent indentation (20-24px per level) and subtle visual cues for nesting
- **Typography:** Clean, readable fonts with customizable sizing (14-18px range)
- **Color Scheme:** Minimal color palette focusing on readability in both light and dark themes
- **Interactive States:** Clear hover, focus, and active states for all interactive elements
- **Responsive Breakpoints:** Optimize for desktop-first, then tablet (768px+), mobile web secondary priority
- **Loading States:** Skeleton loaders for initial content, smooth transitions for state changes

## Technical Considerations

- **Database Schema:** Hierarchical node structure with efficient parent-child relationships
- **Real-time Sync:** Implement using Supabase real-time subscriptions for collaborative editing
- **State Management:** Local React state with custom hooks, IndexedDB for offline persistence
- **Performance:** Virtualization for large outlines, debounced search, optimistic updates
- **Error Handling:** Graceful degradation when offline, conflict resolution strategies
- **Security:** Row-level security policies in Supabase, input sanitization for user content
- **Testing Strategy:** Unit tests for utilities, integration tests for core user flows

## Success Metrics

- **User Engagement:** Average session duration > 15 minutes
- **Feature Adoption:** >80% of users create nested structures (use indentation)
- **Performance:** <50ms keystroke response time, <2s initial page load
- **Retention:** 40% of users return within 7 days of first use
- **Technical:** 99.9% uptime, <1% data sync conflicts
- **User Satisfaction:** Zoom functionality used by >60% of active users (primary feature)

## Open Questions

1. Should we implement collaborative cursors showing other users' positions in real-time?
2. What should be the maximum nesting depth limit (if any) for performance considerations?
3. How should we handle very long text content within a single node (text wrapping, truncation)?
4. Should search results show the full path/breadcrumb to help users locate matches?
5. What offline conflict resolution strategy should we use when multiple users edit the same node?
6. Should we implement keyboard shortcuts help overlay/tutorial for new users?
7. How should we handle document versioning and change history for the auto-save feature?