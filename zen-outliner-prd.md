# Product Requirements Document: Zen Outliner

A web-based outlining tool designed for distraction-free thinking and agile content organization.

## Problem Statement

The market for quality outlining tools has stagnated since Dynalist's development was abandoned. Knowledge workers, writers, and researchers need a simple yet powerful tool for hierarchical thinking that doesn't overwhelm with unnecessary features. Existing alternatives either lack essential outlining functionality or are bloated with features that distract from core thinking workflows.

## Product Vision

Zen Outliner will be the premier web-based outlining tool for users who value simplicity, speed, and focused thinking. It will capture the essence of what made Dynalist and Workflowy popular while maintaining a sustainable, profitable business model.

### Target Users

**Primary Users:**
- Writers and content creators organizing ideas
- Researchers structuring knowledge and notes  
- Product managers creating hierarchical documents
- Students organizing study materials and thoughts

**Secondary Users:**
- Project managers creating simple task breakdowns
- Consultants structuring client deliverables

### Core Value Proposition

A distraction-free outlining environment that gets out of your way and lets you think hierarchically without cognitive overhead.

## Feature Requirements

### MVP Features (Phase 1)

**Core Outlining:**
- Infinite nesting of bullet points with keyboard shortcuts
- Zoom into any node to focus on subsections
- Expand/collapse functionality for all nodes
- Drag and drop reordering of items
- Breadcrumb navigation when zoomed

**Editing Experience:**
- Markdown-style formatting (bold, italic, strikethrough, code)
- Keyboard-first interaction design
- Auto-save every 2 seconds
- Undo/redo functionality
- Search across entire outline

**Interface Design:**
- Clean, minimal UI with no sidebar clutter
- Responsive design for desktop and tablet
- Dark and light theme options
- Customizable font size and line spacing

### Phase 2 Features

**Collaboration:**
- Real-time collaborative editing
- Share links with view/edit permissions
- Comment system on individual nodes

**Organization:**
- Multiple documents per account
- Document folders and organization
- Export to Markdown, OPML, and plain text

**Power User Features:**
- Keyboard shortcuts customization
- Bulk operations (move, delete, format multiple items)
- Advanced search with filters

### Explicitly Excluded Features

- Rich media attachments (images, videos, files)
- Complex formatting beyond basic Markdown
- Task management features (due dates, assignments)
- Integration with external services (initially)
- Mobile apps (web-first approach initially)

## Technical Requirements

### Architecture

**Frontend:**
- React with TypeScript for type safety
- Tailwind CSS for consistent, minimal styling
- Local-first approach with IndexedDB for offline capability
- Real-time sync when online using WebSockets

**Backend:**
- Node.js with Express for API layer
- PostgreSQL/Supabase for data persistence
- Redis for session management and real-time features
- AWS deployment for scalability

**Performance Targets:**
- Initial page load under 2 seconds
- Keystroke response time under 50ms
- Support for documents with 10,000+ nodes
- Offline functionality for 48 hours (indicate on top banner/header when the app is online and offline)

### Data Model

**Core Entities:**
- User accounts with authentication (using Clerk)
- Documents with hierarchical node structure
- Nodes with content, position, and metadata
- Sharing permissions and collaboration data

## Monetization Strategy

### Freemium Model

**Free Tier:**
- Up to 10 documents
- 1,000 nodes per document
- Basic export functionality

**Plus Tier ($5/month):**
- Unlimited documents and nodes
- Real-time collaboration
- Advanced export options
- Priority support
- Version history

## Competitive Analysis

**Advantages Over Competitors:**
- Faster, more responsive than Roam Research, Obsidian, Workflowy, and Dynalist
- Cleaner interface than Notion's outlining
- More focused than Obsidian's complexity
- Better keyboard shortcuts than most alternatives

**Risk Mitigation:**
- Focus on the core use case prevents feature creep
- Web-first approach reduces development complexity
- Freemium model allows organic growth

## Technical Implementation Strategy

**Development Approach:**
- Component-based architecture for maintainability
- Automated testing for core functionality
- Continuous deployment pipeline

**Key Technical Decisions:**
- Local-first architecture ensures responsiveness
- WebSocket implementation for real-time features
- Progressive Web App for mobile experience
- API-first design enables future integrations