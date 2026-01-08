# Internationalization (i18n)

schemini supports customizable error messages through the `@schemini/locale` package and custom error maps.

## Using @schemini/locale

### Installation

```bash
npm install @schemini/locale
```

### Portuguese (Brazilian)

```typescript
import { s, setErrorMap } from "@schemini/core";
import { ptBR } from "@schemini/locale/pt-BR";

// Set globally
setErrorMap(ptBR);

// Now all validation errors are in Portuguese
const result = s.string().email().safeParse("invalid");
if (!result.success) {
  console.log(result.error.issues[0].message);
  // "E-mail inválido"
}
```

Or import from the main package:

```typescript
import { ptBR } from "@schemini/locale";
```

## Available Locales

| Locale | Import Path | Language |
|--------|-------------|----------|
| `ptBR` | `@schemini/locale/pt-BR` | Portuguese (Brazil) |

## Custom Error Messages

You can create your own error map for any language or custom messages:

```typescript
import { setErrorMap, type ErrorMapFn } from "@schemini/core";

const customErrorMap: ErrorMapFn = (issue) => {
  switch (issue.code) {
    case "invalid_type":
      return `Expected ${issue.expected}, received ${issue.received}`;
    
    case "too_small":
      if (issue.type === "string") {
        return `Must be at least ${issue.minimum} characters`;
      }
      if (issue.type === "number") {
        return `Must be at least ${issue.minimum}`;
      }
      if (issue.type === "array") {
        return `Must have at least ${issue.minimum} items`;
      }
      break;
    
    case "too_big":
      if (issue.type === "string") {
        return `Must be at most ${issue.maximum} characters`;
      }
      if (issue.type === "number") {
        return `Must be at most ${issue.maximum}`;
      }
      if (issue.type === "array") {
        return `Must have at most ${issue.maximum} items`;
      }
      break;
    
    case "invalid_string":
      if (issue.validation === "email") {
        return "Please enter a valid email address";
      }
      if (issue.validation === "uuid") {
        return "Please enter a valid UUID";
      }
      break;
    
    case "invalid_enum_value":
      return `Must be one of: ${issue.options.join(", ")}`;
    
    case "invalid_cpf":
      return "Invalid CPF number";
    
    case "invalid_cnpj":
      return "Invalid CNPJ number";
    
    case "invalid_cep":
      return "Invalid CEP (postal code)";
  }
  
  // Fallback to default message
  return issue.message;
};

setErrorMap(customErrorMap);
```

## Issue Codes

Here are the main issue codes you can handle:

| Code | Description | Properties |
|------|-------------|------------|
| `invalid_type` | Wrong type | `expected`, `received` |
| `too_small` | Value too small | `type`, `minimum`, `inclusive` |
| `too_big` | Value too big | `type`, `maximum`, `inclusive` |
| `invalid_string` | String validation failed | `validation` |
| `invalid_enum_value` | Invalid enum value | `options`, `received` |
| `invalid_literal` | Invalid literal value | `expected`, `received` |
| `invalid_union` | No union member matched | `unionErrors` |
| `invalid_cpf` | Invalid CPF | - |
| `invalid_cnpj` | Invalid CNPJ | - |
| `invalid_cep` | Invalid CEP | - |
| `invalid_phone` | Invalid phone number | - |
| `custom` | Custom refine error | `message` |

## Per-Validation Messages

You can also provide messages inline:

```typescript
const schema = s.string()
  .min(1, "Name is required")
  .max(100, "Name is too long")
  .refine(
    val => !val.includes(" "),
    "Name cannot contain spaces"
  );
```

## Contributing a New Locale

1. Create a new file in `@schemini/locale/src/` (e.g., `es.ts` for Spanish)
2. Export an error map function:

```typescript
import type { ErrorMapFn } from "@schemini/core";

export const es: ErrorMapFn = (issue) => {
  switch (issue.code) {
    case "invalid_type":
      return `Se esperaba ${issue.expected}, se recibió ${issue.received}`;
    case "too_small":
      if (issue.type === "string") {
        return `Debe tener al menos ${issue.minimum} caracteres`;
      }
      // ... handle other types
    // ... handle other codes
    default:
      return issue.message;
  }
};
```

3. Add the export to `src/index.ts`
4. Update `tsup.config.ts` to include the new entry point
5. Submit a pull request

## Related Pages

- [[Error Handling]] - Working with validation errors
- [[API Reference]] - Complete API documentation
- [[Contributing]] - Development guidelines
