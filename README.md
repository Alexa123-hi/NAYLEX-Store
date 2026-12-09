# 🛒 NAYLEX Store — Tienda virtual en Flask

Aplicación web de comercio electrónico con todo el flujo de compra: registro, catálogo, carrito, pedido, pago, factura en PDF y notificaciones por correo.

---

## ✨ Funcionalidades

- 👤 **Cuentas de usuario:** registro, inicio de sesión, perfil, reactivación de cuenta y **recuperación de contraseña** con enlace seguro de un solo uso.
- 🛍️ **Catálogo y carrito:** productos por proveedor, carrito de compras y detalle de productos.
- 📦 **Pedidos:** dirección de envío, método de pago, confirmación e historial, con estados *Pendiente → Procesado → Enviado → Entregado / Cancelado*.
- 🧾 **Factura en PDF** generada automáticamente (ReportLab).
- 📧 **Correos transaccionales** con la API de Brevo.
- 🔒 **Seguridad:** contraseñas cifradas, protección CSRF y cabeceras HTTP seguras (Flask-Talisman).

## 🧩 Patrones de diseño aplicados

| Patrón | Dónde se usa |
|---|---|
| **State** | Ciclo de vida del pedido (`pedido_states.py`). |
| **Interpreter** | Reglas de validación del inicio de sesión (`login_interpreter.py`). |
| **Blueprints (modular)** | Carrito, compras, productos y perfil como módulos independientes. |

## 🛠️ Tecnologías

- **Backend:** Python 3.12 · Flask · SQLAlchemy
- **Base de datos:** PostgreSQL
- **Frontend:** HTML · CSS · JavaScript · Jinja2
- **Servicios:** Brevo (correo) · ReportLab (PDF)
- **Despliegue:** Render · Gunicorn

## 🚀 Cómo ejecutarlo

```bash
pip install -r requirements.txt

# Variables de entorno necesarias
set DATABASE_URL=postgresql://usuario:clave@localhost:5432/naylex
set FLASK_SECRET_KEY=una_clave_segura
set BREVO_API_KEY=tu_api_key

flask --app tienda_virtual.tienda run
```

## 📸 Capturas

<!-- Agrega aquí capturas de la tienda -->

## 👩‍💻 Autora

**Nikol Alexandra Velandia Ortiz.** Estudiante de Ingeniería de Sistemas, Universidad Cooperativa de Colombia.
