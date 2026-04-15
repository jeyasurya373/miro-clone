# Collaborative Whiteboard App

A real-time collaborative whiteboard application built with modern web technologies, enabling multiple users to draw, write, and collaborate together seamlessly.

## About

This application provides an interactive digital whiteboard where teams can collaborate in real-time. Users can create boards, draw shapes, add notes, and work together with instant synchronization across all connected users.

## Tech Stack

- **Framework**: [Next.js](https://nextjs.org/)
- **UI Components**: [shadcn/ui](https://ui.shadcn.com/)
- **Backend**: [Convex](https://www.convex.dev/)
- **Real-time Collaboration**: [Liveblocks](https://liveblocks.io/)
- **Authentication**: [Clerk](https://clerk.com/)

## Getting Started

### Prerequisites

- Node.js (>= 14.x)
- yarn

### Installation

1. **Install dependencies:**

   ```sh
   yarn install
   ```

2. **Configure environment variables:**

   Create a `.env.local` file in the root directory with the following variables:
   - Convex API keys
   - Liveblocks API keys
   - Clerk authentication keys

3. **Clerk Setup:**
   - Enable Organization from the "Organization settings"
   - Add JWT Template named "convex"
   - Include `org_id` and `org_role` inside **Claims**
   - Add issuer to `auth.config.js` inside /convex

4. **Start Convex:**

   ```sh
   npx convex dev
   ```

5. **Run the development server:**

   ```sh
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) to view the application.

## Features

### Core Features

- **Real-time Collaboration**: Multiple users can interact on the whiteboard simultaneously with instant synchronization
- **Interactive UI**: Intuitive and responsive user interface for seamless drawing and collaboration
- **Board Management**: Create and organize multiple boards within organizations (limit of 5 boards per organization)
- **Organizations**: Support for team-based workspaces with organization management

### Drawing Tools

- **Multiple Shapes**: Draw rectangles, ellipses, paths, and more
- **Text Notes**: Add and edit text notes directly on the canvas
- **Color Picker**: Infinite color combinations with debouncing for smooth performance
- **Layer Management**: Organize and manage multiple layers on the canvas

### User Experience

- **Keyboard Shortcuts**:
  - Move selected layers using arrow keys
  - Duplicate layers with `Ctrl + D`
  - Quick toolbar shortcuts for selection and insertion
  - Focus search input with keyboard shortcut

- **Enhanced Selection**:
  - Duplicate icon in selection box for quick copying
  - Layers selected only when fully inside selection rectangle
  - Multi-select and group operations

- **Camera Controls**:
  - Pan and zoom canvas
  - Reset camera button appears when scrolling
  - Smooth camera transitions

- **Export Functionality**:
  - Export boards as PNG images
  - Save and share work easily

- **Search & Favorites**:
  - Search through boards quickly
  - Mark boards as favorites for easy access

---
