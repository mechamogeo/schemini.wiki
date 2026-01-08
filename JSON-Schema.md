# JSON Schema

schemini provides bidirectional conversion between schemini schemas and JSON Schema (Draft 2020-12).

## Convert to JSON Schema

Use `s.toJsonSchema()` to convert a schemini schema to JSON Schema:

```typescript
import { s } from "@schemini/core";

const userSchema = s.object({
  name: s.string().min(1),
  email: s.string().email(),
  age: s.number().int().optional(),
});

const jsonSchema = s.toJsonSchema(userSchema);
```

Output:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "minLength": 1
    },
    "email": {
      "type": "string",
      "format": "email"
    },
    "age": {
      "type": "integer"
    }
  },
  "required": ["name", "email"]
}
```

## Convert from JSON Schema

Use `s.fromJsonSchema()` to create a schemini schema from JSON Schema:

```typescript
import { s } from "@schemini/core";

const jsonSchema = {
  type: "object",
  properties: {
    title: { type: "string", minLength: 1 },
    count: { type: "integer", minimum: 0 },
  },
  required: ["title"],
};

const schema = s.fromJsonSchema(jsonSchema);
const result = schema.parse({ title: "Hello", count: 42 });
```

## Type Mapping

### schemini to JSON Schema

| schemini | JSON Schema |
|----------|-------------|
| `s.string()` | `{ "type": "string" }` |
| `s.string().min(1)` | `{ "type": "string", "minLength": 1 }` |
| `s.string().max(100)` | `{ "type": "string", "maxLength": 100 }` |
| `s.string().email()` | `{ "type": "string", "format": "email" }` |
| `s.string().uuid()` | `{ "type": "string", "format": "uuid" }` |
| `s.string().date()` | `{ "type": "string", "format": "date" }` |
| `s.string().datetime()` | `{ "type": "string", "format": "date-time" }` |
| `s.string().pattern(/abc/)` | `{ "type": "string", "pattern": "abc" }` |
| `s.number()` | `{ "type": "number" }` |
| `s.number().int()` | `{ "type": "integer" }` |
| `s.number().min(0)` | `{ "type": "number", "minimum": 0 }` |
| `s.number().max(100)` | `{ "type": "number", "maximum": 100 }` |
| `s.boolean()` | `{ "type": "boolean" }` |
| `s.literal("foo")` | `{ "const": "foo" }` |
| `s.enum(["a", "b"])` | `{ "enum": ["a", "b"] }` |
| `s.array(s.string())` | `{ "type": "array", "items": { "type": "string" } }` |
| `s.union([s.string(), s.number()])` | `{ "anyOf": [...] }` |

### JSON Schema to schemini

| JSON Schema | schemini |
|-------------|----------|
| `{ "type": "string" }` | `s.string()` |
| `{ "type": "number" }` | `s.number()` |
| `{ "type": "integer" }` | `s.number().int()` |
| `{ "type": "boolean" }` | `s.boolean()` |
| `{ "type": "array" }` | `s.array()` |
| `{ "type": "object" }` | `s.object()` |
| `{ "enum": [...] }` | `s.enum([...])` |
| `{ "const": "value" }` | `s.literal("value")` |
| `{ "anyOf": [...] }` | `s.union([...])` |
| `{ "oneOf": [...] }` | `s.union([...])` |

## Use Cases

### API Documentation

Generate OpenAPI-compatible schemas:

```typescript
const requestBodySchema = s.object({
  username: s.string().min(3).max(20),
  password: s.string().min(8),
});

const openApiSchema = s.toJsonSchema(requestBodySchema);
// Use in OpenAPI spec
```

### Form Validation

Use JSON Schema with form libraries:

```typescript
const formSchema = s.object({
  name: s.string().nonempty(),
  email: s.string().email(),
  age: s.number().int().min(18).optional(),
});

// Generate JSON Schema for form library
const jsonSchema = s.toJsonSchema(formSchema);

// Also validate with schemini
const result = formSchema.safeParse(formData);
```

### Schema Storage

Store and retrieve schemas as JSON:

```typescript
// Save schema as JSON
const schemaJson = JSON.stringify(s.toJsonSchema(mySchema));
saveToDatabase(schemaJson);

// Later, restore and validate
const storedSchema = JSON.parse(loadFromDatabase());
const schema = s.fromJsonSchema(storedSchema);
schema.parse(data);
```

## Limitations

Some schemini features cannot be fully represented in JSON Schema:

- `refine()` - Custom validation functions cannot be serialized
- `transform()` - Transformations are runtime-only
- Some complex coercion rules

When converting from JSON Schema, some features may not have direct equivalents in schemini.

## Related Pages

- [[API Reference]] - Complete API documentation
- [[Getting Started]] - Installation and basic usage
