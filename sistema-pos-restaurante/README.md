# 🍖 Q'Chicharron — Sistema POS para Restaurante

> Sistema de **Punto de Venta (POS) completo** desarrollado con Python y Django, actualmente en **producción activa** con más de 5 usuarios simultáneos. Cubre todo el ciclo operativo del restaurante: desde la toma de pedidos en mesa hasta generación de facturas, informes financieros, gestión de nómina y un **asistente de IA integrado** con LLaMA 3.

---

## 📸 Capturas de pantalla

> *Disponibles bajo solicitud — sistema en producción activa con datos reales del cliente.*

---

## 🚀 Descripción del proyecto

**Q'Chicharron POS** es un sistema empresarial desarrollado de forma **completamente independiente** a lo largo de **6–8 meses**. Nació como solución real para cubrir las necesidades operativas de un restaurante y hoy funciona en producción con múltiples roles de usuario activos diariamente.

### ¿Qué resuelve?

- 📋 Toma de pedidos por mesa con carrito interactivo y filtros en tiempo real
- 🍽️ Gestión dinámica de menús con imágenes, precios y descuentos
- 📦 Control de inventario y stock con alertas automáticas
- 💵 Facturación con cálculo de cambio y múltiples métodos de pago
- 📊 Reportes de ventas, rendimiento por mesero y top productos
- 🤖 Asistente IA con LLaMA 3 (Groq) para consultas operativas en tiempo real
- 👥 Sistema de roles y permisos por cargo (4 roles diferentes)
- 🔗 Integridad referencial con protección en cascada entre módulos
- 🐳 Desplegado con Docker en servidor en vivo

---

## ⚙️ Stack tecnológico

| Categoría | Tecnología |
|-----------|-----------|
| **Backend** | Python 3.x, Django 4.2 (arquitectura MTV) |
| **Base de datos** | MySQL |
| **Frontend** | HTML5, CSS3, JavaScript ES6, Bootstrap 5 |
| **Contenedores** | Docker, Docker Compose |
| **Informes** | ReportLab, OpenPyXL |
| **IA** | LLaMA 3 vía API Groq — function calling |
| **Imágenes** | Pillow |
| **Auth** | Django Auth + sistema de roles por cargo |
| **Control de versiones** | Git & GitHub |

---

## 📦 Módulos del sistema

### 🛒 Operación diaria

| Módulo | Descripción |
|--------|-------------|
| `pedido` | Creación y gestión de pedidos por mesa o para llevar. Carrito interactivo con filtros por categoría, búsqueda, precio y descuentos en tiempo real — sin recargar la página |
| `menu` | Administración dinámica del menú. Protección: no se puede eliminar un menú si ya está asociado a un pedido activo |
| `producto` / `plato` | Catálogo de productos con control de disponibilidad. Protección contra eliminación si están asociados a menús activos |
| `mesa` | Control de mesas del restaurante, estado en tiempo real (libre/ocupada) |
| `venta` | Registro de ventas, finalización con método de pago, cálculo automático de cambio y generación de factura. Las ventas no se pueden eliminar para garantizar integridad contable |
| `clientes` | Base de datos de clientes para facturación |

### 📊 Administración y finanzas

| Módulo | Descripción |
|--------|-------------|
| `inventario` | Control de stock con alertas de bajo inventario |
| `compra` | Registro de compras a proveedores |
| `informe` | Reportes de ventas, estadísticas y exportación a Excel/PDF |
| `nomina` | Gestión de nómina del personal |
| `proveedor` | Base de datos de proveedores |
| `categoria` / `marca` / `unidad` | Clasificación y parametrización con protección en cascada |

### 🔧 Sistema, IA y seguridad

| Módulo | Descripción |
|--------|-------------|
| `asistente` | **Asistente IA propio** con LLaMA 3 (Groq) — pantalla dedicada con 10+ herramientas de consulta operativa en tiempo real mediante function calling |
| `usuario` / `login` | Autenticación, 4 roles por cargo y permisos granulares |
| `administrador` | Panel de administración del sistema |
| `configuracion` | Parámetros globales del negocio |
| `backups` | Sistema automático de respaldos de base de datos |

---

## 🤖 Asistente IA — Módulo propio

El sistema incluye un **módulo dedicado de asistente conversacional** impulsado por LLaMA 3 a través de la API de Groq, con **function calling** real para interactuar con datos en vivo del restaurante:

| Herramienta | Descripción |
|-------------|-------------|
| `consultar_mesas` | Ver mesas ocupadas y libres en tiempo real |
| `ver_pedidos_activos` | Estado de todos los pedidos en curso |
| `cambiar_estado_pedido` | Actualizar pedidos directamente desde el chat |
| `ventas_del_dia` | Resumen financiero del día |
| `top_productos` | Productos más vendidos del período |
| `rendimiento_meseros` | Estadísticas de ventas por mesero |
| `alertas_inventario` | Productos próximos a agotarse |
| + más | Consultas operativas adicionales |

---

## 🔗 Integridad referencial y protección en cascada

El sistema implementa **validaciones de dependencia entre módulos** para proteger la integridad de los datos del negocio:

- Un **producto** no se puede eliminar si está asociado a un menú activo
- Un **menú** no se puede eliminar si está asociado a un pedido
- Una **venta** no se puede eliminar para mantener integridad contable
- Una **categoría o marca** no se elimina si tiene productos asociados

Esto garantiza que el historial operativo del restaurante permanezca íntegro en todo momento.

---

## 🔐 Sistema de roles y permisos

Control de acceso por **cargo del usuario** — 5+ usuarios activos en producción:

| Rol | Accesos principales |
|-----|---------------------|
| `administrador` | Acceso total al sistema |
| `mesero` | Pedidos, menú, sus propias ventas |
| `cocinero` | Vista de pedidos en cocina |
| `caja` | Ventas, facturación, cobros |

---

## ✨ Características destacadas

- ✅ **Asistente IA propio** — módulo dedicado con LLaMA 3 + function calling sobre datos reales
- ✅ **En producción real** — más de 5 usuarios activos diariamente
- ✅ **Modo oscuro completo** — toggle persistente, compatible con todos los módulos
- ✅ **Filtros en tiempo real** — búsqueda, categoría, precio y ofertas sin recargar página
- ✅ **Carrito interactivo** — con productos temporales y observaciones por ítem
- ✅ **Factura profesional** — con cálculo automático de cambio para efectivo
- ✅ **Protección en cascada** — integridad referencial entre todos los módulos
- ✅ **Responsive** — adaptado para tablet desde cocina o barra
- ✅ **Docker ready** — despliegue sencillo con docker-compose
- ✅ **Reportes exportables** — Excel y PDF con ReportLab y OpenPyXL

---

## 🏗️ Arquitectura del proyecto

```
Qchicharronn/
├── asistente/           # Módulo IA — LLaMA 3 + Groq function calling
├── administrador/       # Panel de administración
├── clientes/            # Gestión de clientes
├── menu/                # Menús y gestión de carta
├── pedido/              # Pedidos con carrito interactivo
├── producto/ & plato/   # Catálogo de productos
├── inventario/          # Control de stock
├── venta/               # Ventas y facturación
├── compra/              # Compras a proveedores
├── mesa/                # Control de mesas
├── empleado/ & nomina/  # Personal y nómina
├── informe/             # Reportes y estadísticas
├── backups/             # Respaldos automáticos
├── configuracion/       # Parámetros del sistema
├── login/ & usuario/    # Auth y roles
├── categoria/ marca/ unidad/ proveedor/  # Parametrización
├── proyecto_principal/  # Configuración central Django
│   ├── settings.py
│   ├── urls.py
│   ├── static/          # CSS, JS, imágenes, librerías
│   └── templates/       # HTML base del sistema
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── manage.py
```

---

## 🐳 Instalación con Docker

```bash
# 1. Clonar el repositorio
git clone https://github.com/angel-rubiano/qchicharron-pos.git
cd qchicharron-pos

# 2. Copiar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales

# 3. Levantar servicios
docker-compose up --build

# 4. Aplicar migraciones
docker-compose exec web python manage.py migrate

# 5. Crear superusuario
docker-compose exec web python manage.py createsuperuser
```

---

## ⚙️ Instalación manual

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py runserver
```

### Variables de entorno (`.env`)

```env
SECRET_KEY=tu_secret_key
DEBUG=False
DB_NAME=qchicharron
DB_USER=root
DB_PASSWORD=tu_password
DB_HOST=db
DB_PORT=3306
GROQ_API_KEY=tu_groq_api_key
```

---

## 🔒 Nota sobre el código fuente

Sistema en **producción activa** con datos reales del cliente. El código fuente es privado por acuerdo comercial. La estructura completa del proyecto, capturas de pantalla y documentación técnica están disponibles en entrevista o bajo solicitud directa.

---

## 👨‍💻 Autor

**Angel Alejandro Rubiano Nuñez**
Desarrollador Backend · Python & Django · Sogamoso, Boyacá

[![LinkedIn](https://img.shields.io/badge/LinkedIn-angel--rubiano-blue?style=flat&logo=linkedin)](https://linkedin.com/in/angel-rubiano)
[![GitHub](https://img.shields.io/badge/GitHub-angel--rubiano-black?style=flat&logo=github)](https://github.com/angel-rubiano)

---

> *Desarrollado con ☕ y mucho chicharrón — de Sogamoso para el mundo.*
