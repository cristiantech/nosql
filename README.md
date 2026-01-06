# 📦 MongoDB – Modelado de Datos y Validaciones

## 🔗 Estrategias de relaciones

### 1. Embebido (Embedding)

Se recomienda cuando:
- Los datos se consultan juntos
- El tamaño del subdocumento no crece indefinidamente

```json
{
  "orderId": 1,
  "customer": {
    "name": "Ana",
    "email": "ana@email.com"
  }
}
```

### 2. Referenciado (Referencing)

Útil cuando:
- Los datos son compartidos por varias colecciones
- El volumen de datos es grande
- Se requiere reutilización

```json
{
  "orderId": 1,
  "customerId": "ObjectId(\"abc123\")"
}
```

---

## ✅ Validaciones en MongoDB

MongoDB permite definir reglas de validación a nivel de colección usando JSON Schema.

```js
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email", "age"],
      properties: {
        name: {
          bsonType: "string",
          description: "Debe ser un texto y es obligatorio"
        },
        email: {
          bsonType: "string",
          pattern: "^.+@.+$",
          description: "Formato de email válido"
        },
        age: {
          bsonType: "int",
          minimum: 18,
          description: "Debe ser mayor o igual a 18"
        }
      }
    }
  }
})
```

---

## 🧪 Validaciones a nivel de esquema (Mongoose)

```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      minlength: 3
    },
    email: {
      type: String,
      required: true,
      unique: true,
      match: /.+@.+\..+/
    },
    age: {
      type: Number,
      min: 18
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model("User", userSchema);
```

---

## 📈 Índices y restricciones

### Índice único

```js
db.users.createIndex(
  { email: 1 },
  { unique: true }
)
```

### Índices compuestos

```js
db.orders.createIndex(
  { userId: 1, createdAt: -1 }
)
```
