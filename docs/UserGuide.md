# ClothingStore — User Guide

Default accounts (seeded automatically on first run):

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@clothingstore.com` | `Admin@123` |
| Customer | `customer@clothingstore.com` | `Customer@123` |

---

## Part A — Administrator Guide

### A1. Login
1. Open the site and click **Login** in the navbar.
2. Enter `admin@clothingstore.com` / `Admin@123` and submit.
3. You land on the **Admin Dashboard** (`/Admin/AdminDashboard`). The navbar now shows the admin menu.
   Wrong credentials show *"Invalid login attempt"*; 5 consecutive failures lock the account for 5 minutes.

### A2. Manage categories
1. **Admin → Categories**. The list shows name, image thumbnail, product count and status.
2. Filter with the **Status** dropdown (All / Active / Inactive) and press **Filter**.
3. **Create:** click **New Category** → enter Name (required, unique, 2–50 chars) and Description →
   optionally choose an image (`.jpg/.jpeg/.png/.webp`, max 2 MB) → **Save**.
4. **Details:** click the row's **Details** to see the category and its products.
5. **Edit:** change fields; uploading a new image replaces the old one and deletes the old file from disk.
6. **Activate/Deactivate:** use the toggle button — inactive categories are hidden from the storefront.
7. **Delete:** click **Delete** → confirm. A category that still has products cannot be deleted
   (foreign key is `Restrict`); deactivate it instead.

### A3. Manage products
1. **Admin → Products**. Filter by name, category, price range or availability.
2. **Create:** **New Product** → Name, Description, Price (> 0), Category (dropdown from `ViewBag.Categories`),
   Active checkbox, image upload → **Save**.
3. **Details:** shows the product, its category and all its variants with stock.
4. **Edit:** update any field; upload a new image to replace it (old file deleted after a successful save).
5. **Delete:** confirm on the delete page. The product's variants are removed by cascade and the image
   file is deleted from `wwwroot/uploads/products`.
6. A product cannot be sold until it has at least one active variant with stock.

### A4. Manage product variants
1. **Admin → Product Variants**, or open a product's **Details** → **Add Variant**.
2. **Create:** pick the Product, then enter Size (e.g. `M`, `42`, `8Y`), Color, Stock Quantity (≥ 0),
   SKU (unique) and Additional Price (surcharge added to the base price) → **Save**.
3. Duplicate `Product + Size + Color` combinations are rejected by a unique index.
4. **Edit** to restock or correct a value; **Deactivate** to hide a combination without deleting history.
5. **Delete** removes the variant — allowed only when it is not referenced by an existing order.

### A5. Manage suppliers
1. **Admin → Suppliers**. Filter by name or active status.
2. **Create:** Name (required), Contact Person, Email (validated), Phone (validated), Address, Active.
3. **Details** lists every product supplied by that supplier with supply price and quantity.
4. **Edit** / **Delete** as usual; deactivate instead of deleting to keep purchase history readable.

### A6. Manage product-suppliers (many-to-many)
1. **Admin → Product Suppliers**. The grid shows Product, Supplier, Supply Price, Supplied Quantity.
2. **Create:** choose a Product and a Supplier from the dropdowns, enter Supply Price (> 0) and
   Supplied Quantity (≥ 0) → **Save**.
3. The same Product + Supplier pair cannot be added twice; you get a validation message instead.
4. Use this screen to record that one garment is sourced from two suppliers at different prices.
5. **Edit** to renegotiate a price, **Delete** to end the sourcing relationship.

### A7. Manage orders
1. **Admin → Orders**. Filter by Status, Date From / Date To, or Customer name/email.
2. **Details** shows the customer info, shipping address, every order line
   (product, size, color, SKU, unit price, quantity, subtotal) and the total.
3. **Edit status:** pick the new value from the dropdown
   (Pending → Confirmed → Processing → Shipped → Delivered, or Cancelled) → **Update**.
   The customer immediately sees the new badge in *My Orders*.
4. **Delete** is available only for `Cancelled` orders, to keep sales history intact.

### A8. Manage customers
1. **Admin → Customers** lists everyone in the `Customer` role with full name, email, phone,
   order count and total spent (a projected query, no full entity loading).
2. **Details** shows that customer's order history. Passwords are never displayed —
   only Identity hashes exist in the database.

### A9. View reports
1. **Admin → Reports**.
2. Summary cards: Total Customers, Products, Categories, Suppliers, Orders, Revenue,
   Average Order Value, Pending / Delivered / Cancelled orders.
3. **Low-stock products** table: every variant with stock ≤ 5, so you know what to reorder.
4. **Best sellers**: top 10 products by quantity sold, with revenue.
5. **Sales by date**: orders and revenue per day, newest first.
6. **Sales by category**: quantity and revenue grouped by category.
7. The **Dashboard** (`/Admin/AdminDashboard`) shows the same cards plus recent orders and low stock.

---

## Part B — Customer Guide

### B1. Register
1. Click **Register**.
2. Enter Full Name, Email, Phone Number, Password and Confirm Password.
   The password needs at least 6 characters with an uppercase letter, a lowercase letter,
   a digit and a symbol (e.g. `Sara@2024`).
3. **Register** → you are assigned the `Customer` role, an empty cart is created for you,
   and you are signed in automatically.

### B2. Login
1. Click **Login**, enter your email and password, optionally tick **Remember me**.
2. You land on **My Dashboard**: welcome message, cart item count, total orders and recent orders
   with their current statuses.

### B3. Browse products
1. **Products** in the navbar opens the catalog grid (image, name, category, price, stock badge).
2. **Categories** shows the five department cards — click one to see only its products.
3. The home page shows a hero section, category cards and featured products.

### B4. Search
1. Type part of a product name in the **Search** box on the catalog page → **Apply**.
2. The search is a database-level `Where(p => p.Name.Contains(...))`, so results are exact and fast.

### B5. Filter
1. Use the filter bar: **Category**, **Size**, **Color**, **Min Price**, **Max Price**,
   **In stock only**.
2. Combine as many filters as you like and click **Apply**; **Reset** clears them.
3. Your filter choices are preserved when you move between pages of results.

### B6. View a product
Click a product card to open its details page, which shows the image, name, description, price,
category, the list of available sizes and colors, the stock and SKU of the chosen combination,
and a quantity selector.

### B7. Select size and color
1. Pick a **Size**, then a **Color**. Combinations that are inactive or out of stock are disabled,
   so an unavailable variant cannot be chosen.
2. The SKU and remaining stock update for the selected combination.

### B8. Add to cart
1. Set the **Quantity** (at least 1, no more than the remaining stock).
2. Click **Add to Cart**. If you are not signed in, you are sent to Login and returned afterwards.
3. The server re-reads the price from the database — any price shown or posted by the browser is ignored.
4. The navbar cart badge increases; a green alert confirms the addition.
   Adding the same size/color again increases the existing line instead of duplicating it.

### B9. Update the cart
1. **Cart** in the navbar lists every line: image, product, size, color, SKU, unit price, quantity, subtotal.
2. Change a quantity and click **Update** — requesting more than the stock is rejected with a message.
3. **Remove** deletes a single line; **Clear Cart** empties the whole cart after confirmation.
4. The cart total is always recalculated on the server.

### B10. Checkout
1. Click **Proceed to Checkout**.
2. Fill in **Full Name**, **Phone**, **City** and **Shipping Address** (all required and validated
   both in the browser and on the server) and review the order summary.
3. Click **Place Order**. The system re-checks the stock of every line, recomputes each subtotal and
   the total, creates the order and its items, reduces the stock of each variant and empties your cart —
   all inside one database transaction, so nothing is half-saved.
4. You are taken to a confirmation page with your order number and total.

### B11. View an order
1. **My Orders** lists your orders with date, item count, total and status badge.
2. **Details** shows the shipping information and every line with its unit price and subtotal.
3. You can only open your own orders — asking for another customer's order id returns *Not Found*.

### B12. Track order status
Watch the badge on **My Orders**:

| Status | Meaning |
|--------|---------|
| **Pending** | order received, awaiting review |
| **Confirmed** | order accepted by the store |
| **Processing** | items being picked and packed |
| **Shipped** | handed to the courier |
| **Delivered** | received by you |
| **Cancelled** | order cancelled; it does not count towards revenue |

### B13. Profile and logout
- **Profile** shows your full name, email and phone plus your totals (orders, cart items).
- **Logout** ends the session (submitted as a POST with an anti-forgery token) and returns you to the home page.

---

## Navigation reference

| Signed out | Customer | Admin |
|-----------|----------|-------|
| Home, Products, Categories, Login, Register | Home, Products, Categories, Cart *(badge)*, My Orders, Profile, Logout | Dashboard, Categories, Products, Product Variants, Suppliers, Product Suppliers, Orders, Customers, Reports, Logout |

Trying to reach an admin URL as a customer (or a customer URL while signed out) is blocked by
`[Authorize]` / `[Authorize(Roles = "...")]` at the controller, not merely by a hidden link.