# Brazilian Validators

schemini includes built-in validators for common Brazilian document formats.

## CPF Validation

Brazilian individual taxpayer ID (Cadastro de Pessoas Físicas):

```typescript
import { s } from "@schemini/core";

const personSchema = s.object({
  name: s.string(),
  cpf: s.string().cpf(),
});

// Valid formats
personSchema.parse({ name: "João", cpf: "529.982.247-25" }); // With punctuation
personSchema.parse({ name: "João", cpf: "52998224725" });     // Without punctuation
```

The validator checks:
- Correct length (11 digits)
- Valid check digits
- Not a sequence of repeated digits (e.g., "111.111.111-11")

## CNPJ Validation

Brazilian company taxpayer ID (Cadastro Nacional da Pessoa Jurídica):

```typescript
const companySchema = s.object({
  name: s.string(),
  cnpj: s.string().cnpj(),
});

// Valid formats
companySchema.parse({ name: "Empresa", cnpj: "11.222.333/0001-81" }); // With punctuation
companySchema.parse({ name: "Empresa", cnpj: "11222333000181" });     // Without punctuation
```

The validator checks:
- Correct length (14 digits)
- Valid check digits
- Not a sequence of repeated digits

## CEP Validation

Brazilian postal code (Código de Endereçamento Postal):

```typescript
const addressSchema = s.object({
  street: s.string(),
  cep: s.string().cep(),
});

// Valid formats
addressSchema.parse({ street: "Av. Paulista", cep: "01310-100" }); // With hyphen
addressSchema.parse({ street: "Av. Paulista", cep: "01310100" });  // Without hyphen
```

The validator checks:
- Correct length (8 digits)
- Numeric characters only (after removing hyphen)

## Phone Validation

International phone number validation using libphonenumber-js:

```typescript
const contactSchema = s.object({
  name: s.string(),
  phone: s.string().phone(),
});

// Valid formats
contactSchema.parse({ name: "João", phone: "+5511999999999" });
contactSchema.parse({ name: "João", phone: "(11) 99999-9999" });
```

## Currency Validation

Brazilian currency format:

```typescript
const priceSchema = s.object({
  product: s.string(),
  price: s.string().currency(),
});

// Valid formats
priceSchema.parse({ product: "Item", price: "R$ 1.234,56" });
priceSchema.parse({ product: "Item", price: "1.234,56" });
priceSchema.parse({ product: "Item", price: "1234,56" });
```

## Standalone Validators

You can also use the validators directly without schema validation:

```typescript
import {
  isValidCPF,
  isValidCNPJ,
  isValidCEP,
  isValidPhone,
  parseCurrency,
  formatPhone,
} from "@schemini/core/validators";

// Validation functions
isValidCPF("529.982.247-25");        // true
isValidCPF("123.456.789-00");        // false (invalid check digits)

isValidCNPJ("11.222.333/0001-81");   // true
isValidCNPJ("00.000.000/0000-00");   // false (repeated digits)

isValidCEP("01310-100");             // true
isValidCEP("00000-000");             // true (format valid)

isValidPhone("+5511999999999");      // true
isValidPhone("invalid");             // false

// Currency parsing
parseCurrency("R$ 1.234,56");
// { valid: true, value: 1234.56 }

parseCurrency("invalid");
// { valid: false, value: 0 }

// Phone formatting
formatPhone("+5511999999999", "NATIONAL");
// "(11) 99999-9999"

formatPhone("+5511999999999", "INTERNATIONAL");
// "+55 11 99999-9999"
```

## Error Messages

Default error messages for Brazilian validators:

| Validator | Default Message |
|-----------|----------------|
| CPF | "Invalid CPF" |
| CNPJ | "Invalid CNPJ" |
| CEP | "Invalid CEP" |
| Phone | "Invalid phone number" |
| Currency | "Invalid currency format" |

For Portuguese messages, use `@schemini/locale`:

```typescript
import { setErrorMap } from "@schemini/core";
import { ptBR } from "@schemini/locale/pt-BR";

setErrorMap(ptBR);
// Now: "CPF inválido", "CNPJ inválido", etc.
```

## Related Pages

- [[API Reference]] - Complete API documentation
- [[Internationalization]] - Custom error messages
- [[Error Handling]] - Working with validation errors
