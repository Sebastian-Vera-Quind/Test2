# Convenciones de código

> Homogeneidad extrema. El código debe parecer el mismo en todas partes, sin importar quién lo haya escrito.

## Estilo de TypeScript

- **Versión**: TypeScript 5.9+ sobre Node.js (target `esnext`, módulos `nodenext`/ESM). Usa `import ... from 'node:crypto'` para los builtins.
- **`strict` siempre activado**: el proyecto compila con `strict: true`. No se desactivan chequeos por archivo salvo justificación documentada.
- **Prettier manda el formato**: comillas simples `'...'`, `trailingComma: "all"`, 2 espacios por indentación. No se discute el formato a mano: `pnpm format` antes de commitear y `pnpm lint` debe pasar sin errores.
- **ESLint (`recommendedTypeChecked`)**: el linter corre con información de tipos. No se silencian reglas con `// eslint-disable` salvo casos puntuales e inevitables, y siempre con la regla específica nombrada (nunca un disable global de línea).
- **Sin promesas flotantes**: toda promesa sea `await` o se maneja con `.catch()`. En los route handlers de Express se usa `.catch(next)`.
- **Strings**: comillas simples `'...'` siempre (lo impone Prettier). Para interpolar se usan template literals `` `...${x}...` ``, nunca concatenación con `+`.
- **Imports**: agrupar en este orden, separados por línea en blanco — (1) builtins de Node (`node:crypto`), (2) librerías de terceros (`express`, `pino`, `typeorm`), (3) paquetes del workspace (`@insight-ai/*`), (4) imports locales relativos (`./`, `../`). Para importar solo tipos usa `import { type Foo }` o `import type { Foo }`.
- **Logs**: se usa el logger de `pino` (`infra/api/src/logger.ts`), nunca `console.log`. Los logs son estructurados: se pasa un objeto con contexto relevante (`type`, `timestamp`, `transactionId`, etc.) y un mensaje. Se usan los niveles adecuados (`debug`, `info`, `warn`, `error`, `fatal`).
- **Idioma**: el código está en inglés — nombres de variables, funciones, clases, tipos y comentarios. Esto facilita la colaboración internacional y el mantenimiento a largo plazo.
- **Tipado**: tipa explícitamente parámetros y valores de retorno de funciones y métodos públicos. Evita `any` al máximo (el linter con tipos lo penaliza); prefiere tipos específicos, `unknown` cuando el tipo es genuinamente desconocido, y uniones (`A | B`) o `T | undefined`/`T | null` en lugar de valores implícitos.

## Nombres

| **Tipo**                 | **Convención**              | **Ejemplo**                     |
| ------------------------ | --------------------------- | ------------------------------- |
| Archivos de clase/entidad | PascalCase                  | `OrganizationUseCaseService.ts` |
| Archivos de utilidades   | camelCase                   | `logger.ts`, `adapterInjector.ts` |
| Archivos de schema       | kebab + sufijo              | `organization.schema.ts`        |
| Barrels                  | `index.ts`                  | `index.ts`                      |
| Clases                   | PascalCase                  | `OrganizationUseCaseService`    |
| Interfaces / tipos       | PascalCase (sin prefijo `I`) | `Organization`, `Page<T>`       |
| Funciones / métodos      | camelCase                   | `createOrganization()`          |
| Variables                | camelCase                   | `transactionId`                 |
| Constantes               | UPPER_SNAKE                 | `SESSION_EXPIRATION`, `ADMIN_ROLE_NAME` |
| Privadas                 | modificador `private`       | `private readonly dependencies` |
| Paquetes del workspace   | `@insight-ai/<nombre>`      | `@insight-ai/domain-models`     |

> Se usa el modificador `private`/`private readonly` en vez del prefijo `_` para miembros privados de clase.

## Módulos y exports (barrels)

- Cada paquete/carpeta expone su API pública a través de un `index.ts` que re-exporta **solo lo que debe ser consumido desde fuera**, no todo el módulo.
- Los `index.ts` deben ser explícitos sobre qué exponen: usa `export { Foo }` y `export type { FooDependencies }` para separar valores de tipos. Un `export *` es aceptable solo cuando reexporta un submódulo completo cuya API ya es intencionalmente pública (p. ej. el barrel de errores del dominio).
- Si una carpeta no tiene nada que exportar hacia fuera, **no debe existir** su `index.ts`.
- Los paquetes se referencian entre sí con el protocolo `workspace:*`. Respeta las fronteras de la arquitectura hexagonal: `domain` y `application` no importan de `infra` ni de librerías externas; solo `infra/*` conoce TypeORM, Express, pino, etc.

## Entidades vs. modelos

- **Modelos de dominio** (`domain/models/`): interfaces/tipos de TypeScript planos, sin decoradores ni dependencias de infraestructura.
- **Entidades TypeORM** (`infra/driven-adapters/persistence/`): clases decoradas que representan tablas.
- Los repository adapters (out-ports) mapean entre ambos. Ni el dominio ni la aplicación deben ver una entidad de persistencia.

## Comentarios

Por defecto, el código no lleva comentarios: los nombres deben hacer el trabajo. Solo se permiten comentarios cuando explican un **por qué** no obvio (un workaround documentado, una invariante sutil, la razón de un `eslint-disable`). No se comenta el *qué* hace el código si este ya es legible.

## Errores

- Todos los errores personalizados heredan de `InsightError` (definida en `domain/models/src/error/InsightError.ts`) para permitir su manejo centralizado. `InsightError` lleva un `code` HTTP y opcionalmente una `cause`.
- Evita errores genéricos (`Error`, `throw new Error('...')` suelto). Define errores específicos que describan claramente el problema: `NotFoundError`, `DataError`, `ForbiddenError`, `AccessError`.
- Los errores se definen **según la capa** a la que pertenecen: los del dominio en `domain/models/src/error/`; los específicos de otras capas viven en la capa correspondiente.
- El mapeo a HTTP es responsabilidad del middleware de errores (`infra/api/src/middlewares/error.ts`): traduce cualquier `InsightError` a su `code` y cae a `500` para lo no esperado. La lógica de negocio lanza el error de dominio; no fija status codes a mano.

## Identificadores, paginación y sesión

- **IDs**: `crypto.randomUUID()`; todas las entidades usan UUID como clave primaria (tipo `UUID` de `node:crypto`).
- **Permisos**: códigos string con formato `{Resource}:{Action}`.
- **Paginación**: se devuelve el tipo `Page<T>` (`{ items, total, hasNext, totalPages }`).
- **Sesión**: el `Request` de Express se extiende con `session?: SessionData` y `transaction?: { transactionId }`.
- **Timestamps**: toda entidad TypeORM incluye columnas `createdAt` / `updatedAt`.

## Base de datos

- PostgreSQL 16 vía TypeORM con `synchronize: false`: **siempre** migraciones, nunca auto-sync.
- Las migraciones viven en `infra/driven-adapters/persistence/src/migrations/` y se ejecutan con `pnpm migration:run`.
