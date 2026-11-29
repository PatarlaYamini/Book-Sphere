## Application Screenshot

![Book Sphere Homepage](booksphere_homepage.png)
# 📚 Book Sphere – Book Store Management System

Book Sphere is a web-based Book Store Management System developed using Python Flask. It helps automate bookstore operations, including book inventory management, customer orders, billing, stock monitoring, and sales reporting.

## 🚀 Features

- **Book Management:** Add, update, delete, and manage books.
- **Book Catalog:** Browse books, search by title, and filter by category.
- **User Authentication:** User registration and login functionality.
- **Shopping Cart:** Add books, update quantities, and manage cart items.
- **Order Management:** Place orders and view customer order history.
- **Point of Sale (POS):** Manage counter billing and sales.
- **Inventory Management:** Monitor stock levels and update quantities.
- **Low Stock Monitoring:** Track books that need replenishment.
- **Book Returns:** Process returns and update inventory.
- **Sales Reports:** View sales and revenue reports.
- **Role-Based Access:** Separate functionality for administrators, managers, staff, and customers.
- **Wishlist:** Save books for future reference.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework |
| SQLite | Database |
| MySQL | Optional database schema |
| HTML5 | Web page structure |
| CSS3 | Styling |
| Bootstrap 5 | Responsive user interface |
| SQLAlchemy | Database management |
| Flask-Login | User authentication |
| Flask-WTF | Form handling |

## 📂 Project Structure

```text
Book-Sphere/
│
├── app.py
├── config.py
├── forms.py
├── requirements.txt
├── schema_mysql.sql
├── README.md
│
├── static/
│   ├── style.css
│   └── default_cover.svg
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── book_detail.html
│   ├── book_form.html
│   ├── cart.html
│   ├── admin.html
│   ├── pos.html
│   ├── reports.html
│   ├── stock.html
│   ├── returns.html
│   └── ...
│
└── test_system.py
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/PatarlaYamini/Book-Sphere.git
```

### 2. Navigate to the Project Folder

```bash
cd Book-Sphere
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

Visit:

```text
http://127.0.0.1:5000/
```

## 🗄️ Database

The application uses SQLite as its default database.

An optional MySQL schema is also provided in `schema_mysql.sql`.

## 🧪 Testing

The project includes test files for checking application functionality.

To run the system test file:

```bash
python test_system.py
```

## 🎯 Project Objective

The main objective of Book Sphere is to simplify bookstore operations by providing a centralized platform for managing books, customers, inventory, billing, and sales information.

## 👩‍💻 Developer

**Patarla Yamini**

GitHub: [PatarlaYamini](https://github.com/PatarlaYamini)

Project Repository: [Book Sphere](https://github.com/PatarlaYamini/Book-Sphere)

---

⭐ If you find this project useful, consider giving the repository a star!
