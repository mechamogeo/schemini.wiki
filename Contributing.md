# Contributing

Thank you for your interest in contributing to schemini!

## Development Setup

### Prerequisites

- Node.js 20.0.0 or higher
- pnpm 9.x

### Clone and Install

```bash
git clone https://github.com/mechamogeo/schemini.git
cd schemini
pnpm install
```

### Build

```bash
# Build all packages
pnpm build

# Build specific package
pnpm --filter @schemini/core build
```

### Test

```bash
# Run all tests
pnpm test

# Run tests in watch mode
pnpm test:watch

# Run tests with coverage
pnpm --filter @schemini/core test:coverage
```

### Lint and Format

```bash
# Check linting
pnpm lint

# Fix linting issues
pnpm lint:fix

# Format code
pnpm format
```

### Type Check

```bash
pnpm typecheck
```

## Project Structure

```
schemini/
├── packages/
│   ├── core/           # Main validation library
│   │   ├── src/
│   │   │   ├── types/      # Type schemas (string, number, object, etc.)
│   │   │   ├── errors/     # Error handling
│   │   │   ├── json-schema/# JSON Schema conversion
│   │   │   └── validators/ # Brazilian validators
│   │   └── tests/
│   └── locale/         # i18n support
│       └── src/
├── examples/           # Usage examples
└── .github/
    └── workflows/      # CI/CD
```

## Making Changes

### 1. Create a Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

### 2. Make Your Changes

- Follow the existing code style
- Write tests for new functionality
- Update documentation if needed

### 3. Run Tests

```bash
pnpm test
pnpm lint
pnpm typecheck
```

### 4. Create a Changeset

For any user-facing changes:

```bash
pnpm changeset
```

Select the affected packages and describe your changes.

### 5. Submit a Pull Request

- Write a clear PR description
- Reference any related issues
- Ensure CI passes

## Code Style

- We use [Biome](https://biomejs.dev/) for linting and formatting
- TypeScript strict mode is enabled
- Prefer explicit types over `any`
- Use meaningful variable and function names

## Writing Tests

Tests use [Vitest](https://vitest.dev/). Place test files next to the source:

```
src/
├── types/
│   ├── string.ts
│   └── string.test.ts
```

Or in a separate tests directory:

```
tests/
├── types/
│   └── string.test.ts
```

Example test:

```typescript
import { describe, it, expect } from "vitest";
import { s } from "../index";

describe("s.string()", () => {
  it("should validate strings", () => {
    const schema = s.string();
    expect(schema.parse("hello")).toBe("hello");
  });

  it("should reject non-strings", () => {
    const schema = s.string();
    const result = schema.safeParse(123);
    expect(result.success).toBe(false);
  });
});
```

## Adding a New Validator

1. Add the validator function in `src/validators/`
2. Add the method to the appropriate type in `src/types/`
3. Add tests
4. Update documentation

## Adding a New Locale

1. Create a file in `packages/locale/src/` (e.g., `es.ts`)
2. Export an error map function
3. Add export to `src/index.ts`
4. Update `tsup.config.ts` with the new entry point
5. Add to the Available Locales table in [[Internationalization]]

## Commit Messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add new validation method
fix: correct email regex
docs: update API reference
test: add tests for phone validator
chore: update dependencies
```

## Questions?

- Open an issue for bugs or feature requests
- Check existing issues before creating new ones

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
