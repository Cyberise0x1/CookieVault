# Overview

This is a sophisticated Chrome extension security and backup management tool designed to provide comprehensive protection and intelligent monitoring for browser data. The application features advanced security analysis with vulnerability scanning, encrypted backup systems with multi-cloud synchronization, academic research integration for thesis documentation, and a modern web-based dashboard. Built with a React 18 frontend and Express.js backend, it implements real-time security monitoring, automated backup scheduling, Chrome extension manifest validation, and detailed academic report generation capabilities.

## Recent Changes (2024-01-15)

### Project Organization Improvements
- **Comprehensive Documentation Structure**: Created detailed documentation in `/docs` directory
  - `PROJECT_STRUCTURE.md` - Complete architecture overview
  - `DEVELOPMENT_GUIDE.md` - Setup instructions and coding standards  
  - `API_REFERENCE.md` - Complete API endpoint documentation
  - `SECURITY.md` - Security measures and compliance guidelines
  - `DEPLOYMENT.md` - Production deployment instructions
  - `CHANGELOG.md` - Version history and release notes

- **Enhanced README**: Updated main README with improved structure
  - Added badges for version, license, and tech stack
  - Quick start section with copy-paste commands
  - Clear feature descriptions with emojis for better readability
  - Comprehensive installation and usage instructions
  - Documentation links and contribution guidelines

- **Development Infrastructure**: 
  - `CONTRIBUTING.md` - Complete contributor guidelines and standards
  - `.env.example` - Comprehensive environment configuration template
  - Updated `.gitignore` for better security and organization

- **Better Project Structure**: Organized files logically with clear separation of concerns
  - `/docs` for all documentation
  - `/client` for React frontend
  - `/server` for Express backend
  - `/shared` for shared schemas and types

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **React 18** with TypeScript for the main UI
- **Vite** as the build tool and development server
- **Tailwind CSS** with shadcn/ui component library for styling
- **Wouter** for client-side routing
- **TanStack Query** for server state management and API calls
- **Radix UI** components for accessible, unstyled UI primitives
- Chrome extension popup interface with tabbed navigation

## Backend Architecture  
- **Express.js** server with TypeScript
- **RESTful API** design with structured error handling
- **Drizzle ORM** for database operations with PostgreSQL dialect
- **In-memory storage** implementation with fallback to database
- **ESBuild** for server bundling in production

## Database Design
- **PostgreSQL** database with Drizzle ORM
- Core tables: users, security_analyses, vulnerabilities, security_rules, backup_files, cloud_configurations, academic_reports
- **Neon Database** integration for serverless PostgreSQL
- Schema-first approach with Zod validation

## Security Features
- **Real-time code analysis** with custom security rules engine
- **Vulnerability scanning** with severity classification (critical, high, medium, low)
- **Chrome extension manifest validation** for both v2 and v3
- **Cookie encryption** and secure backup storage
- **Security scoring** system for risk assessment

## Chrome Extension Integration
- **Manifest v3** compatible extension architecture
- **Service worker** background script for scheduled tasks
- **Cookie API** access for backup/restore operations
- **Notifications API** for user alerts
- **Storage API** for local data persistence
- **Context menu** integration for quick actions

## Backup Scheduling System
- **Automated backup scheduling** with hourly, daily, and weekly intervals
- **Real-time next backup calculation** and display
- **Retention period management** (7 days to forever)
- **Incremental and full backup options**
- **Multi-provider synchronization** for scheduled backups
- **Backup statistics tracking** with success rates and storage usage

## Academic Report Generation
- **Thesis documentation system** for cybersecurity master's programs
- **Multiple report templates** (thesis, research paper, technical analysis, methodology study)
- **Automated content generation** using security metrics and backup statistics
- **Export formats** including PDF, DOCX, LaTeX, and Markdown
- **Academic metadata management** (author, institution, supervisor, etc.)
- **Technical appendices** with security analysis data and performance metrics
- **Comprehensive section templates** covering all aspects of cybersecurity research

## State Management
- **TanStack Query** for server state and caching
- **React hooks** for local component state
- **Custom hooks** for security scanning and file operations
- **Query invalidation** patterns for real-time updates

# External Dependencies

## Database Services
- **Neon Database** - Serverless PostgreSQL hosting
- **Drizzle Kit** - Database migrations and schema management

## UI and Styling
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Pre-built accessible components
- **Radix UI** - Low-level UI primitives
- **Lucide React** - Icon library
- **Embla Carousel** - Carousel component

## Development and Build Tools
- **Vite** - Frontend build tool and dev server
- **TypeScript** - Type safety across the application
- **ESLint** - Code linting and formatting
- **PostCSS** - CSS processing with Autoprefixer

## Chrome Extension APIs
- **chrome.cookies** - Cookie management and access
- **chrome.storage** - Local and sync storage
- **chrome.alarms** - Scheduled task management  
- **chrome.notifications** - User notifications
- **chrome.downloads** - File download management

## Security and Analysis
- **Custom security rules engine** - Pattern-based vulnerability detection
- **File validation system** - Chrome extension manifest analysis
- **Encryption utilities** - Backup file protection
- **Risk assessment algorithms** - Security scoring and metrics

## React Ecosystem
- **React Hook Form** with Zod resolvers for form management
- **date-fns** - Date manipulation and formatting
- **clsx** and **class-variance-authority** - Conditional CSS classes
- **cmdk** - Command palette component

## Documentation & Project Organization

### Documentation Structure
- **Comprehensive Guides**: Complete documentation covering all aspects of development, deployment, and contribution
- **API Documentation**: Detailed endpoint documentation with examples and response formats
- **Security Documentation**: Security measures, compliance guidelines, and best practices
- **Developer Onboarding**: Step-by-step guides for new contributors and developers

### Project Management
- **Version Control**: Well-organized Git structure with clear branching strategy
- **Issue Templates**: Standardized templates for bug reports and feature requests
- **Contributing Guidelines**: Detailed process for code contributions and review
- **Environment Configuration**: Comprehensive environment setup with examples

### Code Organization
- **Modular Architecture**: Clean separation between frontend, backend, and shared components
- **Type Safety**: Strict TypeScript configuration across all modules
- **Consistent Patterns**: Established coding standards and conventions
- **Documentation Standards**: Inline documentation and comprehensive README files