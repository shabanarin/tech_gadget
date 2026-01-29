
# ** PRD – Tech Gadgets (E-Commerce Website)**

---

# **1. Project Overview**

“Tech Gadgets” is an e-commerce platform for tech gadgets. MVP validates product browsing, cart, wishlist, user accounts, checkout (mock), and admin management.


**Tech Stack

Frontend-

HTML
Tailwind CSS (CDN)
JavaScript (Vanilla)

Backend-

Python Flask

Database-

MongoDB Atlas (Product metadata, users, orders)

Media Storage-

Supabase Storage (Product images & banners)

Payment-

Mock Payment Gateway (no real payments)
---

# **2. Target Users**

### **Customers**

* Browse products
* Create account & login
* Add items to wishlist
* Add items to cart
* Checkout (mock payment)

### **Admin**

* Manage products
* Manage categories
* View orders
* Access via `/admin`

---

# **3. Features**

## **A. User Accounts (Customer Login System)**

### **User Registration**

* Name
* Email
* Password
* Verification not needed for MVP

### **User Login**

* Email + Password
* Flask session / JWT
* Session timeout

### **User Profile**

* View personal info
* View wishlist
* View past orders (mock orders)

### **Security**

* Password hashing (bcrypt)
* Email must be unique

---

## **B. Wishlist Feature**

### **Wishlist Page**

User must be logged in.

* Add product to wishlist
* Remove from wishlist
* Products saved in DB, not localStorage
* Show count on navbar (❤️ icon)

### **Wishlist Behaviour**

* Duplicate items prevented
* Wishlist persistent after logout
* “Move to Cart” button

---

# **4. Features (Full List)**

### **Customer-Facing**

* Home page
* Product catalogue
* Product details
* Cart
* Checkout (mock)
* Order confirmation
* **User account system (login, register, profile)**
* **Wishlist**

### **Admin Panel**

* Login
* Category CRUD
* Product CRUD
* Orders list

---

# **5. Updated Database Structure**

### **1. Users**

```
{
  _id,
  name,
  email,
  password_hash,
  created_at
}
```

### **2. Wishlist**

```
{
  _id,
  user_id,
  items: [ product_id ],
  updated_at
}
```

* Fast and simple structure
* Wishlist stored as an array of product IDs

### **3. Other Collections** *(same as previous)*

* Products
* Categories
* Orders
* Admins

---

# **6. Updated API Endpoints**

### **Public**

* GET `/api/products`
* GET `/api/products/<id>`
* GET `/api/categories`

---

### **User Authentication**

* POST `/api/auth/register`
* POST `/api/auth/login`
* GET `/api/auth/logout`

---

### **Wishlist**

* GET `/api/wishlist`
* POST `/api/wishlist/add`
* POST `/api/wishlist/remove`

---

### **Cart & Checkout**

* POST `/api/cart/checkout`

---

### **Admin**

* POST `/admin/login`
* CRUD `/admin/products`
* CRUD `/admin/categories`
* GET `/admin/orders`

---

# **7. Updated User Flows**

## **New: Account + Wishlist Flow**

### **1. Create Account**

1. User → Register
2. Enter name, email, password
3. Login automatically or manually

### **2. Wishlist**

1. User clicks ♥ on product page or product card
2. If logged out → redirect to Login
3. Wishlist page shows all saved items
4. User can remove items or move to cart

---

## **Complete Customer Flow**

1. Visit homepage
2. Browse products
3. Login/register
4. Add to wishlist or cart
5. Checkout
6. Order confirmation

---

## **Admin Flow**

Same as before

1. Login
2. Manage categories
3. Manage products
4. View orders

---



# ✅ **Project Folder Structure (Frontend HTML Files Only)**

```
/templates
    /customer
        home.html
        product_list.html
        product_details.html
        cart.html
        wishlist.html
        checkout.html
        order_confirmation.html
        login.html
        register.html
        profile.html

    /admin
        admin_login.html
        admin_dashboard.html
        admin_products.html
        admin_add_product.html
        admin_edit_product.html
        admin_categories.html
        admin_orders.html

    /components
        navbar.html
        footer.html
        product_card.html
        admin_sidebar.html
```

---

# =============================

# **📌 CUSTOMER HTML FILES**

# =============================

---

# **1. `home.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

Main landing page showing banners, categories, featured products.

### **Main Sections**

* Navbar (include file)
* Hero banner section
* Top categories grid
* Featured products (cards)
* Footer (include file)

### **Data Required**

* Categories list
* Sample featured products list

---

# **2. `product_list.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

Displays all products in a grid with category filter + search.

### **Sections**

* Navbar
* Search bar
* Category dropdown
* Product cards grid
* Pagination at bottom
* Footer

### **Data Required**

* All products
* Categories
* Pagination values

---

# **3. `product_details.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

Shows product picture, description, specs, add to cart, add to wishlist.

### **Sections**

* Product image
* Title & price
* Description
* Specs list
* Add to cart button
* Add to wishlist (♥)
* Related products

### **Data Required**

* Single product data
* Related products

---

# **4. `cart.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

Shows items added by user.

### **Sections**

* Cart items table
* qty + remove buttons
* Price breakdown
* Proceed to checkout button

### **Data Required**

* Cart items
* Total price

---

# **5. `wishlist.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

Displays saved ♥ wishlist items.

### **Sections**

* Wishlist product cards
* “Move to cart” button
* Remove from wishlist

### **Data Required**

* Wishlist items for logged-in user

---

# **6. `checkout.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

Collects shipping info + shows order summary.

### **Sections**

* Shipping form
* Order summary
* Mock payment button
* Total price

### **Data Required**

* Cart items
* User info (auto-fill optional)

---

# **7. `order_confirmation.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

Page shown after mock payment success.

### **Sections**

* Big success icon
* Order ID
* Order details
* Thank you message

### **Data Required**

* Order details
* Order ID

---

# **8. `login.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

Customer login page.

### **Sections**

* Email input
* Password input
* Login button
* Link to register

---

# **9. `register.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

New user signup page.

### **Sections**

* Name, email, password fields
* Register button
* Link to login

---

# **10. `profile.html`**

📁 **Folder:** `/templates/customer`

### **Purpose**

Display user info + wishlist + orders.

### **Sections**

* Profile info panel
* My wishlist quick link
* My orders table

### **Data Required**

* User profile info
* User orders list
* Wishlist count

---

# =============================

# **📌 ADMIN HTML FILES**

# =============================

---

# **1. `admin_login.html`**

📁 **Folder:** `/templates/admin`

### **Purpose**

Admin panel login.

### **Sections**

* Email / password
* Login button

---

# **2. `admin_dashboard.html`**

📁 **Folder:** `/templates/admin`

### **Purpose**

Admin overview panel.

### **Sections**

* Sidebar include
* Total categories
* Total products
* Total orders
* Charts (optional)

### **Data Required**

* Counts fetched via API

---

# **3. `admin_products.html`**

📁 **Folder:** `/templates/admin`

### **Purpose**

List of all products.

### **Sections**

* Sidebar
* Add Product button
* Product table (title, category, price, edit/delete)

### **Data Required**

* All products

---

# **4. `admin_add_product.html`**

📁 **Folder:** `/templates/admin`

### **Purpose**

Form to add new product.

### **Sections**

* Title, description
* Price
* Category dropdown
* Specs text input
* Upload product image
* Save button

### **Data Required**

* Categories list

---

# **5. `admin_edit_product.html`**

📁 **Folder:** `/templates/admin`

### **Purpose**

Same as add page, but pre-filled values.

### **Sections**

* Editable form
* Replace image option
* Update button

### **Data Required**

* Product details
* Categories list

---

# **6. `admin_categories.html`**

📁 **Folder:** `/templates/admin`

### **Purpose**

Manage categories.

### **Sections**

* Add category form
* Categories table (edit, delete)

### **Data Required**

* All categories

---

# **7. `admin_orders.html`**

📁 **Folder:** `/templates/admin`

### **Purpose**

View mock orders.

### **Sections**

* Orders table
* Order details (modal or separate page)

### **Data Required**

* All orders

---

# =============================

# **📌 SHARED COMPONENTS**

# =============================

These are reusable components included using:

```html
{% include 'components/navbar.html' %}
```

---

# **1. `navbar.html`**

📁 `/templates/components`

### **Contents**

* Logo
* Search box
* Wishlist icon (shows count)
* Cart icon
* Login/Profile dropdown

---

# **2. `footer.html`**

📁 `/templates/components`

### **Contents**

* Links
* Contact
* Copyright

---

# **3. `product_card.html`**

📁 `/templates/components`

### **Purpose**

Reused in:

* Home
* Product list
* Wishlist

### **Contents**

* Image
* Title
* Price
* Wishlist heart icon
* View details

---

# **4. `admin_sidebar.html`**

📁 `/templates/components`

### **Contents**

* Dashboard
* Products
* Categories
* Orders
* Logout

---

# =============================

# **🎉 Final Summary**

# =============================

Your project will contain:

✔ 10 Customer pages
✔ 7 Admin pages
✔ 4 Reusable components

