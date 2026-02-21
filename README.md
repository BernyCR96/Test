# Clase 3: Controller y Wiring - Guia del Catedratico

## Guia Completa para el Instructor

**Curso:** Arquitectura y Patrones de Diseno para APIs
**Instructor:** Ingeniero Berny Cardona
**Duracion:** 1 hora
**Prerequisito:** Clase 2 (Repository + Service creados, aunque incompletos)

---

## Contexto Importante

### Estado actual del repo (lo que los estudiantes tienen):

```
src/repositories/tarea.repository.js
  ✅ findAll()
  ✅ findById(id)
  ✅ create(data)
  ❌ update(id, data)   ← FALTA
  ❌ delete(id)         ← FALTA
  ❌ module.exports     ← FALTA

src/services/tarea.service.js
  ✅ findAll() → debe renombrarse a getAllTareas()
  ✅ findById() → debe renombrarse a getTareaById() + agregar validacion
  ✅ create() → debe renombrarse a createTarea()
  ❌ updateTarea(id, data)  ← FALTA
  ❌ deleteTarea(id)         ← FALTA
  ❌ module.exports          ← FALTA

src/routes/tareas.js
  Todavia el archivo original monolitico (sin refactorizar)

src/controllers/
  No existe. Esta era la tarea de clase 2.
```

### Lo que haremos hoy:
1. Completar el Repository (agregar update, delete, module.exports)
2. Completar el Service (renombrar metodos, agregar updateTarea, deleteTarea, module.exports)
3. Crear el Controller en vivo (getAll, getById, create)
4. Refactorizar routes/tareas.js (el wiring)
5. Probar que funciona igual
6. Dejar la tarea: update y delete en el Controller

---

## Objetivos de la Clase

Al finalizar, los estudiantes podran:
1. Entender la responsabilidad especifica del Controller
2. Crear un Controller que maneja HTTP sin tocar la BD
3. Conectar las 3 capas usando inyeccion de dependencias
4. Entender por que se usa arrow function en las rutas
5. Verificar que el sistema funciona igual que antes

---

## Materiales Necesarios

- [ ] Repo clonado con el estado actual (repository y service incompletos)
- [ ] VS Code abierto con el proyecto
- [ ] Terminal lista
- [ ] Postman/Insomnia o curl para probar endpoints

---

## Distribucion del Tiempo

| Bloque | Actividad | Duracion |
|--------|-----------|----------|
| 1 | Recap clase 2 + revisar estado del repo | 5 min |
| 2 | Completar Repository (update + delete) | 8 min |
| 3 | Completar Service (renombrar + update + delete) | 10 min |
| 4 | Demo: Crear TareaController (getAll, getById, create) | 15 min |
| 5 | Wiring: Refactorizar routes/tareas.js | 8 min |
| 6 | Probar endpoints en vivo | 7 min |
| 7 | Cierre + tarea | 7 min |

**Total:** 60 min

---

# BLOQUE 1: Recap y Estado del Repo (5 min)

## Recap rapido

> "En la clase anterior creamos las dos primeras capas de nuestra arquitectura en 3 capas. Quiero hacer un recap rapidamente."

Mostrar el diagrama mental:
- Repository → solo habla con MongoDB
- Service → solo logica de negocio
- Controller → (hoy) solo HTTP

> "El repo que todos clonaron tiene el trabajo que hicimos juntos. Pero esta incompleto. Hoy lo terminamos y conectamos todo."

## Mostrar el estado actual

Abrir los archivos en VS Code y mostrar rapidamente:

> "El Repository tiene 3 metodos. Falta update y delete."
> "El Service tiene 3 metodos pero con nombre incorrecto, y falta module.exports."
> "El routes/tareas.js sigue siendo el original. Lo vamos a reemplazar hoy."
> "No hay carpeta controllers. La tarea de ustedes era crear el Controller. Hoy lo haremos juntos de todas formas."

### Nota para el catedratico

Si algun estudiante hizo la tarea y tiene el Controller, felicitarlo. Decirles que lo van a comparar al final de clase. No mostrar la solucion todavia.

---

# BLOQUE 2: Completar el Repository (8 min)

## Abrir src/repositories/tarea.repository.js

> "Primero completamos la base. El Repository le falta update y delete. Sin estos metodos, el Service no puede actualizar ni eliminar."

## Agregar update()

Escribir en vivo:

```javascript
async update(id, data) {
  return await Tarea.findByIdAndUpdate(
    id,
    data,
    { new: true, runValidators: true }
  ).lean();
}
```

Explicar mientras escribes:
> "`findByIdAndUpdate` es el metodo de Mongoose para actualizar por ID."
> "`{ new: true }` hace que nos devuelva el documento ACTUALIZADO, no el original."
> "`runValidators: true` aplica las validaciones del schema de Mongoose."
> "Si el documento no existe, devuelve `null`. El Service decide que hacer con eso."

## Agregar delete()

```javascript
async delete(id) {
  return await Tarea.findByIdAndDelete(id);
}
```

> "Simple: busca y elimina. Si existe, lo devuelve. Si no, devuelve `null`."

## Agregar module.exports

Al final del archivo:

```javascript
module.exports = TareaRepository;
```

> "Sin esto, no podemos importar la clase desde otro archivo. Es un error clasico de olvidar."

## Repository completo para referencia

```javascript
const Tarea = require('../models/tarea.model');

class TareaRepository {
  async findAll() {
    return await Tarea.find().lean();
  }
  async findById(id) {
    return await Tarea.findById(id).lean();
  }
  async create(data) {
    const tarea = new Tarea(data);
    await tarea.save();
    return tarea.toObject();
  }
  async update(id, data) {
    return await Tarea.findByIdAndUpdate(
      id,
      data,
      { new: true, runValidators: true }
    ).lean();
  }
  async delete(id) {
    return await Tarea.findByIdAndDelete(id);
  }
}

module.exports = TareaRepository;
```

---

# BLOQUE 3: Completar el Service (10 min)

## Abrir src/services/tarea.service.js

> "Ahora el Service. Tiene un problema: los nombres de los metodos no son descriptivos. `findAll` en un Service suena a que esta hablando con la BD. Lo correcto es `getAllTareas`."

## Paso 1: Renombrar los metodos existentes

Cambiar en el archivo:
- `findAll()` → `getAllTareas()`
- `findById(id)` → `getTareaById(id)`
- `create(data)` → `createTarea(data)`

> "Los nombres del Service describen ACCIONES DE NEGOCIO, no operaciones de BD. `getAllTareas` es mas claro que `findAll`."

## Paso 2: Mejorar getTareaById

El metodo actual es solo un pass-through. Agregar la validacion:

```javascript
async getTareaById(id) {
  const tarea = await this.tareaRepository.findById(id);

  if (!tarea) {
    throw new Error('Tarea no encontrada');
  }

  return tarea;
}
```

> "Esta es la logica de negocio: si no existe, lanzamos un error con un mensaje claro. El Controller lo convierte en un 404."

## Paso 3: Agregar updateTarea

```javascript
async updateTarea(id, data) {
  // Verificar que existe
  await this.getTareaById(id);

  // Validaciones de negocio
  if (data.title !== undefined) {
    if (data.title.trim() === '') {
      throw new Error('El título no puede estar vacío');
    }
    if (data.title.length > 100) {
      throw new Error('El título no puede tener más de 100 caracteres');
    }
    data.title = data.title.trim();
  }

  return await this.tareaRepository.update(id, data);
}
```

### Punto clave para resaltar

> "Reutilizamos `getTareaById`. Si la tarea no existe, ya lanza el error. No repetimos codigo."

**Pregunta al estudiante:** "Si no hicieramos este chequeo y la tarea no existe, que pasaria?"

**Respuesta esperada:** El repository devolveria null, y el controller no sabria si fue un error o un resultado valido.

## Paso 4: Agregar deleteTarea

```javascript
async deleteTarea(id) {
  await this.getTareaById(id);
  return await this.tareaRepository.delete(id);
}
```

> "Primero verificamos. Luego eliminamos. Simple."

## Paso 5: Agregar module.exports

```javascript
module.exports = TareaService;
```

## Service completo para referencia

```javascript
class TareaService {

  constructor(tareaRepository) {
    this.tareaRepository = tareaRepository;
  }

  async getAllTareas() {
    return await this.tareaRepository.findAll();
  }

  async getTareaById(id) {
    const tarea = await this.tareaRepository.findById(id);
    if (!tarea) {
      throw new Error('Tarea no encontrada');
    }
    return tarea;
  }

  async createTarea(data) {
    if (!data.title || data.title.trim() === '') {
      throw new Error('El título es requerido');
    }
    if (data.title.length > 100) {
      throw new Error('El título no puede tener más de 100 caracteres');
    }
    return await this.tareaRepository.create({
      title: data.title.trim(),
      completed: data.completed || false
    });
  }

  async updateTarea(id, data) {
    await this.getTareaById(id);
    if (data.title !== undefined) {
      if (data.title.trim() === '') {
        throw new Error('El título no puede estar vacío');
      }
      if (data.title.length > 100) {
        throw new Error('El título no puede tener más de 100 caracteres');
      }
      data.title = data.title.trim();
    }
    return await this.tareaRepository.update(id, data);
  }

  async deleteTarea(id) {
    await this.getTareaById(id);
    return await this.tareaRepository.delete(id);
  }
}

module.exports = TareaService;
```

---

# BLOQUE 4: Crear el TareaController (15 min)

## Introduccion al Controller

> "Finalmente llegamos a la capa de presentacion: el Controller."

Dibujar en pizarra o explicar verbalmente:

```
REQUEST HTTP
     |
  [Route]      → solo define la URL y delega
     |
  [Controller] → recibe req/res, llama al Service, responde
     |
  [Service]    → logica de negocio
     |
  [Repository] → base de datos
```

> "El Controller es la unica capa que conoce req y res. Su trabajo es traducir: convierte peticiones HTTP en llamadas al Service, y convierte los resultados del Service en respuestas HTTP."

## Paso 1: Crear la carpeta y archivo

```bash
mkdir src/controllers
touch src/controllers/tarea.controller.js
```

## Paso 2: Estructura base

Escribir en vivo:

```javascript
// src/controllers/tarea.controller.js

class TareaController {

  constructor(tareaService) {
    this.tareaService = tareaService;
  }

}

module.exports = TareaController;
```

> "Mismo patron: inyeccion de dependencias. El Controller recibe el Service, no lo crea."

## Paso 3: Metodo getAll()

```javascript
async getAll(req, res) {
  try {
    const tareas = await this.tareaService.getAllTareas();
    return res.status(200).json(tareas);
  } catch (error) {
    return res.status(500).json({ error: error.message });
  }
}
```

Explicar:
> "El Controller no sabe como se obtienen las tareas. Solo sabe que le pide al Service y este le devuelve un array. El Controller decide el status 200 y serializa a JSON."

## Paso 4: Metodo getById()

```javascript
async getById(req, res) {
  try {
    const tarea = await this.tareaService.getTareaById(req.params.id);
    return res.status(200).json(tarea);
  } catch (error) {
    return res.status(404).json({ error: error.message });
  }
}
```

### Pregunta para los estudiantes

> "Por que en el catch devolvemos 404 aqui, pero en getAll devolvemos 500?"

**Respuesta esperada:**
- En `getAll`, si algo falla es probablemente un error del servidor (BD caida)
- En `getById`, si falla es porque la tarea no existe (error del cliente: ID incorrecto)

### Nota para el catedratico

Este es un punto de discusion valido. En un sistema mas robusto usariamos tipos de error diferentes para distinguir errores de negocio de errores del servidor. Lo veremos cuando veamos manejo de errores avanzado. Por ahora, simplificamos.

## Paso 5: Metodo create()

```javascript
async create(req, res) {
  try {
    const tarea = await this.tareaService.createTarea(req.body);
    return res.status(201).json(tarea);
  } catch (error) {
    return res.status(400).json({ error: error.message });
  }
}
```

Explicar:
> "Notar que usamos 201 Created, no 200 OK. Para creaciones exitosas, la convencion HTTP es 201."
> "En el catch, usamos 400 Bad Request porque los errores que puede lanzar el Service son de validacion: titulo vacio, titulo muy largo. Esos son errores del cliente."

## Detener aqui

> "Vamos a dejar update y delete como TAREA. Ya ven el patron: es el mismo en todos los metodos. Su trabajo es aplicarlo a update y delete."

### Mostrar el slide de la tarea

Mostrar el slide que dice que necesitan:
- `update`: 404 si no existe, 400 si validacion falla, 200 si todo bien
- `delete`: 404 si no existe, 204 si se elimino

## Controller parcial (lo que hacemos en clase)

```javascript
// src/controllers/tarea.controller.js

class TareaController {

  constructor(tareaService) {
    this.tareaService = tareaService;
  }

  async getAll(req, res) {
    try {
      const tareas = await this.tareaService.getAllTareas();
      return res.status(200).json(tareas);
    } catch (error) {
      return res.status(500).json({ error: error.message });
    }
  }

  async getById(req, res) {
    try {
      const tarea = await this.tareaService.getTareaById(req.params.id);
      return res.status(200).json(tarea);
    } catch (error) {
      return res.status(404).json({ error: error.message });
    }
  }

  async create(req, res) {
    try {
      const tarea = await this.tareaService.createTarea(req.body);
      return res.status(201).json(tarea);
    } catch (error) {
      return res.status(400).json({ error: error.message });
    }
  }

  // TODO: update(req, res) - TAREA
  // TODO: delete(req, res) - TAREA
}

module.exports = TareaController;
```

---

# BLOQUE 5: El Wiring - Refactorizar routes/tareas.js (8 min)

## Introduccion

> "Ahora conectamos todo. El archivo `routes/tareas.js` va a cambiar completamente. Va a pasar de tener toda la logica, a solo tener el wiring: instanciar las capas y conectar URLs con el Controller."

## Abrir src/routes/tareas.js

> "Este es el archivo original. Lo vamos a reemplazar completamente."

Limpiar el archivo y escribir:

```javascript
// src/routes/tareas.js (REFACTORIZADO)
const express = require('express');
const router = express.Router();

// Importar las capas
const TareaRepository = require('../repositories/tarea.repository');
const TareaService    = require('../services/tarea.service');
const TareaController = require('../controllers/tarea.controller');

// Instanciar las capas (inyeccion de dependencias)
const tareaRepository = new TareaRepository();
const tareaService    = new TareaService(tareaRepository);
const tareaController = new TareaController(tareaService);

// Rutas: solo conectan URL con metodos del Controller
router.get('/',       (req, res) => tareaController.getAll(req, res));
router.get('/:id',    (req, res) => tareaController.getById(req, res));
router.post('/',      (req, res) => tareaController.create(req, res));
router.put('/:id',    (req, res) => tareaController.update(req, res));
router.delete('/:id', (req, res) => tareaController.delete(req, res));

module.exports = router;
```

## Explicar el wiring

### Instanciacion en cascada:

> "Noten el orden: primero instanciamos el Repository, luego el Service (recibiendo el Repository), luego el Controller (recibiendo el Service). Es una cadena de dependencias."

```
new TareaRepository()           ← no depende de nada
new TareaService(tareaRepository) ← depende del Repository
new TareaController(tareaService) ← depende del Service
```

### Por que arrow function en las rutas:

> "Pregunta importante: por que no escribimos `router.get('/', tareaController.getAll)`?"

Explicar con un ejemplo mental:

```javascript
// Si hacemos esto:
router.get('/', tareaController.getAll);
// Cuando Express llama a getAll, 'this' no es el controller.
// Es undefined o el objeto global. El codigo rompe.

// Con arrow function:
router.get('/', (req, res) => tareaController.getAll(req, res));
// La arrow function cierra sobre 'tareaController'.
// Cuando se ejecuta, 'this' dentro de getAll apunta al controller correctamente.
```

> "Esto es un concepto de JavaScript: cuando pasas un metodo de clase como callback, pierde su contexto. La arrow function lo preserva."

---

# BLOQUE 6: Probar que Funciona (7 min)

## Levantar el servidor

```bash
npm start
```

Si hay errores, ver la seccion de errores comunes al final de esta guia.

## Probar con curl o Postman

### GET todas las tareas
```bash
curl http://localhost:3000/api/tareas
# Esperado: [] (array vacio si no hay datos)
```

### POST crear tarea
```bash
curl -X POST http://localhost:3000/api/tareas \
  -H "Content-Type: application/json" \
  -d '{"title": "Aprender arquitectura"}'
# Esperado: 201 { _id: "...", title: "Aprender arquitectura", completed: false }
```

### POST con titulo vacio (error)
```bash
curl -X POST http://localhost:3000/api/tareas \
  -H "Content-Type: application/json" \
  -d '{"title": ""}'
# Esperado: 400 { error: "El título es requerido" }
```

### GET por ID
```bash
curl http://localhost:3000/api/tareas/ID_REAL_AQUI
# Esperado: 200 con la tarea

curl http://localhost:3000/api/tareas/000000000000000000000000
# Esperado: 404 { error: "Tarea no encontrada" }
```

## Punto clave para resaltar

> "Todo funciona exactamente igual que antes. Mismos endpoints, mismas respuestas, mismo comportamiento. La diferencia es que ahora el codigo esta organizado y es mantenible."

---

# BLOQUE 7: Cierre y Tarea (7 min)

## Resumen Visual

Mostrar o dibujar:

```
ANTES (routes/tareas.js monolitico):
├── Recibia req/res
├── Tarea.find(), Tarea.save()
└── Algo de validacion

DESPUES (4 archivos):
├── tarea.repository.js  → Solo MongoDB
├── tarea.service.js     → Solo logica de negocio
├── tarea.controller.js  → Solo HTTP
└── routes/tareas.js     → Solo wiring (15 lineas)
```

## Explicar la tarea

> "Su tarea es completar el Controller con los dos metodos que faltan: `update` y `delete`."

### Lo que necesitan implementar:

```javascript
async update(req, res) {
  // Pista:
  // - id viene de req.params.id
  // - datos vienen de req.body
  // - llamen a tareaService.updateTarea(id, data)
  // - si error incluye 'no encontrada' → 404
  // - si otro error (validacion) → 400
  // - si bien → 200 con la tarea actualizada
}

async delete(req, res) {
  // Pista:
  // - id viene de req.params.id
  // - llamen a tareaService.deleteTarea(id)
  // - si error → 404
  // - si elimino → 204 (sin body)
}
```

### Reto adicional

Mencionar los ejercicios de tests en `tests/integration/ejercicios.test.js`.

> "Hay un archivo con ejercicios de prueba. Cada test es un TODO. Si ya terminaron el controller, implementen al menos 3 de los 5 ejercicios. Corran los tests con `npm test`."

## Checklist de aprendizaje

Preguntar a la clase:

- "Por que el Controller tiene req y res pero el Service no?"
- "Donde se hace la inyeccion de dependencias en este proyecto?"
- "Si el Service lanza un error, quien lo convierte en un status HTTP?"

---

# ERRORES COMUNES Y SOLUCIONES

## El servidor no levanta

**Sintoma:** `Error: Cannot find module '../controllers/tarea.controller'`

**Causa:** No crearon el archivo del Controller o esta en la ruta incorrecta.

**Solucion:** Verificar que el archivo existe en `src/controllers/tarea.controller.js`.

---

**Sintoma:** `TypeError: TareaRepository is not a constructor`

**Causa:** Falta el `module.exports = TareaRepository;` al final del repository.

**Solucion:** Agregar el module.exports.

---

**Sintoma:** `TypeError: TareaService is not a constructor`

**Causa:** Falta el `module.exports = TareaService;` al final del service.

**Solucion:** Agregar el module.exports.

---

## El endpoint PUT devuelve 500 en vez de 400/404

**Causa:** El metodo `update` del Controller no esta implementado (es la tarea). Express no encuentra el metodo y truena.

**Solucion temporal en clase:** Si quieren probar, implementar un placeholder:

```javascript
async update(req, res) {
  return res.status(501).json({ error: 'Not implemented yet' });
}
async delete(req, res) {
  return res.status(501).json({ error: 'Not implemented yet' });
}
```

---

## `this` es undefined en el Controller

**Sintoma:** `TypeError: Cannot read properties of undefined (reading 'tareaService')`

**Causa:** Usaron `router.get('/', tareaController.getAll)` sin arrow function.

**Solucion:** Cambiar a `router.get('/', (req, res) => tareaController.getAll(req, res))`.

---

## Preguntas frecuentes de los estudiantes

**"Por que no ponemos todas las instancias en app.js?"**

> "Podriamos. Muchos frameworks lo hacen de forma diferente. Por ahora lo ponemos en routes para mantenerlo cerca de donde se usa. Mas adelante veremos patrones de inyeccion de dependencias mas sofisticados."

**"Que pasa si update lanza 'Tarea no encontrada' pero tambien puede lanzar error de validacion? Como sabe el Controller cual es cual?"**

> "Excelente pregunta. Actualmente distinguimos por el mensaje de error, lo cual es fragil. La forma correcta es usar clases de error custom: `NotFoundError`, `ValidationError`. Cuando veamos manejo de errores avanzado lo implementaremos correctamente."

**"Por que 204 para delete y no 200?"**

> "204 No Content significa: la operacion fue exitosa, pero no hay nada que devolver. El recurso fue eliminado. 200 implica que hay contenido en la respuesta. Es una convencion REST."

**"Donde van los tests unitarios del Service?"**

> "Los tests del Service se escriben instanciando el Service con un Repository falso (mock). El Service no necesita Express ni MongoDB para ser testeado. Lo veremos cuando lleguemos a la clase de testing."

---

# CODIGO COMPLETO DE REFERENCIA

## SOLUCION COMPLETA (NO MOSTRAR EN CLASE)

### src/controllers/tarea.controller.js (COMPLETO - incluye la tarea)

```javascript
class TareaController {

  constructor(tareaService) {
    this.tareaService = tareaService;
  }

  async getAll(req, res) {
    try {
      const tareas = await this.tareaService.getAllTareas();
      return res.status(200).json(tareas);
    } catch (error) {
      return res.status(500).json({ error: error.message });
    }
  }

  async getById(req, res) {
    try {
      const tarea = await this.tareaService.getTareaById(req.params.id);
      return res.status(200).json(tarea);
    } catch (error) {
      return res.status(404).json({ error: error.message });
    }
  }

  async create(req, res) {
    try {
      const tarea = await this.tareaService.createTarea(req.body);
      return res.status(201).json(tarea);
    } catch (error) {
      return res.status(400).json({ error: error.message });
    }
  }

  async update(req, res) {
    try {
      const tarea = await this.tareaService.updateTarea(
        req.params.id,
        req.body
      );
      return res.status(200).json(tarea);
    } catch (error) {
      if (error.message === 'Tarea no encontrada') {
        return res.status(404).json({ error: error.message });
      }
      return res.status(400).json({ error: error.message });
    }
  }

  async delete(req, res) {
    try {
      await this.tareaService.deleteTarea(req.params.id);
      return res.status(204).send();
    } catch (error) {
      return res.status(404).json({ error: error.message });
    }
  }
}

module.exports = TareaController;
```

### src/routes/tareas.js (COMPLETO)

```javascript
const express = require('express');
const router = express.Router();

const TareaRepository = require('../repositories/tarea.repository');
const TareaService    = require('../services/tarea.service');
const TareaController = require('../controllers/tarea.controller');

const tareaRepository = new TareaRepository();
const tareaService    = new TareaService(tareaRepository);
const tareaController = new TareaController(tareaService);

router.get('/',       (req, res) => tareaController.getAll(req, res));
router.get('/:id',    (req, res) => tareaController.getById(req, res));
router.post('/',      (req, res) => tareaController.create(req, res));
router.put('/:id',    (req, res) => tareaController.update(req, res));
router.delete('/:id', (req, res) => tareaController.delete(req, res));

module.exports = router;
```

---

# SOLUCION DE LOS EJERCICIOS DE TEST

## tests/integration/ejercicios.test.js (SOLUCION - NO MOSTRAR)

```javascript
const request = require('supertest');
const mongoose = require('mongoose');
const { MongoMemoryServer } = require('mongodb-memory-server');
const app = require('../../src/app');
const Tarea = require('../../src/models/tarea.model');

let mongoServer;

beforeAll(async () => {
  mongoServer = await MongoMemoryServer.create();
  const uri = mongoServer.getUri();
  await mongoose.connect(uri);
});

afterAll(async () => {
  await mongoose.disconnect();
  await mongoServer.stop();
});

afterEach(async () => {
  await Tarea.deleteMany();
});

describe('EJERCICIOS PARA ESTUDIANTES', () => {

  // EJERCICIO 1
  test('PUT /api/tareas/:id - actualizar tarea', async () => {
    const tarea = await Tarea.create({ title: 'Tarea original' });
    const res = await request(app)
      .put(`/api/tareas/${tarea._id}`)
      .send({ title: 'Tarea actualizada', completed: true });

    expect(res.statusCode).toBe(200);
    expect(res.body.title).toBe('Tarea actualizada');
    expect(res.body.completed).toBe(true);
  });

  // EJERCICIO 2
  test('DELETE /api/tareas/:id - eliminar tarea', async () => {
    const tarea = await Tarea.create({ title: 'Tarea a eliminar' });
    const deleteRes = await request(app)
      .delete(`/api/tareas/${tarea._id}`);
    expect(deleteRes.statusCode).toBe(204);

    const getRes = await request(app)
      .get(`/api/tareas/${tarea._id}`);
    expect(getRes.statusCode).toBe(404);
  });

  // EJERCICIO 3
  test('POST /api/tareas con title vacío debe fallar', async () => {
    const res = await request(app)
      .post('/api/tareas')
      .send({ title: '' });

    expect(res.statusCode).toBe(400);
    expect(res.body.error).toBeDefined();
  });

  // EJERCICIO 4
  test('GET /api/tareas debe devolver tareas', async () => {
    await Tarea.create({ title: 'Tarea 1' });
    await Tarea.create({ title: 'Tarea 2' });

    const res = await request(app).get('/api/tareas');
    expect(res.statusCode).toBe(200);
    expect(res.body.length).toBe(2);
  });

  // EJERCICIO 5
  test('GET /api/tareas/:id con ID invalido debe devolver error', async () => {
    const res = await request(app).get('/api/tareas/id-invalido');
    expect(res.statusCode).toBeGreaterThanOrEqual(400);
  });
});
```

---

# REFLEXION PARA EL CATEDRATICO

## Sobre el ritmo

Esta clase tiene mucho contenido practico. Si van lento en los bloques 2 y 3 (completar repo y service), aceleren. Lo critico es el Controller y el wiring.

## Sobre el `this` context en JavaScript

Este punto suele generar confusion. Si alguien pregunta mas, puedes explicar brevemente:

> "En JavaScript, el valor de `this` depende de COMO se llama la funcion, no de donde esta definida. Cuando Express llama al callback, lo llama como funcion suelta, no como metodo del objeto. La arrow function crea un closure que captura el valor correcto de `this`."

Si el estudiante aun no lo entiende, decirle que por ahora solo memorice el patron y mas adelante cuando vean bind/apply/call quedara mas claro.

## Sobre la tarea

La tarea es intencionalmente pequena: solo 2 metodos del Controller. El patron ya lo vieron 3 veces en clase. El objetivo es que lo apliquen solos, sin copiar, para consolidar el aprendizaje.

## Sobre el progreso del proyecto

```
| Clase | Que se agrega a la todoApp                                    |
|-------|---------------------------------------------------------------|
| 2     | Repository (parcial) + Service (parcial)                      |
| 3     | Repository completo + Service completo + Controller + wiring  |
| 4     | REST best practices aplicadas                                 |
| 5-6   | Patrones adicionales en Repository y Service                  |
| 7     | Controller refinado                                           |
| 8     | Singleton para la conexion de BD                              |
| 9     | Factory para responses                                        |
| 10    | Builder para queries complejas                                |
| 11-15 | Refactoring con principios SOLID                              |
| 16-18 | Strategy, Middleware, Error Handling avanzado                 |
| 19-20 | Proyecto final                                                |
```
