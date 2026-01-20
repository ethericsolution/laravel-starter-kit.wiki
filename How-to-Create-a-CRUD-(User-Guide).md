---
This page explains **how to generate a new CRUD** using the built-in Artisan command.

No internal details. No implementation logic.
Just **what to run and what you’ll get**.

---

## ✅ Command to Create a CRUD

To generate a new CRUD, run:

```bash
php artisan make:crud User
```

Replace `User` with your desired model name (singular, StudlyCase).

Examples:

```bash
php artisan make:crud Product
php artisan make:crud Customer
php artisan make:crud Invoice
```

---

## 📂 What This Command Creates

Running the command will automatically generate:

### Backend

* Model
* Migration
* Controller
* Store Request
* Update Request
* Factory

### Frontend

* Index view (list page)
* Shared form view (create + edit)

### Testing

* Pest feature test for CRUD

---

## 📁 Generated File Locations

For `php artisan make:crud User`:

```
app/Models/User.php
app/Http/Controllers/UserController.php
app/Http/Requests/User/
 ├── StoreRequest.php
 └── UpdateRequest.php

database/migrations/*_create_users_table.php
database/factories/UserFactory.php

resources/views/users/
 ├── index.blade.php
 └── form.blade.php

tests/Feature/UserCrudTest.php
```

---

## 🧭 Next Required Step (Important)

⚠️ **Routes are NOT created automatically**

You must manually register the route.

Add this to `routes/web.php`:

```php
Route::resource('users', UserController::class);
```

---

## 🖥️ How the UI Works

### Index Page

* Displays paginated records
* Supports sorting and searching
* Includes edit and delete actions

URL example:

```
/users
```

---

### Create & Edit Form

* Uses a **single shared form**
* Automatically switches between:

  * Create
  * Edit
* Validation errors are handled automatically

URLs:

```
/users/create
/users/{user}/edit
```

---

## 🔐 Validation

Validation logic is handled in:

```
app/Http/Requests/User/
```

* `StoreRequest` → create rules
* `UpdateRequest` → update rules

You should modify these files to match your business rules.

---

## 🧪 Testing

A feature test is generated automatically.

Run tests using:

```bash
php artisan test
```

You can extend the test to add:

* Authorization checks
* Edge cases
* Role-based access

---

## 🛠 Common Customizations

After generating CRUD, you may want to:

* Add fields to migration
* Update form inputs
* Adjust validation rules
* Add policies for authorization
* Customize table columns

This is expected — the generator provides a **solid starting point**, not a finished product.

---

## ✅ Naming Rules

Always use:

* **Singular** model name
* **StudlyCase**

✔ Correct:

```bash
php artisan make:crud OrderItem
```

❌ Incorrect:

```bash
php artisan make:crud order_items
```

---

## 🧠 Notes

* Existing files are **not overwritten**
* If a file already exists, it will be skipped
* You can safely run the command multiple times for different models

---

## Summary

To create a new CRUD:

1. Run:

   ```bash
   php artisan make:crud ModelName
   ```
2. Add the route manually
3. Customize fields, validation, and UI
4. Run migrations
5. Start using the CRUD

That’s it 🚀

---