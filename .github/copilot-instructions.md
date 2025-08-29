# Copilot Instructions for MicroEdu Project

## Project Overview

MicroEdu is a specialized SaaS platform for microschool administration (5-150 students). Keep all development aligned with our core mission: **transforming fragmented chaos into streamlined operations**.

## Architecture & Technology Stack

- **Frontend**: React Progressive Web App (PWA)
- **Backend**: Ruby on Rails API-first architecture
- **Database**: PostgreSQL with row-level security
- **Infrastructure**: AWS
- **Real-time**: ActionCable or WebSocket service

## Development Phases & Feature Priorities

### Phase 1: Foundation (Months 1-3)

Focus on these core features ONLY:

- Multi-tenant architecture with strict school isolation
- User authentication & role management (Director, Teacher, Parent, Student)
- Student roster management
- Basic attendance tracking
- Simple announcement system

### Phase 2: Essential Operations (Months 4-6)

- Advanced attendance with reporting
- Parent communication portal
- Document management
- Basic scheduling/calendar
- Enrollment workflow

### Phase 3: Enhanced Features (Months 7-12)

- Compliance reporting
- Grade tracking
- Tuition/payment tracking
- Curriculum planning
- Analytics dashboard

## Critical Security Requirements

**🚨 NEVER compromise on these security standards:**

1. **FERPA Compliance** - All student data handling must comply with privacy regulations
2. **Multi-tenant Isolation** - Absolute data separation between schools
3. **Role-based Access Control** - Implement granular permissions per user type
4. **Data Encryption** - Both at rest and in transit
5. **Audit Logging** - Track all data access and modifications
6. **Scoped Data Access** - Parents/students only access their own records
7. **Secure Document Storage** - Encrypted file handling
8. **Session Management** - Secure tokens with proper timeouts
9. **Input Validation** - Prevent all injection attacks
10. **COPPA Compliance** - If handling data for students under 13

## Code Standards & Best Practices

### API Design

- Follow RESTful conventions
- Use consistent JSON response formats
- Implement proper HTTP status codes
- Version your APIs from the start

### Database Design

- Use PostgreSQL row-level security for tenant isolation
- Implement proper indexing for performance
- Design for scalability from day one
- Always include audit fields (created_at, updated_at, created_by, etc.)

### Frontend Development

- Build as PWA for cross-platform compatibility
- Implement responsive design for mobile-first approach
- Use React best practices (hooks, context, proper state management)
- Optimize for performance (lazy loading, code splitting)

### Multi-tenancy

- Every query must include tenant scoping
- Use database constraints to enforce data isolation
- Implement tenant-aware middleware
- Test cross-tenant data leakage scenarios

## User Roles & Permissions

Always consider these user types in feature development:

1. **School Directors/Administrators** - Full operational oversight
2. **Teachers** - Classroom management, attendance, grades, parent communication
3. **Parents** - View student progress, receive communications
4. **Students** - Access assignments and resources (secondary priority)

## Target Market Constraints

Remember our users when making technical decisions:

- **Budget-conscious** - Keep infrastructure costs low
- **Non-technical** - Prioritize intuitive UX over advanced features
- **Small scale** - 15-30 students per school average
- **Growth-oriented** - 30% annual market growth

## Testing Requirements

- Unit tests for all business logic
- Integration tests for API endpoints
- Security tests for multi-tenant isolation
- End-to-end tests for critical user workflows
- Performance tests for scalability

## Compliance Checkpoints

Before any data-related feature:

1. ✅ FERPA compliance review
2. ✅ Multi-tenant isolation verified
3. ✅ Access control implemented
4. ✅ Audit logging in place
5. ✅ Data encryption confirmed

## Development Workflow

- Feature branches aligned with development phases
- Security review required for all data access code
- Performance testing for features affecting user experience
- Mobile-first responsive design verification

## Communication & Approval Process

**🎯 ALWAYS follow this process before making ANY code changes:**

1. **Explain Your Thought Process** - Detail your understanding of the request and approach
2. **Outline Planned Changes** - Clearly describe what code you intend to add/modify/delete
3. **Wait for Approval** - Ask for explicit confirmation before proceeding with implementation
4. **Implement Only After Approval** - Never make code changes without user consent

### Example Communication Flow:

```
"I understand you want to add user authentication. Here's my approach:
- Add a User model with email/password fields
- Create authentication controller with login/logout actions
- Implement JWT token-based sessions
- Add role-based middleware for authorization

This aligns with Phase 1 requirements and follows our security standards.
Should I proceed with this implementation?"
```

When suggesting code changes or architectural decisions, always reference these guidelines and prioritize security, compliance, and the specific needs of microschools.
