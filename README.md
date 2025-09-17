# Zen Outliner MVP

A web-based outlining tool designed for distraction-free thinking and agile content organization.

## Overview

Zen Outliner is a modern, fast, and responsive outlining tool that captures the essence of what made Dynalist and Workflowy popular while providing real-time collaboration and offline-first capabilities.

### Key Features

- **Infinite Nesting**: Create unlimited hierarchical bullet points with keyboard shortcuts
- **Zoom Functionality**: Focus on any node to work on specific subsections
- **Real-time Collaboration**: Work together with others in real-time
- **Offline-First**: Continue working for up to 48 hours without internet
- **Auto-save**: Never lose your work with 2-second auto-save intervals
- **Search**: Find content across your entire outline instantly
- **Clean UI**: Distraction-free interface focused on your content

## Tech Stack

- **Frontend**: React + TypeScript + Tailwind CSS + Vite
- **Backend**: Supabase (PostgreSQL + Real-time + Auth)
- **Deployment**: Vercel
- **Local Storage**: IndexedDB for offline capabilities

## Project Status

🚧 **In Development** - Phase 1 MVP Implementation

### Feature Priority
1. ⭐ Zoom Functionality
2. ⭐ Infinite Nesting with Keyboard Shortcuts  
3. ⭐ Auto-save and Data Persistence
4. ⭐ Drag and Drop Reordering
5. ⭐ Search Functionality

## Project Structure

```
zen-outliner-mvp/
├── ai-dev-tasks/          # AI-generated development guidelines
├── tasks/                 # Detailed implementation tasks and PRDs
├── zen-outliner-prd.md   # Original Product Requirements Document
└── README.md             # This file
```

## Getting Started

> **Note**: This project is currently in the setup phase. Implementation tasks are defined in `/tasks/tasks-prd-zen-outliner-phase1.md`.

### Prerequisites

- Node.js 18+ and npm
- Supabase account
- Vercel account (for deployment)

### Development Setup

```bash
# Clone the repository
git clone https://github.com/stoa-ops/zen-outliner-mvp.git
cd zen-outliner-mvp

# Install dependencies (coming soon)
npm install

# Set up environment variables (coming soon)
cp .env.example .env.local

# Start development server (coming soon)
npm run dev
```

## Documentation

- [Product Requirements Document](./tasks/prd-zen-outliner-phase1.md) - Complete feature specifications
- [Implementation Tasks](./tasks/tasks-prd-zen-outliner-phase1.md) - Detailed development roadmap
- [Original PRD](./zen-outliner-prd.md) - Initial product vision

## Contributing

This is currently a solo development project following the task list in `/tasks/tasks-prd-zen-outliner-phase1.md`.

## License

MIT License - see LICENSE file for details.

## Target Users

- Writers and content creators organizing ideas
- Researchers structuring knowledge and notes
- Product managers creating hierarchical documents
- Students organizing study materials and thoughts

---

*Building the premier web-based outlining tool for focused, distraction-free thinking.*