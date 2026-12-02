# 🏟️ Rekrea — Sports Facility Reservation System

**Rekrea** is a web application that lets schools, sports clubs and individuals find and book sports facilities by the hour. Built as a team project at FERI, University of Maribor (course *Projektno vodenje in komuniciranje*), planned with the **PRINCE2** method.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

## ✨ Features

**Visitor**
- Browse facilities by category, see details, capacity, price per hour and opening hours

**Registered user**
- Registration and login (passwords hashed with `password_hash`)
- Book hourly time slots, view and cancel own reservations
- Edit profile and change password

**Administrator**
- Dashboard with overview
- Manage facilities, categories and opening hours
- Confirm / reject reservations
- Manage users

## 🗄️ Database

5 related tables in MySQL, accessed through **PDO prepared statements**:

```
uporabniki ──< rezervacije >── sportni_objekti >── kategorije_objektov
                                      │
                                      └──< delovni_cas
```

| Table | Purpose |
|---|---|
| `uporabniki` | users and roles (user / admin) |
| `kategorije_objektov` | facility categories |
| `sportni_objekti` | facilities, capacity, price, status |
| `rezervacije` | reservations with status (pending, confirmed, rejected, cancelled) |
| `delovni_cas` | opening hours per day of week |

## 🚀 Run locally

1. Install [XAMPP](https://www.apachefriends.org/) and copy the `rekrea` folder to `C:\xampp\htdocs\`
2. Start **Apache** and **MySQL** in the XAMPP control panel
3. Open `http://localhost/rekrea/install.php` — it creates the `REKREA` database, tables, sample data and an admin account
4. Log in as admin: `admin@rekrea.si` / `admin123`
5. Change the admin password and delete `install.php`

## 📁 Project structure

```
rekrea/
├── admin/          # admin panel (facilities, reservations, users)
├── config/         # database connection (PDO)
├── includes/       # header, navbar, footer, helper functions
├── css/ js/        # styles and client-side scripts
├── index.php       # home page
├── objekti.php     # facility list
├── objekt.php      # facility detail + booking
└── moje_rezervacije.php
```

## 👥 Team

Rezar · Jesenko · Kovač · **Žiga Plahuta**

## 🔭 Roadmap

- [ ] Calendar view of free slots
- [ ] E-mail confirmation of reservations
- [ ] Online payment
