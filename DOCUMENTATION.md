# ClothingStore — Project Documentation

> **Scope note (please read first):** This documentation package describes the complete design and
> implementation specification of the **ClothingStore** ASP.NET Core MVC project, including the exact
> 10 domain models, EF Core relationship configuration, controller/view responsibilities, and the
> full setup/migration procedure. The C# solution itself must be created and compiled on your own
> machine using Visual Studio 2022 / .NET 9 SDK, following `docs/SetupGuide.md`. The reference code
> for every entity and for `ApplicationDbContext` is provided verbatim in `docs/DatabaseDesign.md`
> so no design decision is left to guesswork.

---

## 1. Project Overview

ClothingStore is an online clothing store (B2C e-commerce) web application built with ASP.NET Core
MVC and Entity Framework Core over SQL Server. It offers a public product catalog, a
database-backed shopping cart, a server-side priced checkout, order tracking with statuses, and a
full administration area covering catalog management, supplier tracking and reporting.

Two actor types exist:

| Actor | Capabilities |
|-------|--------------|
| **Admin** | Manage categories, products, product variants, suppliers, product-supplier records, orders and order statuses, view customers, view reports and dashboard |
| **Customer** | Register/login, browse & search & filter the catalog, view product details, pick size/color/quantity, manage cart, checkout, view own orders and statuses, view own profile |

## 2. Objectives

1. Demonstrate a complete ASP.NET Core MVC application with the Model–View–Controller separation.
2. Demonstrate Entity Framework Core code-first modelling with **exactly 10 domain models**.
3. Demonstrate all three relationship cardinalities: **1:1**, **1:N**, **M:N** (through a payload join entity).
4. Demonstrate ASP.NET Core Identity with roles, hashed passwords, authentication and authorization.
5. Demonstrate full CRUD, including complete image CRUD on the file system.
6. Demonstrate LINQ **row-level filtering** (`Where`), **column-level projection** (`Select`) and
   **eager loading** (`Include` / `ThenInclude`).
7. Demonstrate Data Annotations, Tag Helpers, ViewBag/ViewData and Partial Views.
8. Deliver a responsive Bootstrap 5 UI with an admin dashboard and reporting section.

## 3. Problem Domain

A clothing retailer sells goods in five departments: **Men, Women, Kids, Shoes, Accessories**.
A single garment (e.g. "Classic Oxford Shirt") is sold in several *size + color* combinations, each
with its own stock level, SKU and optional price surcharge. Stock must be tracked at the
combination level, never at the garment level. Goods are purchased from multiple suppliers, and the
same garment may be sourced from more than one supplier at different supply prices — a genuine
many-to-many relationship carrying data.

## 4. Technologies

| Layer | Technology |
|-------|-----------|
| Runtime | .NET 9 |
| Language | C# 13 |
| Web framework | ASP.NET Core MVC (Razor Views) |
| ORM | Entity Framework Core 9 (`Microsoft.EntityFrameworkCore.SqlServer`, `.Tools`) |
| Database | SQL Server (LocalDB / SQL Server Express / full instance) |
| Auth | ASP.NET Core Identity (`Microsoft.AspNetCore.Identity.EntityFrameworkCore`) |
| UI | Bootstrap 5, HTML5, CSS3, jQuery Validation (unobtrusive) |

No React / Angular / Vue / Blazor / Node front-end / MongoDB / MySQL / PHP is used.

## 5. Architecture

```
ClothingStore/
├─ Controllers/
│  ├─ HomeController.cs            (hero page, featured products, category cards)
│  ├─ AccountController.cs         (Register / Login / Logout / Profile)
│  ├─ ProductsController.cs        (public catalog: Index with filters, Details)
│  ├─ CartController.cs            (Index, Add, Update, Remove, Clear)
│  ├─ CheckoutController.cs        (Index GET, PlaceOrder POST, Confirmation)
│  ├─ OrdersController.cs          (customer: MyOrders, Details — ownership checked)
│  ├─ DashboardController.cs       (Customer dashboard)
│  └─ Admin/
│     ├─ AdminDashboardController.cs
│     ├─ CategoriesController.cs
│     ├─ AdminProductsController.cs
│     ├─ ProductVariantsController.cs
│     ├─ SuppliersController.cs
│     ├─ ProductSuppliersController.cs
│     ├─ AdminOrdersController.cs
│     ├─ CustomersController.cs
│     └─ ReportsController.cs
├─ Data/
│  ├─ ApplicationDbContext.cs
│  └─ DbInitializer.cs             (roles, users, categories, products, variants, suppliers)
├─ Models/                         (the 10 domain entities only)
├─ ViewModels/                     (NOT database entities)
├─ Services/
│  ├─ IFileService.cs / FileService.cs      (secure image upload / replace / delete)
│  ├─ ICartService.cs / CartService.cs      (cart resolution, stock validation, totals)
│  └─ IOrderService.cs / OrderService.cs    (transactional checkout)
├─ Views/                          (Razor views + Shared partials)
├─ wwwroot/
│  ├─ css/site.css
│  └─ uploads/{products,categories}
├─ Migrations/
├─ appsettings.json
└─ Program.cs
```

Controllers stay thin: they validate `ModelState`, call a service or the `DbContext` with an async
LINQ query, and hand a ViewModel to the view. Business rules with more than one step (stock
validation, price calculation, transactional order creation, file replacement) live in `Services/`.

## 6. Database Design

Complete table-by-table schema, keys, indexes, delete behaviours, decimal precision and the full
`OnModelCreating` configuration are in **`docs/DatabaseDesign.md`**.
Summary of the 10 tables plus the Identity tables:

| Table | PK | Foreign keys | Notes |
|-------|----|--------------|-------|
| `AspNetUsers` (ApplicationUser) | `Id` (string) | — | extends `IdentityUser`, adds `FullName` |
| `Categories` | `Id` (int) | — | unique index on `Name` |
| `Products` | `Id` (int) | `CategoryId` → Categories | `Price decimal(18,2)` |
| `ProductVariants` | `Id` (int) | `ProductId` → Products | unique index on `SKU` |
| `Carts` | `Id` (int) | `ApplicationUserId` → AspNetUsers **(unique ⇒ 1:1)** | |
| `CartItems` | `Id` (int) | `CartId` → Carts, `ProductVariantId` → ProductVariants | unique `(CartId, ProductVariantId)` |
| `Orders` | `Id` (int) | `ApplicationUserId` → AspNetUsers | `TotalAmount decimal(18,2)` |
| `OrderItems` | `Id` (int) | `OrderId` → Orders, `ProductVariantId` → ProductVariants | `Subtotal` persisted |
| `Suppliers` | `Id` (int) | — | |
| `ProductSuppliers` | `Id` (int) | `ProductId` → Products, `SupplierId` → Suppliers | unique `(ProductId, SupplierId)` ⇒ M:N payload |

Identity's `AspNetRoles`, `AspNetUserRoles`, `AspNetUserClaims`, `AspNetRoleClaims`,
`AspNetUserLogins`, `AspNetUserTokens` are framework tables and are **not** counted as domain models.

## 7. Exactly 10 Domain Models

1. `ApplicationUser`
2. `Category`
3. `Product`
4. `ProductVariant`
5. `Cart`
6. `CartItem`
7. `Order`
8. `OrderItem`
9. `Supplier`
10. `ProductSupplier`

There is no 11th entity and no `DbSet<>` other than these ten (`ApplicationUser` is exposed through
`IdentityDbContext<ApplicationUser>.Users`). Order status is stored as a `string` on `Order` and the
allowed values live in a **static constants class** `OrderStatuses` — a helper, not an entity, with no
`DbSet` and no table. All ViewModels live under `ViewModels/` and are never registered with EF Core.

**Forbidden models deliberately omitted:** `Address` (kept inside `Order`), `Payment`, `Review`,
`Wishlist`, `Brand`, `ShippingMethod`.

## 8. Relationships

### One-to-One — `ApplicationUser` ↔ `Cart`
Each customer owns at most one cart. Configured with
`HasOne(c => c.ApplicationUser).WithOne(u => u.Cart).HasForeignKey<Cart>(c => c.ApplicationUserId)`,
which makes `Carts.ApplicationUserId` a **unique** FK — a true 1:1 at database level.
Delete behaviour: `Cascade` (deleting the user removes the cart).

### One-to-Many
| Principal | Dependent | FK | OnDelete |
|-----------|-----------|----|----------|
| `Category` | `Product` | `Products.CategoryId` | `Restrict` (cannot delete a category that still has products) |
| `Product` | `ProductVariant` | `ProductVariants.ProductId` | `Cascade` |
| `Cart` | `CartItem` | `CartItems.CartId` | `Cascade` |
| `ApplicationUser` | `Order` | `Orders.ApplicationUserId` | `Restrict` (order history is preserved) |
| `Order` | `OrderItem` | `OrderItems.OrderId` | `Cascade` |
| `ProductVariant` | `CartItem` | `CartItems.ProductVariantId` | `Cascade` |
| `ProductVariant` | `OrderItem` | `OrderItems.ProductVariantId` | `Restrict` (historic orders must stay intact) |

### Many-to-Many — `Product` ↔ `Supplier` through `ProductSupplier`
`ProductSupplier` is an explicit join entity carrying payload columns `SupplyPrice` and
`SuppliedQuantity`, with its own surrogate key and a unique composite index on
`(ProductId, SupplierId)` so the same pair cannot be registered twice. Both sides are configured
with `HasMany(...).WithOne(...).HasForeignKey(...)`. It is a real M:N relationship — the join table
is created, queried and maintained through full CRUD screens.

## 9. Identity

- `ApplicationUser : IdentityUser` adds `FullName`; `Email`, `PhoneNumber`, `UserName` come from Identity.
- `ApplicationDbContext : IdentityDbContext<ApplicationUser>`.
- Registered with `AddIdentity<ApplicationUser, IdentityRole>()` + `.AddEntityFrameworkStores<ApplicationDbContext>()` + `.AddDefaultTokenProviders()`.
- Password policy: minimum length 6, requires digit, lowercase, uppercase, non-alphanumeric.
- Lockout: 5 failed attempts → 5 minutes.
- Passwords are stored **only** as Identity PBKDF2 hashes in `AspNetUsers.PasswordHash`; no plain-text password is ever persisted or logged.
- Register → `UserManager.CreateAsync` → `AddToRoleAsync("Customer")` → a `Cart` row is created for the new user → `SignInAsync`.
- Login → `SignInManager.PasswordSignInAsync`. Logout → `SignOutAsync` on a `[HttpPost][ValidateAntiForgeryToken]` action.

## 10. Authorization

- `[Authorize]` on `CartController`, `CheckoutController`, `OrdersController`, `AccountController.Profile`.
- `[Authorize(Roles = "Admin")]` on every controller in `Controllers/Admin/`.
- `[Authorize(Roles = "Customer")]` on the customer dashboard, cart and checkout actions.
- Authorization is enforced at controller/action level, never by hiding links only. Navigation links are additionally hidden via `User.IsInRole(...)` purely for UX.
- **Ownership validation:** `OrdersController.Details` loads the order with
  `.Where(o => o.Id == id && o.ApplicationUserId == currentUserId)` and returns `NotFound()` otherwise,
  so a customer can never read another customer's order by guessing an id.

## 11. CRUD

| Entity | Index | Details | Create | Edit | Delete | Extra |
|--------|:-----:|:-------:|:------:|:----:|:------:|-------|
| Category | ✔ | ✔ | ✔ | ✔ | ✔ | Activate/Deactivate toggle |
| Product | ✔ | ✔ | ✔ | ✔ | ✔ | image CRUD, activate/deactivate |
| ProductVariant | ✔ | ✔ | ✔ | ✔ | ✔ | stock edit |
| Supplier | ✔ | ✔ | ✔ | ✔ | ✔ | activate/deactivate |
| ProductSupplier | ✔ | ✔ | ✔ | ✔ | ✔ | duplicate-pair guard |
| Order (admin) | ✔ | ✔ | — | ✔ status | ✔ (Cancelled only) | status workflow |
| Cart | View | — | Add | Update | Remove / Clear | stock-checked |

All mutating actions are `[HttpPost]` + `[ValidateAntiForgeryToken]`, and all delete actions use a
GET confirmation view followed by a POST `DeleteConfirmed`.

## 12. Image Handling

`FileService` implements `SaveAsync`, `ReplaceAsync` and `Delete` against
`wwwroot/uploads/products` and `wwwroot/uploads/categories`.

- **Extension whitelist:** `.jpg`, `.jpeg`, `.png`, `.webp` (compared case-insensitively).
- **MIME whitelist:** `image/jpeg`, `image/png`, `image/webp` (from `IFormFile.ContentType`).
- **Size limit:** 2 MB, rejected with a `ModelState` error.
- **Unique, safe filename:** `Guid.NewGuid().ToString("N") + extension` — the client filename is
  never used, so path traversal (`../`), spaces and unicode tricks are impossible.
- **Update:** the new file is written first; only after `SaveChangesAsync` succeeds is the old file deleted.
- **Delete:** deleting a product/category deletes its physical file, so no orphaned files remain.
- **Read:** views render `<img src="@Model.ImageUrl">` with a Bootstrap `card-img-top` /
  `img-thumbnail` class for thumbnails, and fall back to a placeholder when `ImageUrl` is null.

## 13. Shopping Cart

Real, database-backed (`Carts` + `CartItems`), not session-based.

Flow: login → browse → open product → choose size → choose color → quantity → **Add to cart** →
view cart → change quantity → remove item → checkout.

Server-side rules:
- The cart is resolved from `User` identity, never from a client-supplied cart id.
- `Add` re-reads the `ProductVariant` from the database and uses **its** `Product.Price + AdditionalPrice`
  as `UnitPrice`. Any price posted by the browser is ignored.
- Quantity is validated as `>= 1` and `<= variant.StockQuantity` (including quantity already in the cart).
- Inactive products/variants cannot be added.
- Adding an existing variant increments the quantity instead of creating a duplicate row.
- Subtotal per line = `Quantity * UnitPrice`; cart total = `Sum(subtotals)` — both computed on the server.

## 14. Checkout

`GET /Checkout` shows a form pre-filled from the user profile: **Full name, Phone, City, Shipping address**,
plus a read-only order summary. Validation uses `CheckoutViewModel` Data Annotations.

`POST /Checkout/PlaceOrder`:
1. Reload the cart with `Include(...).ThenInclude(...)` — never trust posted lines.
2. Reject an empty cart.
3. Re-validate stock for every line (a second check after "add to cart").
4. Recompute `UnitPrice`, `Subtotal` and `TotalAmount` from database values.
5. Create `Order` + `OrderItems`, decrement `ProductVariant.StockQuantity`, delete the `CartItems`.
6. Commit — all inside one `IDbContextTransaction`; any failure rolls the whole operation back.
7. Redirect to `Confirmation` with the new order id.

## 15. Order Processing

`Order.Status` is a string constrained to the values in `OrderStatuses`:
`Pending`, `Confirmed`, `Processing`, `Shipped`, `Delivered`, `Cancelled`.
New orders start at `Pending`. Admin changes the status from a dropdown fed by
`ViewBag.StatusOptions`; the posted value is validated against the whitelist before saving.
Customers see the status as a coloured Bootstrap badge in *My Orders* and in the order details page,
and can only ever see their own orders.

## 16. Supplier Management

`SuppliersController` gives full CRUD plus an active/inactive flag and name/status filtering.
`ProductSuppliersController` manages the M:N link: choosing a product and a supplier from
ViewBag-driven dropdowns, entering `SupplyPrice` and `SuppliedQuantity`, and blocking duplicate
pairs. Its `Index` uses `.Include(ps => ps.Product).Include(ps => ps.Supplier)` and a projection so
one query renders the whole grid.

## 17. Filtering (row level, `Where`)

Every filter is applied to the `IQueryable` **before** enumeration, so it becomes part of the SQL:

```csharp
var query = _context.Products.AsNoTracking().AsQueryable();

if (!string.IsNullOrWhiteSpace(name))
    query = query.Where(p => p.Name.Contains(name));
if (categoryId.HasValue)
    query = query.Where(p => p.CategoryId == categoryId.Value);
if (!string.IsNullOrWhiteSpace(size))
    query = query.Where(p => p.ProductVariants.Any(v => v.Size == size && v.IsActive));
if (!string.IsNullOrWhiteSpace(color))
    query = query.Where(p => p.ProductVariants.Any(v => v.Color == color && v.IsActive));
if (minPrice.HasValue) query = query.Where(p => p.Price >= minPrice.Value);
if (maxPrice.HasValue) query = query.Where(p => p.Price <= maxPrice.Value);
if (inStockOnly) query = query.Where(p => p.ProductVariants.Any(v => v.StockQuantity > 0));
```

- **Orders:** status, date-from/date-to (`o.OrderDate >= from`), customer name/email.
- **Suppliers:** name, active status.
- **Categories:** active/inactive.

Pagination (`Skip`/`Take` with `CountAsync`) is applied after filtering.

## 18. Column Projection (`Select`)

Listing pages never materialise whole entities. Example — product catalog:

```csharp
var items = await query
    .OrderByDescending(p => p.CreatedAt)
    .Skip((page - 1) * pageSize).Take(pageSize)
    .Select(p => new ProductListItemViewModel
    {
        Id = p.Id,
        Name = p.Name,
        Price = p.Price,
        ImageUrl = p.ImageUrl,
        CategoryName = p.Category!.Name,
        IsActive = p.IsActive,
        TotalStock = p.ProductVariants.Sum(v => v.StockQuantity)
    })
    .ToListAsync();
```

The generated SQL selects only those columns. The same technique is used for order lists,
supplier lists, customer lists and every report aggregate.

## 19. Eager Loading (`Include` / `ThenInclude`)

```csharp
// Product details
await _context.Products
    .Include(p => p.Category)
    .Include(p => p.ProductVariants)
    .FirstOrDefaultAsync(p => p.Id == id);

// Cart
await _context.Carts
    .Include(c => c.CartItems).ThenInclude(ci => ci.ProductVariant).ThenInclude(pv => pv.Product)
    .FirstOrDefaultAsync(c => c.ApplicationUserId == userId);

// Order
await _context.Orders
    .Include(o => o.OrderItems).ThenInclude(oi => oi.ProductVariant).ThenInclude(pv => pv.Product)
    .FirstOrDefaultAsync(o => o.Id == id && o.ApplicationUserId == userId);

// ProductSupplier
await _context.ProductSuppliers
    .Include(ps => ps.Product).Include(ps => ps.Supplier)
    .AsNoTracking().ToListAsync();
```

Because related data is loaded in the same round trip, no N+1 pattern occurs; loops in views
iterate already-materialised collections only.

## 20. ViewBag / ViewData

| Where | Key | Purpose |
|-------|-----|---------|
| Product Create/Edit | `ViewBag.Categories` | `SelectList` for the category dropdown |
| Catalog Index | `ViewBag.Sizes`, `ViewBag.Colors` | distinct values pulled from `ProductVariants` for the filter bar |
| Catalog Index | `ViewData["CurrentFilter"]`, `ViewBag.TotalPages` | keep filter state across pagination links |
| Admin Orders | `ViewBag.StatusOptions` | order-status dropdown |
| ProductSupplier Create/Edit | `ViewBag.Products`, `ViewBag.Suppliers` | dropdowns |
| Layout | `ViewData["Title"]` | page title |
| Dashboards | `ViewBag.CartItemCount` | navbar cart badge |

## 21. Partial Views

| Partial | Used by |
|---------|---------|
| `_Navbar.cshtml` | `_Layout` — role-aware navigation + cart badge |
| `_Footer.cshtml` | `_Layout` |
| `_Alerts.cshtml` | `_Layout` — renders `TempData["Success"]` / `TempData["Error"]` as Bootstrap alerts |
| `_ValidationScriptsPartial.cshtml` | every form view (client-side validation) |
| `_ProductCard.cshtml` | home page, catalog grid, "best sellers" report |
| `_DashboardCards.cshtml` | admin dashboard and reports overview |
| `_Pagination.cshtml` | catalog, admin lists |

## 22. Reporting

`ReportsController` (Admin only) produces, with pure LINQ aggregates:

| Metric | LINQ |
|--------|------|
| Total customers | `_userManager.GetUsersInRoleAsync("Customer")` → `Count` |
| Total products / categories / suppliers / orders | `CountAsync()` |
| Total revenue | `Where(o => o.Status != Cancelled).SumAsync(o => o.TotalAmount)` |
| Average order value | `AverageAsync(o => o.TotalAmount)` |
| Pending / Delivered / Cancelled orders | `CountAsync(o => o.Status == ...)` |
| Low-stock products | `ProductVariants.Where(v => v.StockQuantity <= 5)` projected with product name, size, color |
| Best sellers | `OrderItems.GroupBy(oi => oi.ProductVariant.Product.Name).Select(g => new { g.Key, Qty = g.Sum(x => x.Quantity), Revenue = g.Sum(x => x.Subtotal) }).OrderByDescending(x => x.Qty).Take(10)` |
| Sales by date | `GroupBy(o => o.OrderDate.Date).Select(...).OrderByDescending(x => x.Date)` |
| Sales by category | `OrderItems.GroupBy(oi => oi.ProductVariant.Product.Category!.Name).Select(...)` |

## 23. Business Logic

1. Stock lives only on `ProductVariant`; a product's availability is the sum of its variants.
2. Effective unit price = `Product.Price + ProductVariant.AdditionalPrice`, always recomputed server-side.
3. A variant that is inactive or out of stock cannot be added to a cart or ordered.
4. Checkout is atomic: order + items + stock decrement + cart clearing succeed or fail together.
5. Cancelling an order does not count towards revenue.
6. A category with products cannot be deleted (`Restrict`); deactivate it instead.
7. Order history is immutable: users and variants referenced by orders cannot be cascade-deleted.

## 24. Installation

See **`docs/SetupGuide.md`** for the copy-paste procedure. In short:

```bash
git clone <your repo>            # or open the folder you created
cd ClothingStore
dotnet restore
# edit appsettings.json → ConnectionStrings:DefaultConnection
dotnet build
```

## 25. Migration

```bash
dotnet tool install --global dotnet-ef      # first time only
dotnet ef migrations add InitialCreate
dotnet ef migrations list
dotnet ef database update
```

The single `InitialCreate` migration contains the 10 domain tables, all Identity tables, every
foreign key, the unique indexes (`Categories.Name`, `ProductVariants.SKU`,
`Carts.ApplicationUserId`, `CartItems(CartId, ProductVariantId)`,
`ProductSuppliers(ProductId, SupplierId)`) and `decimal(18,2)` precision on all money columns.

## 26. Seed Data

`DbInitializer.SeedAsync` runs from `Program.cs` at startup after `db.Database.MigrateAsync()`:

- **Roles:** `Admin`, `Customer`
- **Users:** admin + customer (see §27), each with a hashed password; the customer gets a `Cart`
- **Categories (5):** Men, Women, Kids, Shoes, Accessories
- **Products (12):** Classic Oxford Shirt, Slim Fit Chinos, Men's Denim Jacket, Floral Summer Dress,
  Women's Knit Cardigan, High-Waist Jeans, Kids Cotton T-Shirt, Kids Hooded Sweatshirt,
  Running Sneakers, Leather Chelsea Boots, Leather Belt, Wool Scarf
- **Variants:** 3–6 per product covering sizes (XS–XXL, 38–44 for shoes) × colors, each with SKU,
  stock and `AdditionalPrice` (some variants seeded with stock ≤ 5 to exercise the low-stock report)
- **Suppliers (3):** Nile Textiles Co., Aegean Garments Ltd., UrbanStep Footwear
- **ProductSuppliers:** ~15 rows, several products sourced from two suppliers at different prices

Seeding is idempotent — each block is guarded by an existence check, so restarting never duplicates data.

## 27. Default Accounts

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@clothingstore.com` | `Admin@123` |
| Customer | `customer@clothingstore.com` | `Customer@123` |

Change these before any real deployment; they exist for grading/demo only.

## 28. User Guide

Step-by-step Admin and Customer walkthroughs are in **`docs/UserGuide.md`**.

## 29. Testing

Manual test checklist:

| # | Scenario | Expected |
|---|----------|----------|
| 1 | Register with a weak password | Validation errors, no user created |
| 2 | Register successfully | Customer role assigned, cart created, signed in |
| 3 | Login with wrong password | "Invalid login attempt"; 5 tries → lockout |
| 4 | Browse `/Admin/Categories` as Customer | HTTP 403 / Access Denied |
| 5 | Filter catalog by category + price range + size | Result set narrows, filters persist across pages |
| 6 | Add to cart without choosing size/color | Client + server validation error |
| 7 | Add quantity greater than stock | Rejected with a stock message |
| 8 | Tamper the posted price via dev tools | Ignored; DB price used |
| 9 | Update / remove / clear cart | Totals recalculated |
| 10 | Checkout with empty required fields | ValidationSummary shown, no order created |
| 11 | Successful checkout | Order + items created, stock decremented, cart emptied |
| 12 | Open another customer's order by id | `NotFound` |
| 13 | Admin changes status to Shipped | Customer sees the new badge |
| 14 | Upload a `.exe` renamed to `.jpg` | Rejected by MIME/extension check |
| 15 | Replace a product image | New file saved, old file removed from disk |
| 16 | Delete a category that has products | Blocked with a friendly message |
| 17 | Reports page | Counts, revenue, best sellers, sales by date/category all populated |
| 18 | Resize the browser to 375 px | Navbar collapses, grid reflows, tables scroll |

## Requirements Checklist

| Requirement | Where it is satisfied |
|-------------|----------------------|
| ASP.NET Core MVC / .NET 9 / C# | §4, `docs/SetupGuide.md` |
| EF Core / SQL Server | §6, `docs/DatabaseDesign.md` |
| Identity, Register/Login/Logout, Admin+Customer roles | §9, §10, §27 |
| Exactly 10 domain models | §7, `docs/ClassDiagram.mmd` |
| 1:1, 1:N, M:N | §8 |
| Seed data (roles, users, categories, products, variants, suppliers, product-suppliers) | §26 |
| Full CRUD + image CRUD | §11, §12 |
| Cart, checkout, order processing, stock management | §13, §14, §15 |
| Search, row-level filtering | §17 |
| Column projection | §18 |
| Include / ThenInclude | §19 |
| Data Annotations, server + client validation | §19 of spec → `docs/DatabaseDesign.md` annotations, §29 tests 1/6/10 |
| Tag Helpers | all form/link views (`asp-for`, `asp-controller`, `asp-action`, `asp-route-*`, `asp-validation-*`) |
| ViewBag / ViewData | §20 |
| Partial Views | §21 |
| Admin dashboard, customer dashboard, reports | §22, §5 |
| Responsive Bootstrap 5 UI | §5, §29 test 18 |
| Migration + database update | §25 |
| Documentation, class diagram, user guide | this file, `docs/ClassDiagram.mmd`, `docs/UserGuide.md` |
| Build & run | `docs/SetupGuide.md` — to be executed on your machine |