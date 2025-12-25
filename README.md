# Mr. Pastel - Aplicación Web de Pastelería

## Descripción del Proyecto

Mr. Pastel es una aplicación web completa desarrollada en React para la gestión y comercialización de productos de pastelería. La aplicación permite a los usuarios explorar un catálogo de productos, realizar compras en línea, gestionar su carrito de compras y completar transacciones mediante integración con Stripe. Además, incluye un panel de administración completo para gestionar productos, usuarios y visualizar estadísticas del negocio.

La aplicación está diseñada para conectar con un backend REST API desarrollado en Java Spring Boot, proporcionando una arquitectura moderna y escalable para una tienda de pastelería en línea.

## Características Principales

### Para Usuarios Clientes

- **Catálogo de Productos**: Visualización completa del catálogo con búsqueda por nombre y filtrado por categorías
- **Detalles de Productos**: Páginas detalladas con información completa de cada producto
- **Carrito de Compras**: Gestión completa del carrito con persistencia en localStorage y sincronización con backend
- **Autenticación de Usuarios**: Sistema de registro y login con tokens JWT
- **Perfil de Usuario**: Gestión de información personal del usuario autenticado
- **Historial de Pedidos**: Visualización de pedidos realizados por el usuario
- **Proceso de Pago**: Integración completa con Stripe para procesamiento de pagos seguros
- **Blog**: Sección de blog con artículos sobre pastelería y consejos
- **Página Nosotros**: Información sobre la historia y valores de la pastelería
- **Contacto**: Formulario de contacto para comunicación con la empresa
- **Música de Fondo**: Reproducción opcional de música ambiente durante la navegación

### Para Administradores

- **Dashboard Administrativo**: Panel de control con estadísticas y métricas del negocio
- **Gráficos y Visualizaciones**: 
  - Gráfico de torta con distribución de productos por categoría
  - Gráfico de barras con distribución de precios
  - Gráfico de stock mostrando productos con menor inventario
- **Gestión de Productos**: CRUD completo para productos (crear, leer, actualizar, eliminar)
- **Gestión de Usuarios**: Administración completa de usuarios del sistema
- **Rutas Protegidas**: Acceso restringido solo para usuarios con rol de administrador

## Estructura del Proyecto

```
mr-pastel-react/
├── public/
│   ├── images/          # Imágenes de productos, logos y recursos visuales
│   ├── music/           # Archivos de audio para música de fondo
│   ├── index.html       # HTML principal de la aplicación
│   └── manifest.json    # Configuración PWA
├── src/
│   ├── components/      # Componentes reutilizables
│   │   ├── admin/      # Componentes específicos del panel de administración
│   │   │   ├── AdminLayout.jsx
│   │   │   └── SidebarAdmin.jsx
│   │   ├── CheckoutStripe.jsx    # Componente de pago con Stripe
│   │   ├── Footer.jsx            # Pie de página
│   │   ├── Navbar.jsx            # Barra de navegación principal
│   │   ├── ProductCard.jsx       # Tarjeta de producto para catálogo
│   │   ├── ProductCardBackend.jsx # Tarjeta de producto para backend
│   │   ├── ProductGrid.jsx       # Grilla de productos
│   │   └── ProtectedRoute.jsx    # Componente para proteger rutas
│   ├── context/         # Contextos de React para estado global
│   │   ├── AuthContext.jsx       # Contexto de autenticación
│   │   ├── AuthContextBackend.jsx
│   │   ├── CartContext.jsx       # Contexto del carrito de compras
│   │   ├── Carrito.jsx
│   │   ├── MusicContext.jsx      # Contexto para música de fondo
│   │   ├── OrderContext.jsx      # Contexto de pedidos
│   │   └── ProductsContext.jsx   # Contexto de productos
│   ├── data/            # Datos mock y semillas
│   │   ├── blogs.js              # Artículos del blog
│   │   ├── products.js           # Productos de ejemplo
│   │   ├── regions.js            # Regiones de Chile
│   │   └── seedUsers.js          # Usuarios de prueba
│   ├── pages/           # Páginas principales de la aplicación
│   │   ├── admin/       # Páginas del panel de administración
│   │   │   ├── charts/  # Componentes de gráficos
│   │   │   │   ├── ChartCategorias.jsx
│   │   │   │   ├── ChartPrecios.jsx
│   │   │   │   └── ChartStock.jsx
│   │   │   ├── AdminHome.jsx     # Dashboard principal
│   │   │   ├── ProductoForm.jsx  # Formulario de productos
│   │   │   ├── ProductosAdmin.jsx # Gestión de productos
│   │   │   ├── UsuarioForm.jsx    # Formulario de usuarios
│   │   │   └── UsuariosAdmin.jsx  # Gestión de usuarios
│   │   ├── Blog.jsx              # Lista de artículos del blog
│   │   ├── BlogDetalle.jsx       # Detalle de artículo
│   │   ├── Carrito.jsx           # Página del carrito de compras
│   │   ├── CarritoBackend.jsx
│   │   ├── Contacto.jsx          # Formulario de contacto
│   │   ├── Home.jsx              # Página de inicio
│   │   ├── Login.jsx             # Página de inicio de sesión
│   │   ├── LoginBackend.jsx
│   │   ├── Nosotros.jsx          # Página sobre la empresa
│   │   ├── PagoConfirmacion.jsx  # Confirmación de pago
│   │   ├── PagoExitoso.jsx       # Página de éxito de pago
│   │   ├── Pedidos.jsx           # Historial de pedidos
│   │   ├── Perfil.jsx            # Perfil de usuario
│   │   ├── ProductoDetalle.jsx   # Detalle de producto
│   │   ├── Productos.jsx         # Catálogo de productos
│   │   ├── Registro.jsx          # Registro de nuevos usuarios
│   │   └── RegistroBackend.jsx
│   ├── services/         # Servicios y APIs
│   │   └── api.js                # Servicio centralizado de API
│   ├── styles/           # Archivos CSS
│   │   ├── admin.css
│   │   ├── blog.css
│   │   ├── CheckoutStripe.css
│   │   ├── detalle.css
│   │   ├── estilos.css
│   │   ├── Footer.css
│   │   ├── home.css
│   │   ├── nosotros.css
│   │   ├── PagoConfirmacion.css
│   │   ├── PagoExitoso.css
│   │   └── productos.css
│   ├── test/             # Pruebas unitarias
│   │   └── test.spec.js
│   ├── utils/            # Utilidades
│   │   └── validators.js # Validadores de formularios
│   ├── App.jsx           # Componente principal y enrutador
│   ├── index.js          # Punto de entrada de la aplicación
│   └── index.css         # Estilos globales
├── package.json          # Dependencias y scripts del proyecto
├── karma.conf.js         # Configuración de Karma para pruebas
└── README.md             # Este archivo
```

## Tecnologías Utilizadas

### Frontend

- **React 19.2.0**: Biblioteca principal para la construcción de la interfaz de usuario
- **React Router DOM 7.9.4**: Enrutamiento y navegación entre páginas
- **React Bootstrap 2.10.10**: Componentes UI basados en Bootstrap
- **Bootstrap 5.3.8**: Framework CSS para diseño responsive
- **React Icons 5.5.0**: Biblioteca de iconos
- **Recharts 3.3.0**: Biblioteca para gráficos y visualizaciones de datos

### Integración de Pagos

- **Stripe React Stripe JS 2.9.0**: SDK de React para integración con Stripe
- **Stripe JS 4.0.0**: Biblioteca JavaScript de Stripe

### Testing

- **React Testing Library 16.3.0**: Utilidades para pruebas de componentes React
- **Jasmine Core 5.12.1**: Framework de pruebas
- **Karma 6.4.4**: Test runner con soporte para múltiples navegadores

### Desarrollo

- **React Scripts 5.0.1**: Scripts y configuración para Create React App
- **Babel**: Transpilador de JavaScript
- **ESLint**: Linter para JavaScript y React

## Configuración e Instalación

### Requisitos Previos

- Node.js (versión 14 o superior)
- npm (versión 6 o superior) o yarn
- Backend API ejecutándose en `http://localhost:8080` (o configurar la variable de entorno)

### Instalación

1. Clonar el repositorio o descargar el proyecto
git remote add origin https://github.com/James14k/Mr-Pastel-React.git
2. Instalar las dependencias:

```bash
npm install
```

3. Configurar variables de entorno (opcional):

Crear un archivo `.env` en la raíz del proyecto con:

```
REACT_APP_API_URL=http://localhost:8080
```

4. Iniciar el servidor de desarrollo:

```bash
npm start
```

La aplicación estará disponible en `http://localhost:3000`

### Scripts Disponibles

- `npm start`: Inicia el servidor de desarrollo en modo watch
- `npm test`: Ejecuta las pruebas unitarias en modo interactivo
- `npm run build`: Construye la aplicación para producción en la carpeta `build`
- `npm run eject`: Expone la configuración de webpack y otras herramientas (operación irreversible)

## Arquitectura de la Aplicación

### Contextos de React

La aplicación utiliza múltiples contextos de React para gestionar el estado global:

1. **AuthContext**: Maneja la autenticación de usuarios, tokens JWT y roles
2. **CartContext**: Gestiona el carrito de compras con persistencia en localStorage
3. **ProductsContext**: Administra el estado de los productos y operaciones CRUD
4. **OrderContext**: Maneja el estado de los pedidos
5. **MusicContext**: Controla la reproducción de música de fondo

### Rutas Protegidas

El componente `ProtectedRoute` protege rutas que requieren autenticación o roles específicos:

- Rutas de usuario: `/perfil`, `/pedidos`, `/pago`
- Rutas de administrador: `/admin/*` (requiere rol `admin`)

### Integración con Backend

La aplicación se comunica con un backend REST API mediante:

- Endpoints de autenticación: `/api/auth/login`, `/api/auth/registro`
- Endpoints de productos: `/api/productos`
- Endpoints de carrito: `/api/carrito/{usuarioId}`
- Endpoints de usuarios: `/api/usuarios`
- Endpoints de pagos: `/api/pagos/create-payment-intent`

El servicio `api.js` centraliza todas las llamadas a la API con manejo de errores y autenticación mediante tokens Bearer.

### Integración con Stripe

La aplicación integra Stripe para procesamiento de pagos:

1. Se crea un PaymentIntent en el backend
2. El componente `CheckoutStripe` maneja la interfaz de pago
3. Se procesa el pago mediante el SDK de Stripe
4. Se redirige al usuario a la página de confirmación

## Funcionalidades Detalladas

### Catálogo de Productos

- Búsqueda en tiempo real por nombre de producto
- Filtrado por categorías dinámicas
- Paginación de resultados (8 productos por página)
- Carga de productos desde API backend
- Manejo de estados de carga y errores
- Normalización de datos para compatibilidad con diferentes formatos de respuesta

### Carrito de Compras

- Agregar productos con cantidad personalizable
- Actualizar cantidades
- Eliminar productos individuales
- Vaciar carrito completo
- Cálculo automático de totales y subtotales
- Persistencia en localStorage
- Sincronización con backend (opcional)

### Panel de Administración

- Dashboard con métricas clave:
  - Total de usuarios registrados
  - Total de productos en catálogo
  - Cantidad de administradores
  - Número de categorías únicas
- Visualizaciones:
  - Distribución de productos por categoría (gráfico de torta)
  - Distribución de precios por rangos (gráfico de barras)
  - Top 5 productos con menor stock (gráfico de barras)
- Gestión CRUD de productos y usuarios

### Sistema de Autenticación

- Registro de nuevos usuarios
- Login con email y contraseña
- Tokens JWT almacenados en localStorage
- Recuperación de sesión al recargar la página
- Protección de rutas según rol de usuario
- Cierre de sesión con limpieza de datos locales

## Estilos y Diseño

La aplicación utiliza una combinación de:

- Bootstrap 5 para el sistema de grid y componentes base
- React Bootstrap para componentes interactivos
- CSS personalizado en la carpeta `styles/` para estilos específicos
- Diseño responsive que se adapta a dispositivos móviles, tablets y desktop
- Tema de colores consistente con la identidad de marca de la pastelería

## Pruebas

El proyecto incluye configuración para pruebas con:

- Karma como test runner
- Jasmine como framework de pruebas
- React Testing Library para pruebas de componentes
- Configuración de cobertura de código

Ejecutar pruebas:

```bash
npm test
```

## Despliegue

### Construcción para Producción

```bash
npm run build
```

Esto genera una carpeta `build/` con los archivos optimizados y minificados listos para desplegar.

### Consideraciones de Despliegue

- Configurar la variable de entorno `REACT_APP_API_URL` con la URL del backend en producción
- Configurar las claves de Stripe para producción (reemplazar las claves de prueba)
- Asegurar que el backend esté accesible desde el dominio de producción
- Configurar HTTPS para transacciones seguras
- Revisar la configuración de CORS en el backend

## Estructura de Datos

### Producto

```javascript
{
  id: number,
  nombre: string,
  categoria: string,
  precio: number,
  stock: number,
  imagen: string
}
```

### Usuario

```javascript
{
  id: number,
  nombre: string,
  email: string,
  rut: string,
  role: 'user' | 'admin'
}
```

### Item del Carrito

```javascript
{
  id: number,
  nombre: string,
  precio: number,
  cantidad: number,
  imagen: string
}
```

## Variables de Entorno

- `REACT_APP_API_URL`: URL base del backend API (default: `http://localhost:8080`)

## Dependencias Principales

### Producción

- react: ^19.2.0
- react-dom: ^19.2.0
- react-router-dom: ^7.9.4
- react-bootstrap: ^2.10.10
- bootstrap: ^5.3.8
- @stripe/react-stripe-js: ^2.9.0
- @stripe/stripe-js: ^4.0.0
- react-icons: ^5.5.0
- recharts: ^3.3.0

### Desarrollo

- react-scripts: 5.0.1
- @testing-library/react: ^16.3.0
- karma: ^6.4.4
- jasmine-core: ^5.12.1

## Notas de Desarrollo

- La aplicación está diseñada para trabajar con un backend REST API
- Los datos mock en `src/data/` pueden usarse para desarrollo sin backend
- El sistema de autenticación utiliza tokens JWT almacenados en localStorage
- El carrito persiste en localStorage para mantener el estado entre sesiones
- La integración con Stripe requiere configuración de claves API en el backend

## Contacto y Soporte

Para consultas sobre el proyecto, contactar al equipo de desarrollo.
hawkdurant.jed@gmail.com

---

**Versión**: 0.1.0  
**Última actualización**: 2025

