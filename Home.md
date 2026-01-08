# schemini

A lightweight, TypeScript-first schema validation library with JSON Schema support.

## Quick Links

- [[Getting Started]] - Installation and basic usage
- [[API Reference]] - Complete API documentation
- [[JSON Schema]] - JSON Schema conversion
- [[Internationalization]] - i18n support
- [[Brazilian Validators]] - CPF, CNPJ, CEP validation
- [[Error Handling]] - Working with validation errors
- [[Contributing]] - Development guidelines

## Features

- **TypeScript-first** - Full type inference with `s.infer<>`
- **Zero dependencies** - Lightweight core
- **JSON Schema support** - Bidirectional conversion
- **Brazilian validators** - CPF, CNPJ, CEP built-in
- **Coercion** - Automatic type conversion
- **i18n ready** - Customizable error messages

## Packages

| Package | Description |
|---------|-------------|
| [@schemini/core](https://www.npmjs.com/package/@schemini/core) | Core validation library |
| [@schemini/locale](https://www.npmjs.com/package/@schemini/locale) | i18n support (pt-BR) |

## Example

```typescript
import { s } from "@schemini/core";

const userSchema = s.object({
  name: s.string().min(1),
  email: s.string().email(),
  age: s.number().int().positive().optional(),
});

type User = s.infer<typeof userSchema>;

const user = userSchema.parse({
  name: "John",
  email: "john@example.com"
});
```