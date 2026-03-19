# 🍖 Sistema POS - Qchicharronn

Sistema de **Punto de Venta (POS)** completo desarrollado con Python y Django, actualmente en producción para un restaurante.

---

## 🚀 Descripción

Sistema empresarial de gestión para restaurante que cubre todo el ciclo operativo: desde la toma de pedidos hasta la generación de informes financieros. Desarrollado de forma independiente en 6–8 meses.

---

## ⚙️ Tecnologías

| Categoría | Tecnología |
|-----------|-----------|
| Backend | Python, Django (MTV) |
| Base de datos | MySQL |
| Contenedores | Docker, Docker Compose |
| Frontend | HTML5, CSS3, JavaScript |
| Informes | ReportLab, OpenPyXL |
| Control de versiones | Git & GitHub |

---

## 📦 Módulos del sistema

| Módulo | Descripción |
|--------|-------------|
| `pedido` | Gestión de pedidos en tiempo real |
| `menu` / `plato` | Administración dinámica del menú |
| `inventario` / `producto` | Control de stock en tiempo real |
| `venta` / `compra` | Registro de ventas y compras |
| `facturacion` | Generación de facturas |
| `informe` | Reportes y estadísticas de ventas |
| `empleado` / `nomina` | Gestión de personal y nómina |
| `clientes` | Base de datos de clientes |
| `mesa` | Control de mesas del restaurante |
| `categoria` / `marca` | Clasificación de productos |
| `usuario` / `login` | Autenticación y roles de acceso |
| `administrador` | Panel de administración |
| `configuracion` | Parámetros del sistema |
| `backups` | Sistema automático de respaldos |

---

## 🏗️ Arquitectura

```
Qchicharronn/
├── [módulos de la aplicación]/   # Apps Django independientes
├── proyecto_principal/           # Configuración central, templates y static
│   ├── static/                   # CSS, JS, imágenes, librerías
│   └── templates/                # HTML base del sistema
├── Dockerfile                    # Contenedor de la aplicación
├── docker-compose.yml            # Orquestación de servicios
├── requirements.txt              # Dependencias Python
└── manage.py                     # Punto de entrada Django
```

---

## 🔒 Nota sobre el código

Este sistema está en producción activa. El código fuente es privado por acuerdo con el cliente. Las capturas de pantalla y documentación técnica están disponibles en entrevista.

---

## 👨‍💻 Autor

**Angel Alejandro Rubiano Nuñez**  
Desarrollador Backend | Python & Django  
[LinkedIn](https://linkedin.com/in/angel-rubiano) · [GitHub](https://github.com/angel-rubiano)
