# Contributing to Chrome Extension Security Tool

Thank you for your interest in contributing to the Chrome Extension Security Tool! This guide will help you get started with contributing to this open-source project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Process](#development-process)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)
- [Security Issues](#security-issues)

## Code of Conduct

This project follows a standard code of conduct. By participating, you agree to:

- Use welcoming and inclusive language
- Be respectful of differing viewpoints and experiences
- Gracefully accept constructive criticism
- Focus on what is best for the community
- Show empathy towards other community members

## Getting Started

### Prerequisites

Before contributing, ensure you have:
- Node.js 18+ installed
- Git configured with your GitHub account
- Basic knowledge of TypeScript, React, and Express.js
- Understanding of Chrome extension development (for extension-related contributions)

### Setup Development Environment

1. **Fork and Clone**
```bash
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/YOUR_USERNAME/chrome-extension-security-tool.git
cd chrome-extension-security-tool

# Add upstream remote
git remote add upstream https://github.com/ORIGINAL_OWNER/chrome-extension-security-tool.git
```

2. **Install Dependencies**
```bash
npm install
```

3. **Environment Setup**
```bash
# Copy environment template
cp .env.example .env

# Configure your local database
# See .env.example for required variables
```

4. **Database Setup**
```bash
# Initialize database
npm run db:push

# Verify setup
npm run db:studio
```

5. **Start Development Server**
```bash
npm run dev
```

### Project Structure Understanding

Familiarize yourself with the project structure:
- `client/` - React frontend application
- `server/` - Express.js backend API
- `shared/` - Shared types and database schemas
- `docs/` - Project documentation
- `attached_assets/` - Chrome extension files

## Development Process

### Branching Strategy

We use a Git Flow-inspired branching model:

- `main` - Production-ready code
- `develop` - Integration branch for features
- `feature/*` - New features and enhancements
- `bugfix/*` - Bug fixes
- `hotfix/*` - Critical production fixes

### Workflow

1. **Create Feature Branch**
```bash
# Update your fork
git fetch upstream
git checkout main
git merge upstream/main

# Create feature branch
git checkout -b feature/your-feature-name
```

2. **Make Changes**
- Write clean, documented code
- Follow existing coding patterns
- Add tests for new functionality
- Update documentation as needed

3. **Test Changes**
```bash
# Run type checking
npm run check

# Run tests (when available)
npm test

# Test in browser
npm run dev
```

4. **Commit Changes**
```bash
# Stage changes
git add .

# Commit with descriptive message
git commit -m "feat: add new security rule validation

- Implement custom rule validation logic
- Add tests for validation functions
- Update documentation with examples"
```

5. **Push and Create PR**
```bash
# Push to your fork
git push origin feature/your-feature-name

# Create pull request on GitHub
```

## Coding Standards

### TypeScript Guidelines

- **Strict Mode**: Use TypeScript strict mode settings
- **Type Safety**: Avoid `any` types, prefer explicit typing
- **Interfaces**: Use interfaces for object shapes, types for unions
- **Naming**: Use PascalCase for types/interfaces, camelCase for variables

```typescript
// Good
interface SecurityAnalysis {
  id: string;
  vulnerabilities: Vulnerability[];
  score: number;
}

const analyzeExtension = (files: ExtensionFile[]): SecurityAnalysis => {
  // Implementation
};

// Avoid
const analyzeExtension = (files: any): any => {
  // Implementation
};
```

### React Guidelines

- **Functional Components**: Use function components with hooks
- **Custom Hooks**: Extract complex logic into custom hooks
- **Props**: Define clear prop interfaces
- **Performance**: Use React.memo for expensive components

```typescript
// Good
interface SecurityCardProps {
  analysis: SecurityAnalysis;
  onViewDetails: (id: string) => void;
}

export function SecurityCard({ analysis, onViewDetails }: SecurityCardProps) {
  return (
    <Card data-testid="card-security-analysis">
      <CardHeader>
        <CardTitle data-testid="text-analysis-id">{analysis.id}</CardTitle>
      </CardHeader>
      <CardContent>
        <Button 
          data-testid="button-view-details"
          onClick={() => onViewDetails(analysis.id)}
        >
          View Details
        </Button>
      </CardContent>
    </Card>
  );
}
```

### Backend Guidelines

- **RESTful APIs**: Follow REST conventions
- **Error Handling**: Implement comprehensive error handling
- **Validation**: Use Zod for request validation
- **Security**: Follow security best practices

```typescript
// Good
app.post('/api/security-analyses', async (req, res) => {
  try {
    const validatedData = securityAnalysisSchema.parse(req.body);
    const result = await storage.createSecurityAnalysis(validatedData);
    res.json(result);
  } catch (error) {
    if (error instanceof z.ZodError) {
      return res.status(400).json({ 
        error: 'Validation failed',
        details: error.errors 
      });
    }
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

### CSS and Styling

- **Tailwind CSS**: Use Tailwind utility classes
- **Component Variants**: Use class-variance-authority for component variants
- **Responsive Design**: Follow mobile-first approach
- **Dark Mode**: Support both light and dark themes

```typescript
// Good
const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md font-medium transition-colors",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
);
```

### Database Guidelines

- **Schema First**: Define schemas in `shared/schema.ts`
- **Type Safety**: Use Drizzle ORM type inference
- **Migrations**: Create proper migrations for schema changes
- **Indexing**: Add appropriate database indexes

```typescript
// Good
export const securityAnalysesTable = pgTable('security_analyses', {
  id: text('id').primaryKey().$defaultFn(() => nanoid()),
  userId: text('user_id').references(() => usersTable.id),
  status: text('status').$type<'pending' | 'completed' | 'failed'>(),
  score: integer('score'),
  createdAt: timestamp('created_at').defaultNow(),
});

export const insertSecurityAnalysisSchema = createInsertSchema(securityAnalysesTable);
export type InsertSecurityAnalysis = z.infer<typeof insertSecurityAnalysisSchema>;
export type SelectSecurityAnalysis = typeof securityAnalysesTable.$inferSelect;
```

## Testing Guidelines

### Test Structure

- **Unit Tests**: Test individual functions and components
- **Integration Tests**: Test API endpoints and workflows
- **E2E Tests**: Test complete user flows

### Testing Patterns

```typescript
// Component Testing
describe('SecurityCard Component', () => {
  const mockAnalysis = {
    id: 'test-123',
    score: 85,
    vulnerabilities: []
  };

  test('renders analysis information', () => {
    render(<SecurityCard analysis={mockAnalysis} onViewDetails={jest.fn()} />);
    
    expect(screen.getByTestId('text-analysis-id')).toHaveTextContent('test-123');
    expect(screen.getByTestId('button-view-details')).toBeInTheDocument();
  });

  test('calls onViewDetails when button clicked', () => {
    const mockOnViewDetails = jest.fn();
    render(<SecurityCard analysis={mockAnalysis} onViewDetails={mockOnViewDetails} />);
    
    fireEvent.click(screen.getByTestId('button-view-details'));
    expect(mockOnViewDetails).toHaveBeenCalledWith('test-123');
  });
});

// API Testing
describe('Security Analysis API', () => {
  test('POST /api/security-analyses creates analysis', async () => {
    const analysisData = {
      files: [{ name: 'manifest.json', content: '{}' }]
    };

    const response = await request(app)
      .post('/api/security-analyses')
      .send(analysisData)
      .expect(200);

    expect(response.body).toHaveProperty('id');
    expect(response.body.status).toBe('pending');
  });
});
```

## Pull Request Process

### PR Requirements

Before submitting a pull request:

- [ ] Code follows project coding standards
- [ ] All tests pass (when test suite is available)
- [ ] Type checking passes (`npm run check`)
- [ ] Documentation is updated for new features
- [ ] Commit messages follow conventional format
- [ ] No sensitive information in code or commits

### PR Template

When creating a pull request, include:

```markdown
## Description
Brief description of the changes and the problem they solve.

## Type of Change
- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing completed

## Screenshots (if applicable)
Add screenshots for UI changes.

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Code is commented where necessary
- [ ] Documentation updated
- [ ] No merge conflicts
```

### Review Process

1. **Automated Checks**: CI/CD pipeline runs automated checks
2. **Code Review**: Maintainers review code quality and design
3. **Testing**: Changes are tested in development environment
4. **Approval**: At least one maintainer approval required
5. **Merge**: Squash and merge into main branch

## Issue Reporting

### Bug Reports

When reporting bugs, include:

```markdown
## Bug Description
Clear and concise description of the bug.

## To Reproduce
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

## Expected Behavior
What you expected to happen.

## Screenshots
If applicable, add screenshots.

## Environment
- OS: [e.g. macOS, Windows, Linux]
- Browser: [e.g. Chrome 91, Firefox 89]
- Node.js version: [e.g. 18.16.0]
- Project version: [e.g. 1.0.0]

## Additional Context
Any other context about the problem.
```

### Feature Requests

For new features:

```markdown
## Feature Description
Clear and concise description of the feature.

## Problem Statement
What problem does this feature solve?

## Proposed Solution
Describe your preferred solution.

## Alternatives Considered
Other solutions you've considered.

## Additional Context
Screenshots, mockups, or examples.
```

## Security Issues

For security-related issues:

- **DO NOT** create public GitHub issues
- Email security concerns to: security@chrome-extension-tool.com
- Include detailed steps to reproduce
- Allow reasonable time for response before public disclosure

## Recognition

Contributors will be recognized in:
- Project README contributors section
- Release notes for significant contributions
- Annual contributor recognition posts

## Getting Help

If you need help with contributions:

- **Documentation**: Check the `/docs` directory
- **Discussions**: Use GitHub Discussions for questions
- **Issues**: Create issues for bugs or feature requests
- **Email**: Contact maintainers for sensitive topics

## License

By contributing to this project, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to the Chrome Extension Security Tool! Your efforts help make browser security more accessible and robust for everyone.