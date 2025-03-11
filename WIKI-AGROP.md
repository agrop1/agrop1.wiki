# 📌 Proyecto: ECOFARM

## 1️⃣ Introducción

### 1.1 Propósito
Este proyecto busca desarrollar una plataforma digital que conecte directamente a pequeños artesanos y campesinos del municipio de La Unión, Antioquia, con compradores interesados en sus productos. A través de esta plataforma, se eliminarán intermediarios, permitiendo que los productores obtengan una mayor ganancia y que los compradores accedan a productos frescos y orgánicos de manera eficiente.

### 1.2 Alcance
La plataforma permitirá:
- Conectar a artesanos y agricultores con compradores directos.
- Facilitar la comercialización sin intermediarios.
- Ofrecer un sistema intuitivo para la publicación y compra de productos.
- Implementar métodos de autenticación seguros y una gestión eficiente de imágenes.
- Soportar múltiples dispositivos con una interfaz moderna y responsiva.

### 1.3 Descripción General del Producto

#### 1.3.1 Perspectiva del Producto
El sistema será una plataforma web desarrollada con **Next.js** y **TypeScript**, asegurando una experiencia rápida y escalable. Contará con integración para autenticación mediante **Clerk**, almacenamiento de imágenes con **ImageKit** y estilos implementados con **Tailwind CSS** y **DaisyUI**.

#### 1.3.2 Funcionalidades Principales
- Registro y autenticación de usuarios.
- Publicación y gestión de productos por parte de artesanos y campesinos.
- Visualización de productos y proceso de compra para los usuarios compradores.
- Comunicación entre vendedores y compradores dentro de la plataforma.
- Métodos de pago seguros y eficientes.

#### 1.3.3 Características de los Usuarios
- **Artesanos y campesinos**: Personas dedicadas a la producción de bienes artesanales o agrícolas que buscan vender sus productos sin intermediarios.
- **Compradores**: Personas interesadas en adquirir productos artesanales y agrícolas directamente de los productores.

#### 1.3.4 Limitaciones
- Inicialmente, la plataforma estará limitada al municipio de **La Unión, Antioquia**.
- Se requiere conexión a internet para su uso.
- Se aplicarán restricciones de productos según normativas legales vigentes.

---

## 2️⃣ Referencias
- **ISO/IEC/IEEE 29148:2011** - Especificación de requisitos de software.
- **Ejemplos de Especificaciones de Requisitos de Software** en [[ResearchGate](https://www.researchgate.net/publication/339396006_Towards_a_new_template_for_the_specification_of_requirements_in_semi-structured_natural_language)](https://www.researchgate.net/publication/339396006_Towards_a_new_template_for_the_specification_of_requirements_in_semi-structured_natural_language).

---

## 3️⃣ Requisitos Específicos

### 3.1 Interfaces Externas
| Elemento | Descripción |
|----------|------------|
| **Auth (Clerk)** | Manejo de autenticación y gestión de usuarios |
| **ImageKit** | Almacenamiento y optimización de imágenes |
| **Next.js API Routes** | Manejo de peticiones a la base de datos |
| **Pasarela de pagos** | Integración con sistemas de pago en línea |

### 3.2 Funcionalidades Principales

| Código | Requisito Funcional |
|--------|--------------------|
| FR01 | Registro y autenticación de usuarios mediante Clerk |
| FR02 | Creación, edición y eliminación de productos por parte de los vendedores |
| FR03 | Listado de productos con imágenes optimizadas por ImageKit |
| FR04 | Sistema de búsqueda y filtrado de productos |
| FR05 | Interfaz para la compra de productos |
| FR06 | Notificaciones de pedidos y mensajes entre usuarios |
| FR07 | Integración con pasarelas de pago como Stripe o PayPal para procesar transacciones de manera segura. |
| FR08 | Gestión de perfiles de usuario con información personal, preferencias y direcciones de envío. |
| FR09 | Implementación de un carrito de compras con opciones para agregar, editar y eliminar productos. |
| FR10 | Historial de compras y pedidos para compradores, con detalles del estado de cada transacción. |
| FR11 | Gestión de inventario por parte de los vendedores, con alertas de stock bajo. |
| FR12 | Sistema de reseñas y calificaciones para productos y vendedores. |
| FR13 | Módulo de soporte y ayuda con un chat en vivo o sistema de tickets. |
| FR14 | Generación de facturas electrónicas y comprobantes de pago automáticos. |
| FR15 | Opciones de envío con integración de servicios logísticos y cálculo de tarifas en tiempo real. |
| FR16 | Panel de control para vendedores con estadísticas de ventas y reportes de rendimiento. |
| FR17 | Implementación de seguridad mediante autenticación multifactor (2FA) para usuarios y vendedores. |
| FR18 | Funcionalidad de favoritos para que los compradores puedan guardar productos de interés. |
| FR19 | Sistema de cupones y descuentos administrados por los vendedores. |
| FR20 | Implementación de localización para mostrar productos cercanos o permitir la venta en ubicaciones específicas. |

### 3.3 Requisitos de Usabilidad
| Código | Requisito de Usabilidad |
|--------|-------------------------|
| UR01 | La plataforma debe ser accesible en dispositivos móviles y desktop |
| UR02 | El diseño de la interfaz debe ser intuitivo, siguiendo estándares UX/UI |
| UR03 | La carga de productos debe permitir la subida de imágenes optimizadas |
| UR04 | Implementación de temas claro y oscuro para accesibilidad |
| UR05 | Los formularios deben contar con validaciones en tiempo real |

### 3.4 Requisitos de Rendimiento
| Código | Requisito de Rendimiento |
|--------|--------------------------|
| PR01 | El sistema debe soportar hasta 500 usuarios concurrentes sin degradación del servicio |
| PR02 | Tiempo de carga de la página principal menor a 2 segundos |
| PR03 | Las imágenes deben ser cargadas y optimizadas en menos de 500 ms |
| PR04 | Respuesta de API menor a 200 ms en peticiones estándar |
| PR05 | Disponibilidad del sistema del 99.9% durante el mes |

### 3.5 Requisitos de Base de Datos
| Código | Requisito de Base de Datos |
|--------|----------------------------|
| DB01 | La base de datos debe almacenar información de usuarios y productos |
| DB02 | Debe contar con índices para mejorar la velocidad de búsqueda |
| DB03 | Integridad referencial entre tablas de productos y usuarios |
| DB04 | Historial de compras y transacciones seguras |
| DB05 | Encriptación de datos sensibles (contraseñas y datos financieros) |

### 3.6 Restricciones de Diseño
- **Uso exclusivo de Next.js con TypeScript**.
- **Almacenamiento de imágenes en ImageKit** para optimización y CDN.
- **Autenticación solo mediante Clerk**.
- **Diseño responsivo con Tailwind y DaisyUI**.

 ---

## 4️⃣ Términos y Condiciones 
Por este enlace compartimos nuestros [Términos Y Condiciones](https://github.com/agrop1/agrop1/blob/3586808e513862d8c60eb057a5c77f3490181422/TE%CC%81RMINOS%20Y%20CONDICIONES%20DE%20USO%20(1).pdf)

 ---

## 5️⃣ Vision Board
![Vision BBBB](https://github.com/agrop1/agrop1/blob/85221e788cf27ceade71deb4c4176e589f2f1552/PHOTO-2025-02-06-11-41-59.jpg)

 ---

# 📌 Deliverable #2 

## 1️⃣ Architecture & Data

### 1.1 Deployment Diagram
