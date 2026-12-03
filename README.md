# Sistema web de la Posta de Salud Comunitaria

Proyecto integrador de DSI406 Tecnología Backend (Laravel + PostgreSQL).

## Requisitos
- PHP 8.3 o superior con pdo_pgsql
- Composer 2 y PostgreSQL

## Instalación
1. git clone https://github.com/Jholsen-Eight/posta_salud.git
2. cd posta_salud
3. composer install
4. copy .env.example .env   (y completar DB_PASSWORD)
5. php artisan key:generate
6. Crear la base de datos posta_salud en PostgreSQL
7. php artisan migrate
8. php artisan serve

Autor: Jolsen Americo Quispe Quispe


## Cuentas de prueba (contraseña: `password`)

| Rol | Correo |
|-----|--------|
| Administrador | `admin@posta.test` |
| Personal médico | `medico@posta.test` |
| Recepción | `recepcion@posta.test` |

## Matriz de permisos por rol

| Acción | Administrador | Personal médico | Recepción |
|--------|:-------------:|:---------------:|:---------:|
| Iniciar y cerrar sesión | ✔ | ✔ | ✔ |
| Listar y ver pacientes | ✔ | ✔ | ✔ |
| Registrar y editar pacientes | ✔ | ✖ | ✔ |
| Eliminar pacientes | ✔ | ✖ | ✖ |
| Gestionar personal médico | ✔ | ✖ | ✖ |
| Gestionar usuarios y roles | ✔ | ✖ | ✖ |