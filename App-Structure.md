# 🧰 Plan de Desarrollo: Aplicación de Inventario (Migración desde Glide)

## 🎯 Objetivo
Migrar la app de inventario construida en Glide a una solución escalable y mantenible con FastAPI, Cloud Run, PostgreSQL y Next.js.

---

## 🛠️ Stack Tecnológico

- **Frontend**: Next.js (desplegado en Vercel)
- **Backend**: FastAPI (desplegado en GCP Cloud Run)
- **Base de Datos**: PostgreSQL (Heroku)
- **Autenticación**: Amazon Cognito (consistente con FactuPro)
- **Almacenamiento de imágenes**:AWS S3 

---

## 📅 Cronograma Estimado

| Etapa                        | Tareas Principales                                       | Tiempo Estimado |
|-----------------------------|-----------------------------------------------------------|------------------|
| 1. Modelado de datos        | ERD, tablas: usuarios, herramientas, movimientos, etc.    | 4-6 h            |
| 2. Backend FastAPI          | CRUDs, validaciones, pruebas unitarias                    | 8-12 h           |
| 3. Docker y Deploy          | Dockerfile, configuración de Cloud Run                    | 2-3 h            |
| 4. Frontend Next.js         | Interfaces, consumo de API, estado global                 | 8-12 h           |
| 5. Pruebas de integración   | Flujo completo, casos de prueba comunes                   | 2-4 h            |
| 6. Ajustes finales y deploy | Optimización, documentación, verificación de UX           | 2-4 h            |

**Total estimado**: 26 a 41 horas

---

## ✅ Tareas Detalladas por Etapa

### 1. 🎨 Modelado de Datos
- [ ] Analizar estructura actual en Glide (sheets)
- [ ] Definir modelo relacional en PostgreSQL
- [ ] Crear archivo `.sql` para inicialización
- [ ] Tablas principales:
  - usuarios (opcional en v1)
  - herramientas
  - movimientos (entrada, salida, préstamo)
  - proyectos
  - categorías (si aplica)

---

### 2. ⚙️ Backend con FastAPI
- [ ] Inicializar proyecto con estructura modular
- [ ] Conexión a PostgreSQL (SQLAlchemy)
- [ ] Crear modelos y esquemas Pydantic
- [ ] Implementar endpoints CRUD:
  - `/tools`
  - `/projects`
  - `/movements`
- [ ] Validaciones de entrada
- [ ] Pruebas unitarias con `pytest`
- [ ] Prueba local con base de datos SQLite

---

### 3. 🐳 Docker y Despliegue
- [ ] Crear `Dockerfile`
- [ ] Crear `requirements.txt`
- [ ] Subir imagen a Container Registry
- [ ] Configurar servicio en Cloud Run
- [ ] Variables de entorno y conexión a base de datos

---

### 4. 💻 Frontend con Next.js
- [ ] Inicializar app en Vercel
- [ ] Crear estructura de páginas y componentes
- [ ] Autenticación (opcional en v1)
- [ ] Pantallas principales:
  - Inicio / Dashboard
  - Inventario por proyecto
  - Formulario nuevo movimiento
- [ ] Consumo de API (Axios o Fetch)
- [ ] Manejo de estado con Context o Zustand

---

### 5. 🧪 Pruebas de Integración
- [ ] Probar flujo completo (consulta, creación, edición, eliminación)
- [ ] Verificar conexión frontend-backend
- [ ] Verificar conexión backend-BD

---

### 6. 🚀 Ajustes Finales
- [ ] Optimización de queries
- [ ] Revisión de UI y UX
- [ ] Documentación en README
- [ ] Configurar dominio en Vercel (opcional)

---

## 💰 Costos Estimados Mensuales

| Servicio            | Plan            | Costo Estimado | Detalles                                                                 |
|---------------------|------------------|----------------|--------------------------------------------------------------------------|
| **PostgreSQL**      | Heroku Essential | $5 USD         | 1 GB de almacenamiento, suficiente para MVP                             |
| **Backend (API)**   | Cloud Run (Free) | $0 USD         | En capa gratuita: 2M solicitudes/mes, 180k segundos vCPU                 |
| **Frontend**        | Vercel Hobby     | $0 USD         | Proyecto público con uso bajo                                           |
| **Dominio (opcional)** | Google Domains / Namecheap | ~$12 USD/año | Solo si se desea URL personalizada                                      |
| **TOTAL MENSUAL**   |                  | **$5 USD**     | Escalable según uso                                                     |

---

## 🗃️ Recomendaciones

- Usar UUIDs para las herramientas
- Registrar timestamps para cada movimiento
- Dejar espacio para agregar roles/usuarios en futuro
- Considerar internacionalización si se expanden proyectos

---
