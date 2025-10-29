# DOB Performance Tracker

## Overview
A secure performance tracking application for DOB team members with monthly rankings and analytics. The application allows teams to track content performance, manage employee data, and monitor workflow progress.

## Tech Stack
- **Frontend**: React 18 with TypeScript, Vite
- **Backend**: Express.js with TypeScript
- **UI Framework**: Tailwind CSS with shadcn/ui components
- **State Management**: TanStack Query (React Query)
- **Routing**: Wouter
- **Data Storage**: LocalStorage (client-side)
- **External APIs**: YouTube Data API v3 (via googleapis)

## Project Structure
```
.
├── client/               # Frontend React application
│   ├── public/          # Static assets
│   ├── src/
│   │   ├── components/  # UI components (shadcn/ui)
│   │   ├── contexts/    # React contexts (Auth)
│   │   ├── hooks/       # Custom React hooks
│   │   ├── lib/         # Utility functions
│   │   └── pages/       # Application pages/routes
│   └── index.html       # HTML entry point
├── server/              # Backend Express server
│   ├── index.ts         # Server entry point
│   ├── routes.ts        # API routes
│   ├── vite.ts          # Vite dev server setup
│   ├── youtube.ts       # YouTube API integration
│   └── storage.ts       # Storage interface
└── shared/              # Shared TypeScript types/schemas
    └── schema.ts        # Zod validation schemas

```

## Features
- **Authentication System**: Login with user ID and password, IP-based access restrictions
- **Performance Dashboard**: Track content performance with views, reach, and engagement
- **Voice Artist Portal**: Dedicated section for voice artists
- **Attendance Tracking**: Monitor team attendance with auto-late detection, manual time adjustment, and comprehensive summary reports
- **Work Flow Management**: Track content production workflow with assignee ("For") field
- **Video Upload Time Tracking**: Monitor upload schedules
- **Employee Data Management**: Admin-only employee information
- **Jela Reporter Data**: Admin-only reporter data
- **Rankings**: Admin-only performance rankings
- **Admin Panel**: Administrative settings with Super Moderator creation and IP Access Control
- **YouTube Integration**: Fetch video information via YouTube API

## Development Setup
1. Dependencies are managed via npm
2. TypeScript configuration is in `tsconfig.json`
3. Vite configuration is in `vite.config.ts`
4. Tailwind CSS configuration is in `tailwind.config.js`

## Running the Application
- **Development**: `npm run dev` (runs on port 5000)
- **Build**: `npm run build`
- **Preview**: `npm run preview`

## Deployment
- Configured for Replit Autoscale deployment
- Build step: `npm run build`
- Run command: `tsx server/index.ts`
- Serves both API and frontend on port 5000

## Environment Variables
- `PORT`: Server port (default: 5000)
- `NODE_ENV`: Environment (development/production)
- YouTube API credentials are managed via Replit connectors

## Key Dependencies
- React, React DOM, React Router (wouter)
- Express.js
- TypeScript, tsx
- Vite, @vitejs/plugin-react
- Tailwind CSS, PostCSS, Autoprefixer
- Radix UI components
- TanStack Query
- Zod for validation
- googleapis for YouTube API
- xlsx for Excel export functionality

## Recent Changes (October 29, 2025)

### Advanced Feature Enhancements
- **Attendance System Enhancement**:
  - Auto-late detection based on 8 AM shift time
  - Manual time adjustment capability for corrections
  - Comprehensive summary reports with total counts (present, late, leave, absent)
  - Total hours worked calculation
  - Excel export functionality for attendance data

- **Work Flow Improvements**:
  - Changed "To:" field to "For" field for better clarity on note assignments
  - Maintained all existing functionality with improved UX

- **Admin Settings Overhaul**:
  - Completely rebuilt with improved layout and alignment
  - **Super Moderator Role**: Create Super Moderators with granular permissions
    - Per-module permission control (Dashboard, VoiceArtist, Attendance, WorkFlow, VideoUpload, ComplaintBox, Requisition, Expense)
    - Each module has: canView, canAdd, canEdit, canDelete permissions
    - Permissions properly enforced across entire application
  - **IP Access Control**: 
    - Toggle to enable/disable IP restrictions
    - Multiple IP whitelist support (comma-separated)
    - Real-time IP verification during login using ipapi.co API
    - "Access denied" message for unauthorized IPs

- **Authentication System Updates**:
  - Async login with IP verification
  - Proper permission checking for super moderators
  - Legacy permission support for backwards compatibility
  - Permission mapping (e.g., "delete" → canDeleteDashboard)

### Initial Setup (Earlier)
- **GitHub Import Setup**: Successfully imported and configured project for Replit environment
- **Dependencies**: Installed all npm dependencies (446 packages)
- **Workflow Configuration**: Set up Server workflow running `npm run dev` on port 5000
- **Development Server**: Verified Express + Vite dev server running successfully
- **Frontend Verification**: Confirmed React application loads properly with login page
- **Deployment Configuration**: Configured Autoscale deployment with build and run commands
- **Git Configuration**: Created .gitignore file for Node.js project
- **Server Configuration**: Already properly configured for Replit with:
  - Host: 0.0.0.0 (frontend accessible)
  - Port: 5000 (required for Replit)
  - Vite allowedHosts: true (proxy support enabled)
  - HMR configured for WSS on port 443

## Notes
- The application uses localStorage for client-side data persistence
- YouTube API integration requires proper Replit connector setup
- Admin features require admin role authentication
- Super Moderators have granular permissions defined per module
- IP Access Control uses ipapi.co API for real-time IP verification
- Permission system supports both new granular permissions and legacy permission strings
- Hot Module Replacement (HMR) is enabled for development

## User Roles & Permissions
- **Admin**: Full access to all features and settings
- **Super Moderator**: Granular permissions per module (configurable by admin)
- **Moderator**: Can add and edit content (no delete or admin access)
- **User**: Basic viewing permissions
