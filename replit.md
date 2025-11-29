# Sistema de Registro y Mensajería WhatsApp

## Overview

This is a full-stack web application for managing contact registrations and sending bulk WhatsApp messages with geographic segmentation. The system allows users to:

- Register and manage person records with detailed information (name, DPI, phone, birthdate, location)
- Segment contacts by colony (colonia) and zone (zona)
- Send bulk WhatsApp messages to filtered contact groups
- Configure WhatsApp API credentials (Twilio integration)
- View dashboard statistics and analytics

The application is built for data-intensive workflows requiring professional, efficient interfaces optimized for daily repeated use.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Updates (October 18, 2025)

### Role-Based Access Control System (Latest)
- ✅ **Strict Role Separation** implemented
  - **Admin role**: Full access to all features (dashboard, database, WhatsApp, configuration, user management)
  - **User role**: Limited to person registration and viewing news/announcements
- ✅ **Backend API Protection**
  - All sensitive endpoints protected with `isAdmin` middleware
  - Endpoints protected: `/api/persons` (GET/PATCH/DELETE), `/api/whatsapp/*`, `/api/stats`, `/api/users`
  - Users can only POST to `/api/persons` (create new persons)
- ✅ **Frontend Access Control**
  - Dynamic sidebar based on user role
  - Admin sees: Dashboard, Personas Registradas, Enviar WhatsApp, Configuración, Gestión de Usuarios
  - Regular users see: Novedades, Registrar Persona
  - Protected routes return 404 for unauthorized access
- ✅ **Novedades Page** created for regular users
  - Landing page with system information
  - Usage instructions and welcome message
- ✅ **Database Cleanup**
  - Removed all test users
  - Single admin account: Bryan Santos (ID: 48257817)
- ✅ **Landing Page Login Form**
  - Integrated login form directly on landing page
  - Two tabs: "Usuario" (local auth) and "Administrador" (OIDC)
  - Users can login with credentials immediately without navigation
  - Responsive design with 2-column layout (info + login form)
- ✅ **Testing**: All role-based access controls tested end-to-end successfully

## Recent Updates (October 13, 2025)

### Advanced Filters and Excel Export
- ✅ **Advanced Filtering System** in persons page
  - Search filter: searches by nombre, apellido, DPI, celular
  - Colonia dropdown filter: dynamically populated with unique colonias
  - Zona dropdown filter: dynamically populated with unique zonas
  - Combined filters work together
  - "Limpiar filtros" button appears when filters are active
  - Result counter: "Mostrando X de Y personas"
  - Contextual empty state messages
- ✅ **Excel Export Functionality**
  - Exports all persons to XLSX format
  - File naming: `personas_YYYY-MM-DD_HHmm.xlsx`
  - Formatted columns with appropriate widths
  - Date format: dd/MM/yyyy
  - Phone format: +502 XXXXXXXX
  - Success toast with filename and record count
  - Error handling with user feedback
- ✅ **Testing**: All features tested end-to-end successfully

## Recent Updates (October 12, 2025)

### Individual Person Selection for WhatsApp (Latest)
- ✅ **New 3-column UI** for flexible message targeting
- **Personas Individuales**: Checkbox selection for specific contacts
- **Filtros por Ubicación**: Geographic filters (colonia/zona)
- **Mensaje**: Text area with character count and preview
- Backend supports `personIds[]` filter with priority over location filters
- Fixed critical bug: `getPersonsByFilters` now uses `userId` instead of `createdBy` for non-admin access
- Tested end-to-end: individual selection, multiple selection, and combined filters all working

### Production Deployment Hardening
- ✅ **Health Check Endpoint**: `/api/health` for deployment verification
  - Returns JSON: `{"status":"healthy","timestamp":"...","environment":"..."}`
  - No authentication required
  - Used by Cloud Run for health checks
- ✅ **Robust Error Handling**: Server startup wrapped in try-catch
  - Vite failures fall back to serveStatic (no crashes)
  - Global error handler logs without re-throwing
  - Server error listener handles port collisions gracefully
- ✅ **No Process Exits**: Eliminated crash-causing `process.exit()` calls
  - Vite errors logged but don't stop server
  - Startup failures logged, platform handles restarts

### WhatsApp Delivery Troubleshooting & Webhook
- ⚠️ **Important**: Meta WhatsApp accepts messages (200 OK) but may reject delivery if:
  - Business account not verified → Only test numbers receive messages
  - Recipients not in test number list (sandbox mode)
  - Using free text without approved templates (need 24hr conversation window)
- ✅ **Webhook implemented** at `/api/whatsapp/webhook` for delivery status tracking
- Fixed: Corrected import paths from `.js` to `.ts` for proper logging
- Enhanced logging: Shows formatted numbers and API responses
- 📚 See `WHATSAPP_TROUBLESHOOTING.md` for complete setup guide

### WhatsApp Business API Integration
- ✅ **Fully integrated and operational** using Meta WhatsApp Business API
- Configuration through environment secrets:
  - `WHATSAPP_ACCESS_TOKEN`: Access token from Meta Business
- Phone number: +502 5867 1059
- Phone Number ID: 807940015738281
- WhatsApp Business Account ID: 1246129657272576
- Uses official Meta Graph API (v21.0)

**Features:**
- Sends bulk WhatsApp messages to Guatemala numbers (+502)
- Geographic segmentation by colonia (colony) and zona (zone)
- Individual person selection with checkboxes
- Real-time message preview
- Success/failure tracking with detailed feedback
- Toast notifications showing number of messages sent

### Person Editing Feature
- Implemented full CRUD functionality for person records
- Admins can edit any person record
- Regular users can only edit their own records (based on `userId`)
- Date handling fixed using native Date objects
- Edit dialog pre-fills all fields correctly

## System Architecture

### Frontend Architecture

**Framework**: React 18+ with TypeScript, using Vite as the build tool

**Routing**: Wouter for client-side routing (lightweight alternative to React Router)

**State Management**: 
- TanStack Query (React Query) for server state management and data fetching
- React Hook Form for form state management
- Local component state for UI interactions

**UI Component Library**: shadcn/ui (Radix UI primitives) with custom styling
- Extensive use of Radix UI components for accessibility and headless functionality
- Custom theme system supporting dark/light modes via ThemeProvider
- Tailwind CSS for styling with custom design tokens

**Design System**:
- Follows Modern Enterprise Application Design principles (inspired by Linear, Notion, Material Design)
- Custom color palette with dark mode as primary (deep charcoal backgrounds)
- Typography: Inter for general text, JetBrains Mono for numeric data (DPI, phone numbers)
- Consistent spacing, shadows, and elevation system for visual hierarchy

**Key UI Patterns**:
- Sidebar navigation with mobile responsiveness
- Form validation with Zod schemas
- Toast notifications for user feedback
- Modal dialogs for confirmations and detail views
- Data tables with search and filtering capabilities

### Backend Architecture

**Runtime**: Node.js with Express.js server

**TypeScript**: Full type safety across client, server, and shared code

**API Design**: RESTful API with conventional HTTP methods
- `/api/auth/*` - Authentication endpoints
- `/api/login/local` - Local authentication for regular users
- `/api/users` - User management (admin only)
- `/api/persons` - CRUD operations for person records
- `/api/whatsapp/*` - WhatsApp configuration and message sending
- `/api/stats` - Dashboard statistics

**Authentication**: Dual authentication system
- **Admin users**: OpenID Connect (OIDC) via Replit Auth
- **Regular users**: Local authentication with username/password (bcrypt hashed)
- Session-based authentication with Passport.js (supports both strategies)
- Session storage in PostgreSQL via connect-pg-simple
- Protected routes using isAuthenticated middleware
- Admin-only routes protected with isAdmin middleware

**Authorization & Roles**:
- **Admin role**: Full access to all features, user management, and all person records
- **User role**: Limited to creating persons and viewing only their own records
- **Granular permissions**: `canManageConfig` flag controls access to WhatsApp configuration
- Role-based filtering in storage layer ensures data isolation

**Database Layer**:
- Drizzle ORM for type-safe database operations
- Neon serverless PostgreSQL driver with WebSocket support
- Schema-first approach with Zod validation integration

**Data Models**:
- `users` - User accounts with role (admin/user), authProvider (oidc/local), and permissions
- `localCredentials` - Username/password credentials for local users (password hashed with bcrypt)
- `persons` - Contact records with `createdBy` tracking for data isolation
- `whatsappConfig` - Per-user Twilio API credentials
- `sessions` - Server-side session storage

**Business Logic**:
- Storage abstraction layer (IStorage interface) for data operations
- Role-based data filtering (admins see all, users see only their records)
- Automatic createdBy tracking on person creation
- Form validation using Drizzle-Zod schema integration

### External Dependencies

**Database**: 
- PostgreSQL (via Neon serverless with WebSocket connections)
- Connection managed through DATABASE_URL environment variable
- Drizzle Kit for migrations

**Authentication Providers**:
- **Replit OIDC**: For administrator authentication
  - Requires REPL_ID, ISSUER_URL, and SESSION_SECRET environment variables
- **Passport Local Strategy**: For regular user authentication
  - Uses bcrypt for password hashing (salt rounds: 10)
  - Credentials stored in localCredentials table

**WhatsApp Integration**:
- Twilio API for sending WhatsApp messages
- User-configured credentials (Account SID, Auth Token, Phone Number)
- Stored per-user in whatsappConfig table

**Third-Party Services**:
- Google Fonts (Inter, JetBrains Mono)
- Neon database hosting
- Replit development plugins (cartographer, dev-banner, runtime-error-modal)

**Key npm Dependencies**:
- `@neondatabase/serverless` - PostgreSQL driver
- `drizzle-orm` & `drizzle-kit` - ORM and migrations
- `openid-client` & `passport` & `passport-local` - Dual authentication
- `bcrypt` - Password hashing for local users
- `@tanstack/react-query` - Data fetching/caching
- `react-hook-form` & `@hookform/resolvers` - Form management
- `zod` - Runtime validation
- `date-fns` - Date manipulation
- `tailwindcss` - Styling
- Various Radix UI packages for accessible components

**Development Environment**:
- Vite development server with HMR
- TypeScript strict mode enabled
- Path aliases configured (@/, @shared/, @assets/)
- ESM module system throughout