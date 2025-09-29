# 🖥️ Taller de Laravel 11 — Coworking & Gestión de Reservas

## 🎯 Propósito
Practicar los comandos de Artisan enfocados en **modelos, migraciones, seeders, factories y CRUDs**.  
Adicionalmente, desarrollar **validaciones básicas con orientación de API**.

## 📌 Contexto
Administración de un **Coworking (sistema de reservas)**.  
Se desarrollarán recursos para gestionar:

- Salas
- Espacios
- Membresías
- Reservas
- Pagos

---

## ⚙️ Preparación

```bash
# Crear proyecto (ejemplo con Laravel 11)
composer create-project laravel/laravel:^11.6.1 coworking-api
cd coworking-api

# Copiar .env y configurar DB
cp .env.example .env
php artisan key:generate

# Instalar soporte API en Laravel 11 (si no existe)
php artisan install:api

# Ejecutar servidor
php artisan serve --host=0.0.0.0 --port=8000
Verifica conexión a la base de datos con:

bash
Copiar código
php artisan migrate:status
php artisan tinker
>>> DB::connection()->getPdo();

* 📐 1 Modelado
Nota: mínimo 6 modelos.

User (Laravel por defecto)

Member (perfil del usuario como miembro del coworking)

Plan (plan de membresía: Basic, Pro, Enterprise)

Space (sede o piso del coworking)

Room (sala dentro de un Space)

Amenity (comodidades: proyector, pizarra, TV, etc.)

Booking (reserva de una Room por un Member)

Payment (pago vinculado a una reserva o a un plan)

Invoice (comprobante/factura generada por un pago)

🔗 Relaciones propuestas
Member belongsTo User

Member belongsTo Plan

Space hasMany Room

Room belongsTo Space

Room belongsToMany Amenity (N:M con tabla pivote amenity_room)

Booking belongsTo Member & belongsTo Room

Payment belongsTo Booking

Invoice belongsTo Payment

📝 Ejercicio 1 — Crear modelos con migración y factory
bash
Copiar código
php artisan make:model Member    -m -f
php artisan make:model Plan      -m -f
php artisan make:model Space     -m -f
php artisan make:model Room      -m -f
php artisan make:model Amenity   -m -f
php artisan make:model Booking   -m -f
php artisan make:model Payment   -m -f
php artisan make:model Invoice   -m -f
Revisa database/migrations y define columnas según las especificaciones.

* 🏗️ 2 Factories & Seeders
Ejercicio 3 — Crear seeders
bash
Copiar código
php artisan make:seeder PlanSeeder
php artisan make:seeder AmenitySeeder
php artisan make:seeder SpaceRoomSeeder
php artisan make:seeder MemberSeeder
php artisan make:seeder BookingPaymentSeeder
Ejemplo PlanSeeder:

php
Copiar código
Plan::query()->insert([
  ['name'=>'Basic','monthly_hours'=>10,'guest_passes'=>1,'price'=>99.00,'created_at'=>now(),'updated_at'=>now()],
  ['name'=>'Pro','monthly_hours'=>30,'guest_passes'=>3,'price'=>249.00,'created_at'=>now(),'updated_at'=>now()],
  ['name'=>'Enterprise','monthly_hours'=>100,'guest_passes'=>10,'price'=>799.00,'created_at'=>now(),'updated_at'=>now()],
]);

* 🔄 3 CRUDs con orientación API
Ejercicio 5 — Generar controladores API
bash
Copiar código
php artisan make:controller PlanController --api
php artisan make:controller SpaceController --api
php artisan make:controller RoomController --api
php artisan make:controller AmenityController --api
php artisan make:controller MemberController --api
php artisan make:controller BookingController --api
php artisan make:controller PaymentController --api
php artisan make:controller InvoiceController --api

* ✅ 4 Validación básica con Form Requests
bash
Copiar código
php artisan make:request StoreRoomRequest
php artisan make:request UpdateRoomRequest
php artisan make:request StoreBookingRequest
php artisan make:request UpdateBookingRequest
Ejemplo StoreRoomRequest:

php
Copiar código
public function rules(): array {
  return [
    'space_id'  => ['required','exists:spaces,id'],
    'name'      => ['required','string','min:3','max:120','unique:rooms,name'],
    'capacity'  => ['required','integer','min:1','max:200'],
    'type'      => ['required','in:meeting,workshop,phonebooth,auditorium'],
    'is_active' => ['boolean'],
  ];
}

* 🔥 5 Endpoints con Postman
GET /api/spaces — listar sedes

POST /api/spaces — crear Space

POST /api/rooms — crear sala

POST /api/rooms/{room}/amenities/{amenity} — vincular comodidad

GET /api/rooms?space_id=... — filtrar por sede

POST /api/bookings — crear reserva

PUT /api/bookings/{id} — modificar horarios

POST /api/payments — registrar pago

POST /api/invoices — generar factura

GET /api/members/{id}/bookings — reservas por miembro

* 🏆 6 Desafíos
Básico (5 puntos)
Soft Deletes en rooms y bookings

Paginación y filtros dinámicos

Intermedio (12 puntos)
Validar solapamiento de reservas

BookingPolicy para cancelación por dueño

BookingObserver para generar Payment automático

Avanzado (18 puntos)
Rate Limiting: máximo 3 reservas por minuto por usuario

🔧 Comandos Artisan útiles
bash
Copiar código
php artisan list
php artisan help make:model
php artisan make:model X -m -f
php artisan make:migration add_column_to_table --table=table
php artisan migrate / migrate:rollback / migrate:fresh --seed
php artisan make:seeder XSeeder && php artisan db:seed --class=XSeeder
php artisan make:factory XFactory
php artisan make:controller XController --api
php artisan make:request StoreXRequest
php artisan route:list
php artisan tinker
php artisan config:cache && php artisan route:cache && php artisan cache:clear
📋 Criterios de evaluación
Migraciones y relaciones correctas

Uso coherente de factories y seeders

Endpoints RESTful con validaciones correctas

Uso de Artisan en todo el flujo

Claridad de código y buenas prácticas

📦 Entregables
Repositorio con:

app/Models completos y relaciones

database/migrations, database/factories, database/seeders

Controladores API + Requests de validación

routes/api.php con recursos y endpoints adicionales

Colección Postman/Insomnia exportada

Instrucción final:

bash
Copiar código
php artisan migrate:fresh --seed