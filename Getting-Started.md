# Getting Started

This guide will help you get started with schemini, a TypeScript-first schema validation library.

## Installation

```bash
npm install @schemini/core
# or
pnpm add @schemini/core
# or
yarn add @schemini/core
```

For Portuguese (Brazilian) error messages:

```bash
npm install @schemini/locale
```

## Requirements

- Node.js 20.0.0 or higher
- TypeScript 5.0+ (recommended for best type inference)

## Basic Usage

### 1. Import the schema builder

```typescript
import { s } from "@schemini/core";
```

### 2. Define a schema

```typescript
const userSchema = s.object({
  name: s.string().min(1).max(100),
  email: s.string().email(),
  age: s.number().int().positive().optional(),
});
```

### 3. Infer the TypeScript type

```typescript
type User = s.infer<typeof userSchema>;
// Equivalent to:
// type User = {
//   name: string;
//   email: string;
//   age?: number;
// }
```

### 4. Validate data

There are two ways to validate data:

#### Using `parse()` (throws on error)

```typescript
try {
  const user = userSchema.parse({
    name: "John Doe",
    email: "john@example.com",
    age: 30,
  });
  console.log(user); // Validated user object
} catch (error) {
  if (error instanceof ValidationError) {
    console.error(error.issues);
  }
}
```

#### Using `safeParse()` (returns result object)

```typescript
const result = userSchema.safeParse({
  name: "John Doe",
  email: "invalid-email",
});

if (result.success) {
  console.log(result.data); // Validated data
} else {
  console.log(result.error.issues); // Array of validation issues
}
```

## TypeScript Configuration

For best type inference, use the following `tsconfig.json` settings:

```json
{
  "compilerOptions": {
    "strict": true,
    "exactOptionalPropertyTypes": true
  }
}
```

## Next Steps

- [[API Reference]] - Complete API documentation
- [[JSON Schema]] - Convert to/from JSON Schema
- [[Brazilian Validators]] - CPF, CNPJ, CEP validation
- [[Error Handling]] - Working with validation errors
- [[Internationalization]] - Custom error messages
