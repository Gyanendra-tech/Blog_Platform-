
# Blog Platform

Welcome to Blog Platform, a lightweight web application for sharing and managing articles. This project is designed for easy setup and customization, using PHP and MySQL for the backend, and modern web technologies for the frontend.

![Blog Platform Screenshot](./assets/images/simple-blog-platform.png)

## Features

- Create, edit, and delete blog posts
- Responsive design with Bootstrap
- AJAX-powered interactions for a smooth user experience
- Simple database structure for easy management

## Getting Started

Follow these steps to launch Blog Platform locally:

### 1. Download the Source Code

Clone this repository and navigate to the project folder:

```sh
git clone https://github.com/Gyanendra-tech/Blog_Platform-.git
cd Blog_Platform-
```

### 2. Database Setup

Create a new MySQL database (e.g., `blog_db`).
Import the schema from `db/database.sql`:

```sh
mysql -u <your_mysql_user> -p blog_db < db/database.sql
```

### 3. Configuration

Copy the sample configuration file and update your database credentials:

```sh
copy include\config.sample.php include\config.php
```

Edit `include/config.php` to match your MySQL settings.

### 4. Launch the Application

You can use PHP's built-in server for local development:

```sh
php -S localhost:8000
```

Open your browser and go to [http://localhost:8000](http://localhost:8000).

## Project Layout

```
Blog_Platform-/
│
├── index.html
├── db/
│   └── database.sql
├── include/
│   ├── config.sample.php
│   └── db.php
├── src/
│   ├── get-posts.php
│   └── post-handler.php
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
└── README.md
```

## Technologies Used

- PHP
- MySQL
- Bootstrap
- jQuery
- AJAX
- CSS

---

Feel free to customize and extend this platform for your own needs!