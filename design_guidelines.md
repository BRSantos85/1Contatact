# Design Guidelines - Sistema de Registro y Mensajería WhatsApp

## Design Approach
**System**: Modern Enterprise Application Design (inspired by Linear, Notion, and Material Design)
**Justification**: This is a utility-focused data management application requiring clarity, efficiency, and professional credibility. Users will spend extended time entering and managing data, requiring excellent readability and minimal visual fatigue.

**Key Principles**: 
- Functional clarity over visual flourish
- Immediate comprehension of all actions and states
- Professional, trustworthy aesthetic for data handling
- Optimized for repeated daily use

## Core Design Elements

### A. Color Palette

**Dark Mode (Primary)**:
- Background: 222 15% 10% (deep charcoal)
- Surface: 222 13% 15% (elevated surfaces)
- Surface Elevated: 222 12% 18% (cards, modals)
- Primary: 214 85% 55% (professional blue for CTAs)
- Primary Hover: 214 85% 48%
- Success: 142 71% 45% (form validation, sent status)
- Warning: 38 92% 50% (pending actions)
- Error: 0 84% 60% (validation errors)
- Text Primary: 0 0% 98%
- Text Secondary: 0 0% 70%
- Border: 222 10% 25%

**Light Mode**:
- Background: 0 0% 98%
- Surface: 0 0% 100%
- Surface Elevated: 210 17% 98%
- Primary: 214 90% 50%
- Text Primary: 222 20% 15%
- Text Secondary: 222 10% 45%
- Border: 220 13% 90%

### B. Typography

**Font Family**: 
- Primary: 'Inter' (Google Fonts) - excellent readability for forms and data
- Monospace: 'JetBrains Mono' - for DPI numbers, phone numbers

**Hierarchy**:
- Page Titles: text-3xl font-semibold (Dashboard, Personas Registradas)
- Section Headers: text-xl font-medium
- Form Labels: text-sm font-medium text-secondary
- Input Text: text-base
- Table Headers: text-xs font-semibold uppercase tracking-wide
- Table Data: text-sm
- Buttons: text-sm font-medium
- Helper Text: text-xs text-secondary

### C. Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16, 20 exclusively
- Form field spacing: space-y-6
- Section padding: p-6 to p-8
- Component margins: mb-8 between major sections
- Card padding: p-6
- Table cell padding: px-4 py-3
- Button padding: px-6 py-2.5

**Grid System**:
- Form layouts: Single column max-w-2xl for optimal readability
- Dashboard cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
- Data tables: Full width with horizontal scroll on mobile

### D. Component Library

**Authentication Pages**:
- Centered card (max-w-md) on neutral background
- Logo/brand at top
- Single-column form with clear labels above inputs
- Primary button full-width
- Link to alternate action below (¿Ya tienes cuenta? / ¿No tienes cuenta?)
- Minimal decoration - focus on clarity

**Navigation**:
- Sidebar navigation (desktop): w-64 fixed with user profile at bottom
- Top bar (mobile): with hamburger menu
- Active state: subtle background color + left border accent
- Navigation items: Icon + Label in horizontal layout
- Sections: Dashboard, Registrar Persona, Personas Registradas, Enviar WhatsApp, Configuración

**Forms** (Registro de Personas):
- Clear section title with icon
- Labels: Above inputs, font-medium, text-sm
- Inputs: Consistent height h-11, rounded-lg borders, focus ring with primary color
- Required indicators: Red asterisk next to label
- Input groups for related fields (Colonia + Zona in 2-column grid)
- Validation: Inline error messages below fields in error color
- Date picker: Native input with calendar icon
- Phone input: Prefix (+502) locked, monospace font
- Submit button: Primary, prominent, bottom-right alignment
- Cancel/Clear: Secondary button, bottom-left

**Data Tables**:
- Sticky header with subtle shadow on scroll
- Zebra striping (subtle) for row differentiation
- Hover state on rows: slight background change
- Action buttons: Icon buttons in last column (Ver, Editar, Eliminar)
- Pagination: Bottom-right with page numbers
- Search/Filter bar: Top of table, full-width input + filter dropdown buttons
- Empty state: Centered icon + message when no data

**WhatsApp Messaging Interface**:
- Two-panel layout: Left (segmentation controls), Right (message preview)
- Segmentation filters: Checkbox groups for Colonia, Zona with counts
- Selected contacts summary: Badge showing "45 contactos seleccionados"
- Message composer: Textarea with character count
- Preview panel: Phone mockup showing message as it will appear
- Send button: Large, primary, with confirmation modal

**Dashboard Cards**:
- Metric cards: Icon + Label + Large number + Trend indicator
- Grid layout for multiple metrics
- Quick actions: Card with list of common tasks
- Recent activity: Timeline-style list

**Modals/Overlays**:
- Centered overlay with backdrop blur
- White/dark surface based on theme
- Clear header with close button
- Content area with appropriate padding
- Action buttons: Right-aligned, primary + secondary

### E. Interactive Elements

**Buttons**:
- Primary: Solid background, white text, hover state slightly darker
- Secondary: Outline style with border, hover fills with subtle background
- Danger: Red color scheme for destructive actions
- Icon buttons: Square p-2, subtle hover background
- Loading state: Spinner replacing text, button disabled

**Form Validation**:
- Real-time validation on blur
- Success: Green checkmark icon, green border
- Error: Red border, error icon, error message below
- Required field indicators visible before interaction

**Feedback**:
- Toast notifications: Top-right corner, auto-dismiss
- Success: Green with checkmark icon
- Error: Red with X icon
- Info: Blue with info icon
- Loading states: Skeleton screens for data tables, spinner for actions

**No decorative animations** - only functional feedback (form validation, loading states, transitions between views should be instant or very quick <150ms)

## Images

**No hero images required** - this is a utility application focused on functionality.

**Icons only**:
- Use Heroicons (outline style) throughout via CDN
- Navigation icons: 24x24
- Form field icons: 20x20
- Table action icons: 16x16
- Dashboard metric icons: 32x32

## Accessibility & Theme

- Full dark mode support with toggle in user menu
- Consistent dark mode across all inputs, selects, and text areas
- All form inputs must maintain theme consistency
- Focus indicators: 2px ring in primary color
- Minimum contrast ratio 4.5:1 for all text
- Form labels always associated with inputs
- Error messages announced to screen readers

## Spanish Language Considerations

- All UI text in Spanish (buttons, labels, messages)
- Date formats: DD/MM/YYYY
- Number formats: Use periods for thousands, commas for decimals
- Form validation messages in clear Spanish
- Professional, formal tone (usted form where appropriate)