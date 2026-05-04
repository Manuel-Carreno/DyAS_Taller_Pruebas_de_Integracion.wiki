# Taller Pruebas de Integración — Registraduría

> Toda la documentación del taller se entrega en el **Wiki del repositorio**. No se requiere PDF; el Wiki es la entrega oficial.

---

## Inicio

- **Dominio:** Registraduría electoral — gestión del padrón de votantes.
- **Propósito del sistema:** Registrar personas como votantes válidos, aplicando reglas de negocio: la persona debe estar viva, ser mayor de edad (18+) y no estar duplicada en el sistema.
- **Miembros del equipo:**
  - Carlos Andres Diaz - Manuel David Carreño - Maria Jose Palomino

---

## Tipos de Pruebas

| Tipo | Descripción | Clase(s) |
|------|-------------|----------|
| **Unitaria con Mockito** | Prueba `Registry` en aislamiento total. El repositorio es un mock; no hay base de datos. | `RegistryWithMockTest`, `RegistryControllerTest` |
| **Integración** | Prueba `Registry` + `RegistryRepository` contra H2 en memoria. Verifica que la capa de aplicación y la infraestructura se conectan correctamente. | `RegistryTest`, `RegistryRepositoryTest` |
| **Sistema (HTTP)** | Levanta el servidor Spring Boot completo en un puerto aleatorio y envía peticiones HTTP reales a `POST /register`. | `RegistryControllerIT` |

---

## Arquitectura Limpia

El proyecto sigue arquitectura limpia con cuatro capas. La dependencia fluye siempre hacia adentro: `delivery` → `application` → `domain`. `infrastructure` implementa los puertos definidos en `application`.

```
┌──────────────────────────────────────────────┐
│  delivery        RegistryController           │  ← recibe HTTP, llama al caso de uso
├──────────────────────────────────────────────┤
│  application     Registry (caso de uso)       │  ← lógica de negocio
│                  RegistryRepositoryPort        │  ← interfaz (puerto de salida)
├──────────────────────────────────────────────┤
│  domain          Person, Gender,              │  ← entidades y resultados
│                  RegisterResult, PersonDTO     │
├──────────────────────────────────────────────┤
│  infrastructure  RegistryRepository (JDBC)    │  ← implementa el puerto con H2/SQL
│                  RegistryRecord               │
└──────────────────────────────────────────────┘
```

**Flujo de una petición POST /register:**

1. `RegistryController` recibe el JSON, construye un `Person` y llama a `Registry.registerVoter(person)`.
2. `Registry` aplica las reglas: null → INVALID, id ≤ 0 → INVALID, no viva → DEAD, menor de 18 → UNDERAGE.
3. Si pasa las reglas, consulta `RegistryRepositoryPort.existsById(id)`. Si ya existe → DUPLICATED.
4. Si no existe, llama a `RegistryRepositoryPort.save(...)` y devuelve VALID.
5. `RegistryRepository` ejecuta las sentencias SQL contra H2 (en pruebas) o la base de datos configurada.

---

## Pruebas de Integración

Las pruebas de integración conectan el caso de uso `Registry` con `RegistryRepository` usando **H2 en memoria** (`jdbc:h2:mem:regdb`). Antes de cada prueba se inicializa el esquema y se limpian los datos con `initSchema()` y `deleteAll()`.

**Clase: `RegistryTest`** — 4 pruebas, todas pasaron.

| Prueba | Entrada | Resultado esperado | Verifica en BD |
|--------|---------|--------------------|----------------|
| `shouldReturnValidWhenPersonIsEligibleAndUnique` | Ana, id=100, edad=30, viva | VALID | `existsById(100)` = true |
| `shouldReturnDuplicatedWhenDocumentAlreadyExists` | Dos personas con id=100 | VALID luego DUPLICATED | sigue existiendo solo uno |
| `shouldReturnUnderageWhenPersonAgeIsBelow18` | Luis, id=200, edad=17, vivo | UNDERAGE | `existsById(200)` = false |
| `shouldReturnDeadWhenPersonIsNotAlive` | Carlos, id=300, edad=45, no vivo | DEAD | `existsById(300)` = false |

**Clase: `RegistryRepositoryTest`** — 5 pruebas, todas pasaron.

| Prueba | Qué verifica |
|--------|-------------|
| `shouldPersistAndFindRecordById` | Guarda id=700 y lo recupera con nombre, edad y estado correcto |
| `shouldReturnFalseWhenIdDoesNotExist` | `existsById(999)` y `findById(999)` devuelven false/empty |
| `shouldDeleteAllRecords` | Guarda dos registros, borra todo, ambos desaparecen |
| `shouldThrowIllegalStateWhenSavingDuplicatedId` | Guardar id=900 dos veces lanza `IllegalStateException` con mensaje "No fue posible guardar" |
| `shouldThrowIllegalStateWhenConnectionIsInvalid` | URL JDBC inválida lanza `IllegalStateException` con mensaje "No fue posible consultar existencia" |

---

## Pruebas con Mockito

Las pruebas unitarias en `RegistryWithMockTest` y `RegistryControllerTest` usan Mockito para aislar la lógica de negocio sin base de datos.

**`when(...)` — define el comportamiento del mock:**
```java
when(repo.existsById(7)).thenReturn(false);
// Cuando se llame existsById(7), el mock responde false (persona no existe)
```

**`verify(...)` — verifica que el método fue invocado:**
```java
verify(repo).existsById(7);
verify(repo).save(7, "Ana", 25, true);
// Confirma que el caso de uso consultó y luego guardó
```

**`never(...)` — verifica que el método NO fue invocado:**
```java
verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());
// Cuando la persona ya existe (DUPLICATED), save() nunca debe llamarse
```

**Resumen de pruebas Mockito — 5 pruebas, todas pasaron:**

| Prueba | `when` configurado | Resultado | `verify` |
|--------|--------------------|-----------|----------|
| `shouldCallSaveWhenExistsByIdReturnsFalse` | `existsById(7)` → false | VALID | `existsById` y `save` llamados una vez |
| `shouldNotCallSaveWhenExistsByIdReturnsTrue` | `existsById(7)` → true | DUPLICATED | `save` never() |
| `shouldThrowIllegalStateWhenSaveFails` | `save(...)` lanza `RuntimeException` | `IllegalStateException` con "Persistencia" | `existsById` y `save` llamados |
| `shouldReturnInvalidWhenPersonIsNull` | — | INVALID | `existsById` never(), `save` never() |
| `shouldReturnInvalidWhenIdIsZeroOrNegative` | — | INVALID | `existsById` never(), `save` never() |

---

## Pruebas de Sistema (HTTP)

`RegistryControllerIT` levanta el servidor Spring Boot completo con `@SpringBootTest(webEnvironment = RANDOM_PORT)` y un repositorio H2 en memoria. Envía peticiones HTTP reales usando `TestRestTemplate`.

**2 pruebas, todas pasaron.**

---

### Escenario 1: Registro exitoso de persona elegible

**Request:**
```
POST /register
Content-Type: application/json

{"name":"Ana","id":1001,"age":30,"gender":"FEMALE","alive":true}
```

**Response:**
```
HTTP 200 OK
Content-Type: text/plain

VALID
```

---

### Escenario 2: Payload con tipo de dato inválido

**Request:**
```
POST /register
Content-Type: application/json

{"name":"Ana","id":1002,"age":"abc","gender":"FEMALE","alive":true}
```

**Response:**
```
HTTP 400 BAD_REQUEST
```
*(El campo `age` es String en lugar de entero; Spring no puede deserializar el JSON)*

---

## Resultados JaCoCo

Reporte generado con `mvn verify` — JaCoCo 0.8.12.

| Clase | Instrucciones cubiertas | Ramas cubiertas | Métodos cubiertos |
|-------|------------------------|-----------------|-------------------|
| `Registry` | 62 / 73 → **85%** | 11 / 12 → **92%** | 2 / 3 → **67%** |
| `RegistryRepository` | 178 / 207 → **86%** | 5 / 8 → **63%** | 8 / 8 → **100%** |
| `RegistryController` | 48 / 53 → **91%** | 1 / 2 → **50%** | 3 / 3 → **100%** |
| `RegistryRecord` | 27 / 27 → **100%** | — | 5 / 5 → **100%** |
| `Person` | 30 / 33 → **91%** | — | 5 / 6 → **83%** |
| `PersonDTO` | 56 / 56 → **100%** | — | 12 / 12 → **100%** |
| `RegisterResult` | 33 / 33 → **100%** | — | 1 / 1 → **100%** |
| `Gender` | 21 / 21 → **100%** | — | 1 / 1 → **100%** |
| `RegistryApplication` | 3 / 8 → **38%** | — | 1 / 2 → **50%** |
| **TOTAL** | **458 / 511 → 90%** | **17 / 22 → 77%** | **38 / 41 → 93%** |

**Análisis:**

- La cobertura global de instrucciones es **90%**, lo que indica que casi toda la lógica fue ejercida por las pruebas.
- `RegistryApplication` tiene 38% porque el método `main` solo se ejecuta al arrancar el servidor real, no en pruebas unitarias.
- `RegistryRepository` tiene 63% en ramas porque algunas rutas de manejo de errores SQL (rollback, reconexión) son difíciles de provocar con H2 en condiciones normales.
- `RegistryController` tiene 50% en ramas porque el bloque `catch (IllegalArgumentException)` de `parseGender` solo se activa cuando el género es null, y ese caso no está cubierto por `RegistryControllerIT`.

---

## Conclusiones Técnicas

**Aprendizajes:**

- La separación por capas (arquitectura limpia) permite probar cada nivel de forma independiente: el caso de uso se prueba con Mockito sin levantar Spring, y la capa HTTP se prueba sin modificar la lógica de negocio.
- H2 en memoria es suficiente para pruebas de integración de repositorio; el esquema SQL es compatible sin configuración adicional.
- `@SpringBootTest(webEnvironment = RANDOM_PORT)` con `@TestConfiguration` permite reemplazar beans de infraestructura por versiones de prueba sin alterar el código de producción.

**Limitaciones detectadas:**

- `RegistryApplication.main()` no es cubierto por ningún test automático; la cobertura del 38% en esa clase es esperada y aceptable.
- Las rutas de error de conexión JDBC en `RegistryRepository` (ej: fallo en commit) son difíciles de simular con H2, lo que deja algunas ramas sin cubrir (63% en branches).
- El taller no incluye prueba del caso `gender = null` vía HTTP, por lo que la rama del `catch (IllegalArgumentException)` en `RegistryController.register()` no está cubierta en las pruebas de sistema.