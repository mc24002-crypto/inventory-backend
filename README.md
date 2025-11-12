# Inventory Management System - Backend API<p align="center">

  <a href="http://nestjs.com/" target="blank"><img src="https://nestjs.com/img/logo-small.svg" width="120" alt="Nest Logo" /></a>

Sistema completo de gestión de inventario construido con NestJS, MySQL y Prisma.</p>



## 🚀 Características[circleci-image]: https://img.shields.io/circleci/build/github/nestjs/nest/master?token=abc123def456

[circleci-url]: https://circleci.com/gh/nestjs/nest

- **Autenticación JWT** con roles RBAC (ADMIN, MANAGER, CLERK)

- **Gestión de productos** con categorías, SKU y código de barras  <p align="center">A progressive <a href="http://nodejs.org" target="_blank">Node.js</a> framework for building efficient and scalable server-side applications.</p>

- **Control de inventario** multi-almacén con niveles de stock    <p align="center">

- **Movimientos de stock** transaccionales (IN/OUT/ADJUST)<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/v/@nestjs/core.svg" alt="NPM Version" /></a>

- **Órdenes de compra** con recepción parcial/completa<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/l/@nestjs/core.svg" alt="Package License" /></a>

- **Órdenes de venta** con fulfillment automático<a href="https://www.npmjs.com/~nestjscore" target="_blank"><img src="https://img.shields.io/npm/dm/@nestjs/common.svg" alt="NPM Downloads" /></a>

- **Soft delete** en todas las entidades principales<a href="https://circleci.com/gh/nestjs/nest" target="_blank"><img src="https://img.shields.io/circleci/build/github/nestjs/nest/master" alt="CircleCI" /></a>

- **Documentación OpenAPI/Swagger** en `/docs`<a href="https://discord.gg/G7Qnnhy" target="_blank"><img src="https://img.shields.io/badge/discord-online-brightgreen.svg" alt="Discord"/></a>

- **Validación** completa de DTOs<a href="https://opencollective.com/nest#backer" target="_blank"><img src="https://opencollective.com/nest/backers/badge.svg" alt="Backers on Open Collective" /></a>

- **Transacciones** atómicas en operaciones críticas<a href="https://opencollective.com/nest#sponsor" target="_blank"><img src="https://opencollective.com/nest/sponsors/badge.svg" alt="Sponsors on Open Collective" /></a>

  <a href="https://paypal.me/kamilmysliwiec" target="_blank"><img src="https://img.shields.io/badge/Donate-PayPal-ff3f59.svg" alt="Donate us"/></a>

## 📋 Requisitos Previos    <a href="https://opencollective.com/nest#sponsor"  target="_blank"><img src="https://img.shields.io/badge/Support%20us-Open%20Collective-41B883.svg" alt="Support us"></a>

  <a href="https://twitter.com/nestframework" target="_blank"><img src="https://img.shields.io/twitter/follow/nestframework.svg?style=social&label=Follow" alt="Follow us on Twitter"></a>

- Node.js 18+ </p>

- MySQL 8+  <!--[![Backers on Open Collective](https://opencollective.com/nest/backers/badge.svg)](https://opencollective.com/nest#backer)

- npm o yarn  [![Sponsors on Open Collective](https://opencollective.com/nest/sponsors/badge.svg)](https://opencollective.com/nest#sponsor)-->



## 🛠️ Instalación## Description



### 1. Instalar dependencias[Nest](https://github.com/nestjs/nest) framework TypeScript starter repository.



```bash## Project setup

npm install

``````bash

$ npm install

### 2. Configurar variables de entorno```



Copia el archivo `.env.example` a `.env` y configura las variables:## Compile and run the project



```env```bash

DATABASE_URL="mysql://root:password123@localhost:3306/inventorydb"# development

JWT_SECRET="your-super-secret-jwt-key-change-in-production"$ npm run start

JWT_EXPIRES_IN="7d"

NODE_ENV="development"# watch mode

PORT=3000$ npm run start:dev

```

# production mode

### 3. Iniciar base de datos con Docker (opcional)$ npm run start:prod

```

```bash

docker-compose up -d## Run tests

```

```bash

O configura MySQL manualmente y crea la base de datos:# unit tests

$ npm run test

```sql

CREATE DATABASE inventorydb;# e2e tests

```$ npm run test:e2e



### 4. Ejecutar migraciones de Prisma# test coverage

$ npm run test:cov

```bash```

npm run prisma:generate

npm run prisma:migrate## Deployment

```

When you're ready to deploy your NestJS application to production, there are some key steps you can take to ensure it runs as efficiently as possible. Check out the [deployment documentation](https://docs.nestjs.com/deployment) for more information.

### 5. Ejecutar seed (datos iniciales)

If you are looking for a cloud-based platform to deploy your NestJS application, check out [Mau](https://mau.nestjs.com), our official platform for deploying NestJS applications on AWS. Mau makes deployment straightforward and fast, requiring just a few simple steps:

```bash

npm run prisma:seed```bash

```$ npm install -g @nestjs/mau

$ mau deploy

Esto creará:```

- Usuario ADMIN (email: `admin@local`, password: `Admin123!`)

- Usuario MANAGER (email: `manager@local`, password: `Manager123!`)With Mau, you can deploy your application in just a few clicks, allowing you to focus on building features rather than managing infrastructure.

- 3 categorías de productos

- 1 almacén principal## Resources

- 2 proveedores

- 2 clientesCheck out a few resources that may come in handy when working with NestJS:

- 5 productos con stock inicial

- Visit the [NestJS Documentation](https://docs.nestjs.com) to learn more about the framework.

## 🏃 Ejecución- For questions and support, please visit our [Discord channel](https://discord.gg/G7Qnnhy).

- To dive deeper and get more hands-on experience, check out our official video [courses](https://courses.nestjs.com/).

### Modo desarrollo- Deploy your application to AWS with the help of [NestJS Mau](https://mau.nestjs.com) in just a few clicks.

```bash- Visualize your application graph and interact with the NestJS application in real-time using [NestJS Devtools](https://devtools.nestjs.com).

npm run start:dev- Need help with your project (part-time to full-time)? Check out our official [enterprise support](https://enterprise.nestjs.com).

```- To stay in the loop and get updates, follow us on [X](https://x.com/nestframework) and [LinkedIn](https://linkedin.com/company/nestjs).

- Looking for a job, or have a job to offer? Check out our official [Jobs board](https://jobs.nestjs.com).

### Modo producción

```bash## Support

npm run build

npm run start:prodNest is an MIT-licensed open source project. It can grow thanks to the sponsors and support by the amazing backers. If you'd like to join them, please [read more here](https://docs.nestjs.com/support).

```

## Stay in touch

El servidor estará disponible en:

- API: http://localhost:3000- Author - [Kamil Myśliwiec](https://twitter.com/kammysliwiec)

- Swagger Docs: http://localhost:3000/docs- Website - [https://nestjs.com](https://nestjs.com/)

- Twitter - [@nestframework](https://twitter.com/nestframework)

## 📚 Documentación API

## License

Una vez iniciado el servidor, accede a la documentación interactiva en:

Nest is [MIT licensed](https://github.com/nestjs/nest/blob/master/LICENSE).

**http://localhost:3000/docs**

### Endpoints principales:

#### Autenticación
- `POST /auth/login` - Login con email y contraseña

#### Usuarios
- `GET /users` - Listar usuarios (paginado)
- `POST /users` - Crear usuario (ADMIN)
- `GET /users/:id` - Obtener usuario
- `PATCH /users/:id` - Actualizar usuario (ADMIN)
- `DELETE /users/:id` - Eliminar usuario (ADMIN)

#### Categorías
- `GET /categories` - Listar categorías
- `POST /categories` - Crear categoría (ADMIN/MANAGER)
- `GET /categories/:id` - Obtener categoría
- `PATCH /categories/:id` - Actualizar categoría (ADMIN/MANAGER)
- `DELETE /categories/:id` - Eliminar categoría (ADMIN)

#### Productos
- `GET /products` - Listar productos (con filtros)
  - `?categoryId=` - Filtrar por categoría
  - `?sku=` - Buscar por SKU
  - `?name=` - Buscar por nombre
  - `?minStockAlert=true` - Solo productos con stock bajo
- `POST /products` - Crear producto (ADMIN/MANAGER)
- `GET /products/:id` - Obtener producto con inventario
- `PATCH /products/:id` - Actualizar producto (ADMIN/MANAGER)
- `DELETE /products/:id` - Eliminar producto (ADMIN)

#### Inventario
- `GET /inventory/levels` - Obtener niveles de inventario
  - `?warehouseId=` - Filtrar por almacén
  - `?productId=` - Filtrar por producto
- `POST /inventory/adjust` - Ajuste manual de inventario (ADMIN/MANAGER)

#### Movimientos de Stock
- `POST /stock-movements/in` - Entrada de stock (ADMIN/MANAGER)
- `POST /stock-movements/out` - Salida de stock (ADMIN/MANAGER)
- `GET /stock-movements` - Historial de movimientos

#### Órdenes de Compra
- `POST /purchase-orders` - Crear orden (DRAFT)
- `GET /purchase-orders` - Listar órdenes
- `GET /purchase-orders/:id` - Obtener orden
- `POST /purchase-orders/:id/order` - Marcar como ORDERED
- `POST /purchase-orders/:id/receive` - Recibir mercancía

#### Órdenes de Venta
- `POST /sales-orders` - Crear orden (DRAFT)
- `GET /sales-orders` - Listar órdenes
- `GET /sales-orders/:id` - Obtener orden
- `POST /sales-orders/:id/confirm` - Confirmar orden
- `POST /sales-orders/:id/fulfill` - Cumplir orden (descuenta inventario)

#### Proveedores
- `GET /suppliers` - Listar proveedores
- `POST /suppliers` - Crear proveedor (ADMIN/MANAGER)
- CRUD completo

#### Clientes
- `GET /customers` - Listar clientes
- `POST /customers` - Crear cliente (ADMIN/MANAGER)
- CRUD completo

#### Almacenes
- `GET /warehouses` - Listar almacenes
- `POST /warehouses` - Crear almacén (ADMIN/MANAGER)
- CRUD completo

## 🔐 Autenticación

1. Obtén un token JWT haciendo login:

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@local",
    "password": "Admin123!"
  }'
```

2. Usa el token en las siguientes peticiones:

```bash
curl -X GET http://localhost:3000/products \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

En Swagger, haz clic en "Authorize" e introduce: `Bearer YOUR_TOKEN`

## 🎯 Roles y Permisos

- **ADMIN**: Acceso total (crear usuarios, eliminar productos, etc.)
- **MANAGER**: Gestión operativa (productos, inventario, órdenes)
- **CLERK**: Solo lectura en la mayoría de endpoints

## 🧪 Tests

### Tests unitarios
```bash
npm test
```

### Tests E2E
```bash
npm run test:e2e
```

### Cobertura
```bash
npm run test:cov
```

## 📊 Base de Datos

### Ver datos con Prisma Studio
```bash
npm run prisma:studio
```

Abre http://localhost:5555 en tu navegador

### Crear nueva migración
```bash
npx prisma migrate dev --name descripcion_del_cambio
```

### Resetear base de datos
```bash
npx prisma migrate reset
```

## 🔄 Flujos de Trabajo

### Flujo de Compra
1. Crear orden de compra (DRAFT)
2. Marcar como ORDERED
3. Recibir mercancía (genera movimientos IN y actualiza inventario)
4. Estado cambia a RECEIVED cuando se recibe todo

### Flujo de Venta
1. Crear orden de venta (DRAFT)
2. Confirmar orden (CONFIRMED)
3. Cumplir orden (genera movimientos OUT, descuenta inventario)
4. Estado cambia a FULFILLED

### Ajuste de Inventario
- Usa `/inventory/adjust` para correcciones manuales
- Genera un movimiento tipo ADJUST
- Requiere rol ADMIN o MANAGER

## 🏗️ Arquitectura

```
src/
├── auth/              # Autenticación JWT y guards
├── users/             # Gestión de usuarios
├── categories/        # Categorías de productos
├── suppliers/         # Proveedores
├── customers/         # Clientes
├── warehouses/        # Almacenes
├── products/          # Catálogo de productos
├── inventory/         # Niveles de inventario
├── stock-movements/   # Movimientos de stock
├── purchase-orders/   # Órdenes de compra
├── sales-orders/      # Órdenes de venta
├── prisma/            # Cliente Prisma (global)
├── common/            # DTOs, filters, decorators comunes
├── app.module.ts      # Módulo raíz
└── main.ts            # Bootstrap de la aplicación
```

## 📝 Notas de Implementación

- **Soft Delete**: Los registros eliminados tienen `deletedAt` != null y se filtran automáticamente
- **Transacciones**: Todos los movimientos de stock usan transacciones de Prisma
- **Validación**: Class-validator en todos los DTOs
- **Paginación**: Soportada en todos los endpoints de listado (`?page=1&limit=20`)
- **Ordenamiento**: `?sort=field:asc` o `?sort=field:desc`
- **Búsqueda**: `?search=term` busca en campos relevantes

## 🐛 Troubleshooting

### Error de conexión a MySQL
- Verifica que MySQL esté corriendo
- Comprueba las credenciales en `.env`
- Asegúrate de que la base de datos existe

### Errores de Prisma
```bash
npm run prisma:generate
```

### Puerto en uso
Cambia `PORT` en `.env` o mata el proceso:
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Linux/Mac
lsof -ti:3000 | xargs kill
```

## 📄 Licencia

UNLICENSED - Uso interno

## 👥 Autor

Backend Senior Developer
