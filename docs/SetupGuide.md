# ClothingStore — Setup, Build, Migration & Run Guide

Follow these steps on your laptop (Windows is assumed; notes for macOS/Linux are included).
Everything you paste comes from `docs/DatabaseDesign.md` and the controller/view specification in
`DOCUMENTATION.md`.

---

## 0. Prerequisites

| Tool | How to check | Where to get it |
|------|--------------|-----------------|
| .NET 9 SDK | `dotnet --version` → `9.x` | https://dotnet.microsoft.com/download/dotnet/9.0 |
| SQL Server | LocalDB comes with Visual Studio; or install SQL Server Express | https://www.microsoft.com/sql-server/sql-server-downloads |
| Visual Studio 2022 (17.12+) or VS Code | — | any |
| EF Core CLI | `dotnet ef --version` | `dotnet tool install --global dotnet-ef` |

```bash
dotnet --version
dotnet tool install --global dotnet-ef
dotnet ef --version
```

---

## 1. Create the project

```bash
mkdir ClothingStore
cd ClothingStore
dotnet new mvc -n ClothingStore -f net9.0
cd ClothingStore
```

You now have `ClothingStore/ClothingStore.csproj`.

---

## 2. Add the NuGet packages

```bash
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add package Microsoft.AspNetCore.Identity.UI
```

Confirm `ClothingStore.csproj` contains `<TargetFramework>net9.0</TargetFramework>` and
`<Nullable>enable</Nullable>`.

---

## 3. Create the folder structure

```bash
# Windows PowerShell
mkdir Models, Data, Services, ViewModels
mkdir Controllers\Admin
mkdir Views\Account, Views\Products, Views\Cart, Views\Checkout, Views\Orders, Views\Dashboard
mkdir Views\Categories, Views\AdminProducts, Views\ProductVariants, Views\Suppliers
mkdir Views\ProductSuppliers, Views\AdminOrders, Views\Customers, Views\Reports, Views\AdminDashboard
mkdir wwwroot\uploads\products, wwwroot\uploads\categories
```

```bash
# macOS / Linux
mkdir -p Models Data Services ViewModels Controllers/Admin \
  Views/{Account,Products,Cart,Checkout,Orders,Dashboard,Categories,AdminProducts,ProductVariants,Suppliers,ProductSuppliers,AdminOrders,Customers,Reports,AdminDashboard} \
  wwwroot/uploads/{products,categories}
```

---

## 4. Paste the code files

From `docs/DatabaseDesign.md`, create each file exactly at the path given in its heading:

| Section | Files |
|---------|-------|
| §2 Models | `Models/ApplicationUser.cs`, `Category.cs`, `Product.cs`, `ProductVariant.cs`, `Cart.cs`, `CartItem.cs`, `Order.cs`, `OrderStatuses.cs`, `OrderItem.cs`, `Supplier.cs`, `ProductSupplier.cs` |
| §3 Context | `Data/ApplicationDbContext.cs` |
| §4 ViewModels | `ViewModels/AccountViewModels.cs`, `ProductViewModels.cs`, `CartCheckoutViewModels.cs`, `ReportViewModels.cs` |
| §5–§7 Services | `Services/FileService.cs`, `Services/CartService.cs`, `Services/OrderService.cs` |
| §8 Seeder | `Data/DbInitializer.cs` |
| §9 Startup | `Program.cs` (replace the generated one) |
| §10 Config | `appsettings.json` (replace `ConnectionStrings`) |

Namespace check: every file uses `namespace ClothingStore.<Folder>;`. If you named the project
differently, do a solution-wide replace of `ClothingStore` with your project name.

---

## 5. Configure the connection string

Open `appsettings.json` and pick the line that matches your SQL Server:

```json
// LocalDB (ships with Visual Studio)
"DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=ClothingStoreDb;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"

// SQL Server Express
"DefaultConnection": "Server=.\\SQLEXPRESS;Database=ClothingStoreDb;Trusted_Connection=True;TrustServerCertificate=True"

// Full local instance
"DefaultConnection": "Server=localhost;Database=ClothingStoreDb;Trusted_Connection=True;TrustServerCertificate=True"

// SQL auth (e.g. Docker container)
"DefaultConnection": "Server=localhost,1433;Database=ClothingStoreDb;User Id=sa;Password=Your_Strong_P@ss;TrustServerCertificate=True"
```

Verify LocalDB is running:

```bash
sqllocaldb info MSSQLLocalDB
sqllocaldb start MSSQLLocalDB
```

---

## 6. Restore and build

```bash
dotnet restore
dotnet build
```

Fix any compile error before continuing. The most common causes are a mismatched namespace,
a missing `using ClothingStore.Models;`, or a file saved in the wrong folder.

---

## 7. Create and apply the migration

```bash
dotnet ef migrations add InitialCreate
dotnet ef migrations list
dotnet ef database update
```

Expected output of `migrations list`:

```
Build started...
Build succeeded.
20250101000000_InitialCreate (Pending)   ← before update
20250101000000_InitialCreate             ← after update
```

The generated migration must create these tables — verify in SSMS or with
`dotnet ef dbcontext info`:

`AspNetRoles`, `AspNetRoleClaims`, `AspNetUsers`, `AspNetUserClaims`, `AspNetUserLogins`,
`AspNetUserRoles`, `AspNetUserTokens`, `Categories`, `Products`, `ProductVariants`, `Carts`,
`CartItems`, `Orders`, `OrderItems`, `Suppliers`, `ProductSuppliers`.

### Troubleshooting migrations

| Error | Fix |
|-------|-----|
| `No project was found` | run from the folder containing `ClothingStore.csproj` |
| `Unable to create a 'DbContext'` | check `Program.cs` registers `AddDbContext` and the connection string exists |
| `Cannot open database ... login failed` | wrong server name; try `(localdb)\MSSQLLocalDB` |
| `Introducing FOREIGN KEY constraint may cause cycles` | you changed a `DeleteBehavior`; keep the `Restrict` values from §3 |
| `The entity type requires a primary key` | a model file was pasted without its `Id` property |
| Need to start over | `dotnet ef database drop -f` then `dotnet ef migrations remove` and repeat step 7 |

---

## 8. Run

```bash
dotnet run
```

Open the HTTPS URL printed in the console (e.g. `https://localhost:7183`).
On first run `DbInitializer.SeedAsync` executes `MigrateAsync()` and seeds roles, both users,
5 categories, 12 products with variants, 3 suppliers and 15 product-supplier rows.

Sign in with:

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@clothingstore.com` | `Admin@123` |
| Customer | `customer@clothingstore.com` | `Customer@123` |

If the browser warns about the development certificate:

```bash
dotnet dev-certs https --trust
```

---

## 9. Controllers & views still to add

`docs/DatabaseDesign.md` gives you the data layer, services and startup. The MVC surface described
in `DOCUMENTATION.md` §5, §11 and §17–§22 is what you build on top. Recommended order:

1. `_Layout.cshtml` + partials `_Navbar`, `_Footer`, `_Alerts`, `_Pagination`, `_ProductCard`, `_DashboardCards`
2. `AccountController` (Register / Login / Logout / Profile / AccessDenied) — create a `Cart` on register
3. `HomeController` + `ProductsController` (filters from §17, projection from §18)
4. `CartController` → `ICartService`; `CheckoutController` → `IOrderService`; `OrdersController` with ownership check
5. Admin CRUD controllers (scaffold with `dotnet aspnet-codegenerator` then trim), `IFileService` for images
6. `AdminDashboardController` + `ReportsController` (aggregates from §22)

Scaffolding shortcut:

```bash
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design
dotnet tool install --global dotnet-aspnet-codegenerator
dotnet aspnet-codegenerator controller -name CategoriesController \
  -m Category -dc ApplicationDbContext --relativeFolderPath Controllers/Admin \
  --useDefaultLayout --referenceScriptLibraries
```

After scaffolding: add `[Authorize(Roles = "Admin")]`, switch queries to `AsNoTracking()` +
`Select(...)` projections, add `Include`/`ThenInclude` where related data is shown, and wire
`IFileService` into Create/Edit/Delete for image handling.

Every form view must contain:

```cshtml
<form asp-controller="Categories" asp-action="Create" method="post" enctype="multipart/form-data">
    <div asp-validation-summary="ModelOnly" class="text-danger"></div>
    <div class="mb-3">
        <label asp-for="Name" class="form-label"></label>
        <input asp-for="Name" class="form-control" />
        <span asp-validation-for="Name" class="text-danger"></span>
    </div>
    <button type="submit" class="btn btn-primary">Save</button>
    <a asp-action="Index" class="btn btn-outline-secondary">Cancel</a>
</form>
@section Scripts { <partial name="_ValidationScriptsPartial" /> }
```

The `<form ... method="post">` tag helper emits the anti-forgery token automatically; pair it with
`[ValidateAntiForgeryToken]` on the action.

---

## 10. Final verification commands

```bash
dotnet restore
dotnet build            # 0 errors
dotnet ef migrations list
dotnet ef database update
dotnet run
```

Then walk through the 18 manual tests in `DOCUMENTATION.md` §29.