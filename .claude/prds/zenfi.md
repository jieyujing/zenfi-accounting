---
name: zenfi
description: Minimalist Vue.js accounting web app for quick expense tracking with visual insights
status: backlog
created: 2025-09-16T08:15:15Z
---

# PRD: ZenFi - Minimalist Accounting Web App

## Executive Summary

ZenFi is a minimalist Vue.js-based accounting web application designed to help users track expenses and income with minimal friction. The core mission is to enable users to complete daily accounting tasks with the fewest possible operations while providing visual insights into spending habits through intuitive data visualization.

## Problem Statement

### What problem are we solving?
Current accounting apps are either too complex for casual users or lack the simplicity needed for quick daily expense tracking. Users need a solution that:
- Requires minimal time investment (≤15 seconds per transaction)
- Works offline-first for reliability
- Provides meaningful insights without overwhelming complexity
- Adapts to different user types (freelancers, students, etc.)

### Why is this important now?
- Growing gig economy requires flexible expense tracking
- Users increasingly prefer web apps over native apps
- Demand for privacy-focused, local-first applications is rising

## User Stories

### Primary User Personas

**Freelancer (Primary)**
- **Background**: Manages multiple projects with varying income streams
- **Pain Points**: Mixed project expenses, poor categorization, tax preparation complexity
- **Goals**: Separate project costs, track business vs personal expenses

**Student (Secondary)**
- **Background**: Limited budget, expense-conscious lifestyle
- **Pain Points**: Budget overspending, lack of spending awareness
- **Goals**: Stay within monthly budget, understand spending patterns

### Detailed User Journeys

**Daily Expense Logging**
1. User opens ZenFi web app
2. Quick form appears (amount, category, optional note)
3. User enters expense in ≤15 seconds
4. Data saves locally, instant feedback provided
5. Transaction appears in recent list

**Monthly Review**
1. User navigates to dashboard
2. Views pie chart of spending by category
3. Compares current month to previous months
4. Identifies spending trends and outliers

**Category Management**
1. User accesses category settings
2. Creates custom categories for specific needs
3. Assigns colors/icons for visual recognition
4. Archives unused categories

## Requirements

### Functional Requirements

**Core Features (MVP)**
- Quick expense/income entry form
- Custom category creation and management
- Local data storage (IndexedDB/localStorage)
- Basic data visualization (pie charts using Chart.js)
- Transaction history with filtering
- Data export (CSV format)

**Phase 2 Features**
- User authentication system
- Multi-device synchronization
- Advanced charts (monthly/yearly trends)
- PDF export functionality
- Budget setting and alerts
- Project/tag-based filtering

### User Interactions and Flows

**Primary Flow: Quick Entry**
```
Home Screen → Quick Entry Form → Category Selection → Save → Visual Confirmation
```

**Secondary Flow: Data Review**
```
Dashboard → Chart View → Filter Options → Export Data
```

### Non-Functional Requirements

**Performance Expectations**
- Single transaction entry: ≤15 seconds average
- Support for 1000+ transactions with smooth rendering
- Offline-first architecture with instant local saves
- Virtual scrolling for large transaction lists

**Security Considerations**
- Local data encryption using simple AES
- No sensitive data transmission in MVP
- Optional cloud sync with end-to-end encryption

**Scalability Needs**
- Modular Vue 3 architecture for feature additions
- Progressive Web App (PWA) capabilities
- Responsive design for mobile/desktop

## Success Criteria

### Measurable Outcomes
- **Core Metric**: Average transaction entry time ≤15 seconds
- **User Engagement**: Weekly active user retention ≥60%
- **Performance**: App load time ≤2 seconds
- **Usability**: ≤3 clicks to complete basic expense entry

### Key Metrics and KPIs
- Daily active transactions per user
- Category customization adoption rate
- Export feature usage frequency
- User session duration (optimal: 1-3 minutes)

## Technical Architecture

### Technology Stack
- **Frontend**: Vue 3 + Vite + Tailwind CSS
- **State Management**: Pinia (Vue store)
- **Charts**: Chart.js for data visualization
- **Storage**: IndexedDB for offline persistence
- **Build Tool**: Vite for fast development

### MVP Backend Strategy
- Pure frontend application (no backend required)
- Local storage for all data
- Static hosting (Vercel, Netlify)

### Future Backend (Phase 2)
- **API**: Node.js + Express
- **Database**: SQLite for lightweight deployment
- **Sync**: Firebase for real-time synchronization
- **Authentication**: JWT-based or Firebase Auth

## Constraints & Assumptions

### Technical Limitations
- Browser storage limits (typically 5-10MB for localStorage)
- No real-time collaboration in MVP
- Limited to modern browsers (Chrome, Firefox, Safari latest versions)

### Timeline Constraints
- MVP delivery: 4-6 weeks
- Phase 2 features: Additional 6-8 weeks

### Resource Limitations
- Single developer initially
- No backend infrastructure costs in MVP
- Minimal third-party service dependencies

## Out of Scope

### Explicitly NOT Building
- Multi-user collaboration features
- Advanced accounting features (double-entry bookkeeping)
- Integration with banking APIs
- Complex reporting beyond basic charts
- Mobile native applications (web-first approach)
- Real-time notifications or alerts system
- Complex budgeting tools with multiple categories

## Dependencies

### External Dependencies
- Chart.js library for data visualization
- Tailwind CSS for styling framework
- Vue 3 ecosystem and tooling

### Internal Team Dependencies
- HTML page designs (already completed)
- UI/UX specifications for Vue components
- Testing strategy and implementation

### Future Dependencies (Phase 2)
- Backend infrastructure setup
- Database migration tools
- Cloud storage/sync service integration
- User authentication system

## Implementation Phases

### Phase 1 (MVP - 4-6 weeks)
1. Vue 3 project setup with existing HTML integration
2. Quick entry form implementation
3. Local storage and data persistence
4. Basic chart visualization
5. Category management system
6. CSV export functionality

### Phase 2 (Enhanced Features - 6-8 weeks)
1. User authentication implementation
2. Backend API development
3. Multi-device synchronization
4. Advanced chart features
5. PDF export capability
6. Budget alerts and tracking

## Risk Mitigation

### Technical Risks
- **Browser compatibility**: Comprehensive testing across target browsers
- **Data loss**: Robust local storage with backup mechanisms
- **Performance**: Virtual scrolling and data pagination strategies

### User Adoption Risks
- **Complexity creep**: Maintain strict focus on simplicity
- **Feature discoverability**: Clear onboarding and intuitive UI design
- **Data migration**: Seamless upgrade path from local to cloud storage