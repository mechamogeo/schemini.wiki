# API Reference

Complete API documentation for @schemini/core.

## Primitive Types

### String

```typescript
s.string()
  .min(1)           // Minimum length
  .max(100)         // Maximum length
  .length(10)       // Exact length
  .nonempty()       // Alias for min(1)
  .pattern(/regex/) // Custom regex
  .email()          // Email format
  .uuid()           // UUID format
  .date()           // YYYY-MM-DD format
  .datetime()       // ISO 8601 datetime
  .url()            // URL format
```

### Number

```typescript
s.number()
  .int()          // Integer only
  .min(0)         // Minimum value
  .max(100)       // Maximum value
  .positive()     // > 0
  .negative()     // < 0
  .nonnegative()  // >= 0
  .nonpositive()  // <= 0
```

### Boolean

```typescript
s.boolean()
```

## Complex Types

### Object

```typescript
const userSchema = s.object({
  name: s.string(),
  email: s.string().email(),
});

// Object utilities
userSchema.pick(["name"])            // { name: string }
userSchema.omit(["email"])           // { name: string }
userSchema.partial()                 // All fields optional
userSchema.required()                // All fields required
userSchema.extend({ age: s.number() }) // Add new fields
userSchema.strict()                  // Fail on unknown keys
userSchema.passthrough()             // Keep unknown keys
```

### Array

```typescript
const tags = s.array(s.string())
  .min(1)       // Minimum length
  .max(10)      // Maximum length
  .length(5)    // Exact length
  .nonempty()   // Alias for min(1)
```

### Union

```typescript
const stringOrNumber = s.union([s.string(), s.number()]);
type StringOrNumber = s.infer<typeof stringOrNumber>; // string | number
```

### Literal

```typescript
const status = s.literal("active");
type Status = s.infer<typeof status>; // 'active'

// Also works with numbers and booleans
s.literal(42)
s.literal(true)
```

### Enum

```typescript
const role = s.enum(["admin", "user", "guest"] as const);
type Role = s.infer<typeof role>; // 'admin' | 'user' | 'guest'
```

## Modifiers

### Optional

Makes a field optional (allows `undefined`):

```typescript
s.string().optional()  // string | undefined
```

### Nullable

Allows `null` values:

```typescript
s.string().nullable()  // string | null
```

### Nullish

Allows both `null` and `undefined`:

```typescript
s.string().nullish()   // string | null | undefined
```

### Default

Provides a default value when input is `undefined`:

```typescript
s.string().default("")           // Uses "" if undefined
s.number().default(0)            // Uses 0 if undefined
s.array(s.string()).default([])  // Uses [] if undefined
```

## Transform

Transform the output value:

```typescript
const trimmed = s.string().transform(val => val.trim());

const lowercase = s.string()
  .email()
  .transform(val => val.toLowerCase());

const parsed = s.string().transform(val => parseInt(val, 10));
```

## Custom Validation (Refine)

Add custom validation logic:

```typescript
const password = s.string()
  .min(8)
  .refine(val => /[A-Z]/.test(val), "Must contain uppercase")
  .refine(val => /[0-9]/.test(val), "Must contain number")
  .refine(val => /[!@#$%]/.test(val), "Must contain special character");

const positiveEven = s.number()
  .positive()
  .refine(val => val % 2 === 0, "Must be even");
```

## Coercion

Automatic type conversion for form data:

```typescript
const formSchema = s.object({
  age: s.coerce.number().int().min(0),      // "25" → 25
  active: s.coerce.boolean(),                // "true" → true
  count: s.coerce.string(),                  // 123 → "123"
});
```

### Coercion Rules

| Target | Input | Output |
|--------|-------|--------|
| `s.coerce.number()` | `"123"` | `123` |
| `s.coerce.number()` | `"3.14"` | `3.14` |
| `s.coerce.boolean()` | `"true"` | `true` |
| `s.coerce.boolean()` | `"false"` | `false` |
| `s.coerce.boolean()` | `"1"` | `true` |
| `s.coerce.boolean()` | `"0"` | `false` |
| `s.coerce.string()` | `123` | `"123"` |
| `s.coerce.string()` | `true` | `"true"` |

## Type Inference

Use `s.infer<>` to extract the TypeScript type from a schema:

```typescript
const userSchema = s.object({
  id: s.number(),
  name: s.string(),
  email: s.string().email(),
  role: s.enum(["admin", "user"] as const),
  metadata: s.object({
    createdAt: s.string().datetime(),
  }).optional(),
});

type User = s.infer<typeof userSchema>;
// {
//   id: number;
//   name: string;
//   email: string;
//   role: "admin" | "user";
//   metadata?: {
//     createdAt: string;
//   };
// }
```

## Parsing Methods

### parse()

Validates data and returns the result. Throws `ValidationError` on failure:

```typescript
try {
  const user = userSchema.parse(data);
} catch (error) {
  if (error instanceof ValidationError) {
    console.error(error.issues);
  }
}
```

### safeParse()

Validates data and returns a result object (never throws):

```typescript
const result = userSchema.safeParse(data);

if (result.success) {
  // result.data is the validated data
  console.log(result.data);
} else {
  // result.error contains validation errors
  console.log(result.error.issues);
}
```

## Related Pages

- [[JSON Schema]] - Convert schemas to/from JSON Schema
- [[Brazilian Validators]] - CPF, CNPJ, CEP validation
- [[Error Handling]] - Working with validation errors
- [[Internationalization]] - Custom error messages
