# Copilot Instructions for Spec Kit Test

## Architecture Overview

This is a **Next.js 15** project with **Turbopack** build optimization, featuring a structured specification-driven development workflow. The project combines modern React patterns with a formal feature specification system.

### Key Components

- **Auth System**: Uses `better-auth` with PostgreSQL backend
  - Server config: `src/lib/auth.ts` (exports typed Session/User)
  - Client hooks: `src/lib/auth-client.ts` (exports signIn, signUp, useSession)
  - API routes: `src/app/api/auth/[...all]/route.ts`
- **UI Framework**: shadcn/ui components with Radix UI primitives
  - Components in `src/components/ui/` use `cva` (class-variance-authority) pattern
  - Style utility: `cn()` function in `src/lib/utils.ts` combines clsx + tailwind-merge
- **Feature Specification System**: Structured workflow for feature development
  - Templates in `templates/` directory (spec-template.md, plan-template.md)
  - Shell scripts in `scripts/` for feature branch management

## Development Workflow

### Feature Development Process

1. **Create feature**: `./scripts/create-new-feature.sh "description"`
   - Auto-generates numbered feature branch and directory structure
   - Creates spec from template in `specs/[number]-[name]/`
2. **Setup planning**: `./scripts/setup-plan.sh` (creates implementation plan)
3. **Follow spec template**: Use business-focused requirements (WHAT/WHY, not HOW)

### Build Commands

```bash
npm run dev      # Development with Turbopack (faster)
npm run build    # Production build with Turbopack
npm run start    # Production server
npm run lint     # ESLint
```

## Project-Specific Patterns

### Authentication Integration

- Always import auth hooks from `@/lib/auth-client`, not better-auth directly
- Server components: Use `auth.api.getSession()` from `@/lib/auth`
- Client components: Use `useSession()` hook for user state

### UI Component Structure

- All UI components follow shadcn/ui patterns with `forwardRef` and variant props
- Use `asChild` prop for polymorphic components (Button, etc.)
- Style classes: Always use `cn()` utility for conditional styling

### File Organization

- **App Router**: Pages in `src/app/` with layout.tsx convention
- **Components**: Reusable UI in `src/components/ui/`, business logic components alongside pages
- **Utilities**: Shared functions in `src/lib/`
- **Types**: Inferred from better-auth exports, avoid manual auth types

### Specification-Driven Development

- **New features** must start with spec creation using provided templates
- **Business focus**: Specs describe user needs, not technical implementation
- **Ambiguity handling**: Mark unclear requirements with `[NEEDS CLARIFICATION: question]`
- **Templates**: Follow the structured format in `templates/spec-template.md`

## Environment & Dependencies

- **Database**: PostgreSQL hosted on **Neon** (serverless PostgreSQL)
  - Neon CLI available: `neonctl`
  - Key commands: `neon auth`, `neon projects`, `neon branches`, `neon connection-string`
- **Node.js**: Compatible with Next.js 15 requirements
- **Package Manager**: npm (package-lock.json present)

## Critical Integration Points

- **Auth API**: All auth routes handled by single catch-all route via `toNextJsHandler`
- **Database**: Connection via `process.env.DATABASE_URL` in auth config
- **Better Auth URL**: Client uses `process.env.NEXT_PUBLIC_BETTER_AUTH_URL`

## Common Gotchas

- **Turbopack**: Used for both dev and build - don't override without understanding performance impact
- **Better Auth**: Session types are auto-inferred - import from `@/lib/auth`, not better-auth
- **Scripts**: Feature creation scripts expect git branch workflow - ensure working in git repository
- **Spec Templates**: Remove unused sections entirely rather than marking "N/A"
