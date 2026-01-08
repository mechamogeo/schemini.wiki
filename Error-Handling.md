# Error Handling

schemini provides structured error handling with detailed validation issues.

## ValidationError

When using `parse()`, validation failures throw a `ValidationError`:

```typescript
import { s, ValidationError } from "@schemini/core";

const userSchema = s.object({
  name: s.string().min(1),
  email: s.string().email(),
  age: s.number().positive(),
});

try {
  userSchema.parse({
    name: "",
    email: "invalid",
    age: -5,
  });
} catch (error) {
  if (error instanceof ValidationError) {
    console.log(error.issues);
    // [
    //   { path: ["name"], code: "too_small", message: "String must be at least 1 characters" },
    //   { path: ["email"], code: "invalid_string", message: "Invalid email" },
    //   { path: ["age"], code: "too_small", message: "Number must be greater than 0" }
    // ]
  }
}
```

## Safe Parsing

Use `safeParse()` for a non-throwing alternative:

```typescript
const result = userSchema.safeParse(data);

if (result.success) {
  // TypeScript knows result.data is valid
  const user = result.data;
} else {
  // TypeScript knows result.error exists
  for (const issue of result.error.issues) {
    console.log(`${issue.path.join(".")}: ${issue.message}`);
  }
}
```

## Issue Structure

Each validation issue has the following structure:

```typescript
interface ValidationIssue {
  path: (string | number)[];  // Path to the invalid field
  code: string;               // Error code
  message: string;            // Human-readable message
  // Additional properties depending on the error type
}
```

### Path Examples

```typescript
// Root level
{ path: [], ... }

// Object property
{ path: ["email"], ... }

// Nested object
{ path: ["address", "city"], ... }

// Array element
{ path: ["items", 0], ... }

// Array element property
{ path: ["items", 0, "name"], ... }
```

## Issue Codes

| Code | Description | Additional Properties |
|------|-------------|----------------------|
| `invalid_type` | Wrong type received | `expected`, `received` |
| `too_small` | Value below minimum | `type`, `minimum`, `inclusive` |
| `too_big` | Value above maximum | `type`, `maximum`, `inclusive` |
| `invalid_string` | String format invalid | `validation` (email, uuid, etc.) |
| `invalid_enum_value` | Not in enum | `options`, `received` |
| `invalid_literal` | Wrong literal value | `expected`, `received` |
| `invalid_union` | No union member matched | `unionErrors` |
| `unrecognized_keys` | Unknown object keys | `keys` |
| `invalid_cpf` | Invalid CPF | - |
| `invalid_cnpj` | Invalid CNPJ | - |
| `invalid_cep` | Invalid CEP | - |
| `invalid_phone` | Invalid phone | - |
| `custom` | Custom refine error | - |

## Formatting Errors

### Simple List

```typescript
function formatErrors(error: ValidationError): string[] {
  return error.issues.map(issue => {
    const path = issue.path.join(".") || "value";
    return `${path}: ${issue.message}`;
  });
}
```

### Grouped by Field

```typescript
function groupErrors(error: ValidationError): Record<string, string[]> {
  const grouped: Record<string, string[]> = {};
  
  for (const issue of error.issues) {
    const key = issue.path.join(".") || "_root";
    if (!grouped[key]) {
      grouped[key] = [];
    }
    grouped[key].push(issue.message);
  }
  
  return grouped;
}
```

### For Form Libraries

```typescript
function toFormErrors(error: ValidationError): Record<string, string> {
  const errors: Record<string, string> = {};
  
  for (const issue of error.issues) {
    const key = issue.path.join(".");
    // Only keep first error per field
    if (!errors[key]) {
      errors[key] = issue.message;
    }
  }
  
  return errors;
}
```

## Custom Error Messages

### Inline Messages

```typescript
const schema = s.string()
  .min(1, "This field is required")
  .max(100, "Maximum 100 characters")
  .email("Please enter a valid email");
```

### Global Error Map

```typescript
import { setErrorMap, type ErrorMapFn } from "@schemini/core";

const customMap: ErrorMapFn = (issue) => {
  if (issue.code === "too_small" && issue.type === "string" && issue.minimum === 1) {
    return "This field is required";
  }
  return issue.message;
};

setErrorMap(customMap);
```

### Using Locales

```typescript
import { setErrorMap } from "@schemini/core";
import { ptBR } from "@schemini/locale/pt-BR";

setErrorMap(ptBR);
// All messages now in Portuguese
```

## Best Practices

### 1. Always Use safeParse for User Input

```typescript
// Good - doesn't throw
const result = schema.safeParse(userInput);
if (!result.success) {
  return { errors: result.error.issues };
}

// Avoid - can throw unexpectedly
const data = schema.parse(userInput);
```

### 2. Handle All Fields

```typescript
const result = formSchema.safeParse(formData);
if (!result.success) {
  // Show all errors, not just the first one
  const allErrors = result.error.issues.map(i => ({
    field: i.path.join("."),
    message: i.message,
  }));
}
```

### 3. Type Guard for Errors

```typescript
function isValidationError(error: unknown): error is ValidationError {
  return error instanceof ValidationError;
}
```

## Related Pages

- [[Internationalization]] - Custom error messages
- [[API Reference]] - Complete API documentation
- [[Getting Started]] - Installation and basic usage
