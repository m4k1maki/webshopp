# 👗 Fashion Shop Management Website – ASP.NET Core MVC

## 1. Introduction
This project is a **Fashion Shop Management Website** built with **ASP.NET Core MVC** and **SQL Server**, aimed at helping fashion stores digitize and streamline their operations.  
The system supports:
- Centralized management of products, stock, orders, and customers.
- Promotions, vouchers, and loyalty points.
- An intuitive shopping interface for customers with cart, checkout, and order tracking.
- Clear admin and staff access control.

**Architecture**: ASP.NET Core MVC (Model–View–Controller)  
**Database**: Microsoft SQL Server (with Entity Framework Core ORM)

---

## 2. Features

### **Admin Panel**
- **Dashboard**: Sales statistics, pending orders, inventory overview.
- **Order Management**: CRUD orders, update delivery status.
- **Product Management**: CRUD products (name, price, image, description, color, size, stock, etc.).
- **Category & Supplier Management**.
- **Voucher & Promotion Management**:
  - Create and manage vouchers with conditions.
  - CRUD promotions and assign products to promotions.
  - Track promotion usage.
- **Color & Size Management** for product variants.
- **Content Management**: Pages (About, Warranty Policy), Blog posts.
- **User Management**: CRUD staff accounts, roles, and permissions.
- **Customer Management**: CRUD customer profiles, purchase history, loyalty points.

### **User (Customer) Site**
- **Registration / Login**.
- **Homepage**: Banners, categories, promotions, featured products, blog posts.
- **Product Listing**:
  - Filter by category, supplier, price range, promotion, featured.
  - Sort by price or popularity.
- **Product Details**: Description, price, available colors & sizes.
- **Shopping Cart & Checkout**:
  - Voucher application.
  - COD payment method.
- **Loyalty Points**: Daily check-in for points, redeem gifts.

---

## 3. Technology Stack
- **Backend**: ASP.NET Core MVC (.NET 6.0), C#
- **Frontend**: HTML, CSS, JavaScript, Razor Pages
- **Database**: Microsoft SQL Server
- **ORM**: Entity Framework Core
- **Tools**: Visual Studio 2022, SSMS
- **Web Server**: Kestrel (development), IIS (deployment)

---

## 4. Database Structure
Key tables:
- `Accounts`, `Roles`, `PhanQuyenAccount`
- `Products`, `ProductDetails`, `Categories`, `Suppliers`
- `Orders`, `OrderDetails`, `TransactStatus`
- `Promotions`, `PromotionProducts`, `Vouchers`, `UserPromotions`
- `Customers`, `CheckInHistory`, `RewardHistory`
- `Colors`, `Sizes`
- `Pages`, `TinTucs` (News/Blog)

---

## 5. Results & Evaluation
✅ Completed all core features: product, order, customer, promotions, and reporting management.  
✅ Friendly and responsive UI for both admin and customers.  
✅ Applied MVC pattern for maintainability and scalability.  
✅ Successfully integrated Entity Framework Core, Razor Views, and SQL Server.

---

## 6. Future Improvements
- Integrate **online payment gateways** (VNPAY, MoMo).
- Add **chatbot** for customer support.
- Optimize **mobile UI/UX**.
- Develop a **mobile app** for shopping anywhere.
- Apply **AI-driven sales analysis** for product recommendations and business strategy optimization.

---
