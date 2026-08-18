# ClothingStore — Database Design & Reference Code

This file contains the **complete, copy-ready** C# code for the 10 domain models, the
`ApplicationDbContext` fluent configuration, the ViewModels, the services, the seeder and
`Program.cs`. Create the project as described in `SetupGuide.md`, then paste each file at the
indicated path.

---

## 1. Schema summary

| Table | PK | Columns | Keys / Indexes |
|-------|----|---------|----------------|
| `AspNetUsers` | `Id` nvarchar(450) | Identity columns + `FullName` nvarchar(100) | Identity defaults |
| `Categories` | `Id` int IDENTITY | `Name` nvarchar(50) NOT NULL, `Description` nvarchar(500), `ImageUrl` nvarchar(300), `IsActive` bit | UQ `Name` |
| `Products` | `Id` int IDENTITY | `Name` nvarchar(100) NOT NULL, `Description` nvarchar(1000), `Price` decimal(18,2) NOT NULL, `ImageUrl` nvarchar(300), `CategoryId` int NOT NULL, `IsActive` bit, `CreatedAt` datetime2 | FK → `Categories` (Restrict), IX `CategoryId` |
| `ProductVariants` | `Id` int IDENTITY | `ProductId` int NOT NULL, `Size` nvarchar(20) NOT NULL, `Color` nvarchar(30) NOT NULL, `StockQuantity` int NOT NULL, `SKU` nvarchar(50) NOT NULL, `AdditionalPrice` decimal(18,2), `IsActive` bit | FK → `Products` (Cascade), UQ `SKU`, UQ `(ProductId,Size,Color)` |
| `Carts` | `Id` int IDENTITY | `ApplicationUserId` nvarchar(450) NOT NULL, `CreatedAt`, `UpdatedAt` datetime2 | FK → `AspNetUsers` (Cascade), **UQ `ApplicationUserId`** ⇒ 1:1 |
| `CartItems` | `Id` int IDENTITY | `CartId` int NOT NULL, `ProductVariantId` int NOT NULL, `Quantity` int NOT NULL, `UnitPrice` decimal(18,2) | FK → `Carts` (Cascade), FK → `ProductVariants` (Cascade), UQ `(CartId,ProductVariantId)` |
| `Orders` | `Id` int IDENTITY | `ApplicationUserId` nvarchar(450) NOT NULL, `OrderDate` datetime2, `TotalAmount` decimal(18,2), `Status` nvarchar(20) NOT NULL, `CustomerName` nvarchar(100) NOT NULL, `PhoneNumber` nvarchar(20) NOT NULL, `ShippingAddress` nvarchar(250) NOT NULL, `City` nvarchar(60) NOT NULL | FK → `AspNetUsers` (Restrict), IX `Status`, IX `OrderDate` |
| `OrderItems` | `Id` int IDENTITY | `OrderId` int NOT NULL, `ProductVariantId` int NOT NULL, `Quantity` int, `UnitPrice` decimal(18,2), `Subtotal` decimal(18,2) | FK → `Orders` (Cascade), FK → `ProductVariants` (Restrict) |
| `Suppliers` | `Id` int IDENTITY | `Name` nvarchar(100) NOT NULL, `ContactPerson` nvarchar(100), `Email` nvarchar(150), `Phone` nvarchar(20), `Address` nvarchar(250), `IsActive` bit | — |
| `ProductSuppliers` | `Id` int IDENTITY | `ProductId` int NOT NULL, `SupplierId` int NOT NULL, `SupplyPrice` decimal(18,2), `SuppliedQuantity` int | FK → `Products` (Cascade), FK → `Suppliers` (Cascade), UQ `(ProductId,SupplierId)` |

---

## 2. Models

### `Models/ApplicationUser.cs`
```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Identity;

namespace ClothingStore.Models;

public class ApplicationUser : IdentityUser
{
    [Required, StringLength(100, MinimumLength = 3)]
    [Display(Name = "Full Name")]
    public string FullName { get; set; } = string.Empty;

    // 1:1 navigation
    public Cart? Cart { get; set; }

    // 1:N navigation
    public ICollection<Order> Orders { get; set; } = new List<Order>();
}
```

### `Models/Category.cs`
```csharp
using System.ComponentModel.DataAnnotations;

namespace ClothingStore.Models;

public class Category
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Category name is required.")]
    [StringLength(50, MinimumLength = 2)]
    [Display(Name = "Category Name")]
    public string Name { get; set; } = string.Empty;

    [StringLength(500)]
    [DataType(DataType.MultilineText)]
    public string? Description { get; set; }

    [StringLength(300)]
    [Display(Name = "Image")]
    public string? ImageUrl { get; set; }

    [Display(Name = "Active")]
    public bool IsActive { get; set; } = true;

    public ICollection<Product> Products { get; set; } = new List<Product>();
}
```

### `Models/Product.cs`
```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace ClothingStore.Models;

public class Product
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Product name is required.")]
    [StringLength(100, MinimumLength = 2)]
    [Display(Name = "Product Name")]
    public string Name { get; set; } = string.Empty;

    [StringLength(1000)]
    [DataType(DataType.MultilineText)]
    public string? Description { get; set; }

    [Required]
    [Range(0.01, 1000000, ErrorMessage = "Price must be greater than 0.")]
    [Column(TypeName = "decimal(18,2)")]
    [DataType(DataType.Currency)]
    public decimal Price { get; set; }

    [StringLength(300)]
    [Display(Name = "Image")]
    public string? ImageUrl { get; set; }

    [Required]
    [Display(Name = "Category")]
    public int CategoryId { get; set; }

    [Display(Name = "Active")]
    public bool IsActive { get; set; } = true;

    [Display(Name = "Created At")]
    [DataType(DataType.DateTime)]
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    public Category? Category { get; set; }
    public ICollection<ProductVariant> ProductVariants { get; set; } = new List<ProductVariant>();
    public ICollection<ProductSupplier> ProductSuppliers { get; set; } = new List<ProductSupplier>();
}
```

### `Models/ProductVariant.cs`
```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace ClothingStore.Models;

public class ProductVariant
{
    public int Id { get; set; }

    [Required]
    [Display(Name = "Product")]
    public int ProductId { get; set; }

    [Required(ErrorMessage = "Size is required.")]
    [StringLength(20)]
    public string Size { get; set; } = string.Empty;

    [Required(ErrorMessage = "Color is required.")]
    [StringLength(30)]
    public string Color { get; set; } = string.Empty;

    [Range(0, 100000, ErrorMessage = "Stock cannot be negative.")]
    [Display(Name = "Stock Quantity")]
    public int StockQuantity { get; set; }

    [Required(ErrorMessage = "SKU is required.")]
    [StringLength(50)]
    [Display(Name = "SKU")]
    public string SKU { get; set; } = string.Empty;

    [Range(0, 100000)]
    [Column(TypeName = "decimal(18,2)")]
    [Display(Name = "Additional Price")]
    public decimal AdditionalPrice { get; set; }

    [Display(Name = "Active")]
    public bool IsActive { get; set; } = true;

    public Product? Product { get; set; }
    public ICollection<CartItem> CartItems { get; set; } = new List<CartItem>();
    public ICollection<OrderItem> OrderItems { get; set; } = new List<OrderItem>();
}
```

### `Models/Cart.cs`
```csharp
using System.ComponentModel.DataAnnotations;

namespace ClothingStore.Models;

public class Cart
{
    public int Id { get; set; }

    [Required]
    public string ApplicationUserId { get; set; } = string.Empty;

    [DataType(DataType.DateTime)]
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;

    [DataType(DataType.DateTime)]
    public DateTime UpdatedAt { get; set; } = DateTime.UtcNow;

    public ApplicationUser? ApplicationUser { get; set; }
    public ICollection<CartItem> CartItems { get; set; } = new List<CartItem>();
}
```

### `Models/CartItem.cs`
```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace ClothingStore.Models;

public class CartItem
{
    public int Id { get; set; }

    [Required]
    public int CartId { get; set; }

    [Required]
    [Display(Name = "Variant")]
    public int ProductVariantId { get; set; }

    [Range(1, 100, ErrorMessage = "Quantity must be between 1 and 100.")]
    public int Quantity { get; set; }

    [Column(TypeName = "decimal(18,2)")]
    [DataType(DataType.Currency)]
    [Display(Name = "Unit Price")]
    public decimal UnitPrice { get; set; }

    public Cart? Cart { get; set; }
    public ProductVariant? ProductVariant { get; set; }

    [NotMapped]
    public decimal LineTotal => Quantity * UnitPrice;
}
```

### `Models/Order.cs`
```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace ClothingStore.Models;

public class Order
{
    public int Id { get; set; }

    [Required]
    public string ApplicationUserId { get; set; } = string.Empty;

    [DataType(DataType.DateTime)]
    [Display(Name = "Order Date")]
    public DateTime OrderDate { get; set; } = DateTime.UtcNow;

    [Column(TypeName = "decimal(18,2)")]
    [DataType(DataType.Currency)]
    [Display(Name = "Total")]
    public decimal TotalAmount { get; set; }

    [Required]
    [StringLength(20)]
    public string Status { get; set; } = OrderStatuses.Pending;

    [Required(ErrorMessage = "Customer name is required.")]
    [StringLength(100, MinimumLength = 3)]
    [Display(Name = "Full Name")]
    public string CustomerName { get; set; } = string.Empty;

    [Required(ErrorMessage = "Phone number is required.")]
    [Phone]
    [StringLength(20)]
    [Display(Name = "Phone")]
    public string PhoneNumber { get; set; } = string.Empty;

    [Required(ErrorMessage = "Shipping address is required.")]
    [StringLength(250, MinimumLength = 5)]
    [Display(Name = "Shipping Address")]
    public string ShippingAddress { get; set; } = string.Empty;

    [Required(ErrorMessage = "City is required.")]
    [StringLength(60)]
    public string City { get; set; } = string.Empty;

    public ApplicationUser? ApplicationUser { get; set; }
    public ICollection<OrderItem> OrderItems { get; set; } = new List<OrderItem>();
}
```

### `Models/OrderStatuses.cs` — helper constants, **not** an entity (no `DbSet`, no table)
```csharp
namespace ClothingStore.Models;

public static class OrderStatuses
{
    public const string Pending    = "Pending";
    public const string Confirmed  = "Confirmed";
    public const string Processing = "Processing";
    public const string Shipped    = "Shipped";
    public const string Delivered  = "Delivered";
    public const string Cancelled  = "Cancelled";

    public static readonly string[] All =
        { Pending, Confirmed, Processing, Shipped, Delivered, Cancelled };

    public static bool IsValid(string? status) =>
        !string.IsNullOrWhiteSpace(status) && All.Contains(status);

    public static string BadgeClass(string status) => status switch
    {
        Pending    => "bg-secondary",
        Confirmed  => "bg-info text-dark",
        Processing => "bg-primary",
        Shipped    => "bg-warning text-dark",
        Delivered  => "bg-success",
        Cancelled  => "bg-danger",
        _          => "bg-light text-dark"
    };
}
```

### `Models/OrderItem.cs`
```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace ClothingStore.Models;

public class OrderItem
{
    public int Id { get; set; }

    [Required]
    public int OrderId { get; set; }

    [Required]
    public int ProductVariantId { get; set; }

    [Range(1, 1000)]
    public int Quantity { get; set; }

    [Column(TypeName = "decimal(18,2)")]
    [DataType(DataType.Currency)]
    [Display(Name = "Unit Price")]
    public decimal UnitPrice { get; set; }

    [Column(TypeName = "decimal(18,2)")]
    [DataType(DataType.Currency)]
    public decimal Subtotal { get; set; }

    public Order? Order { get; set; }
    public ProductVariant? ProductVariant { get; set; }
}
```

### `Models/Supplier.cs`
```csharp
using System.ComponentModel.DataAnnotations;

namespace ClothingStore.Models;

public class Supplier
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Supplier name is required.")]
    [StringLength(100, MinimumLength = 2)]
    [Display(Name = "Supplier Name")]
    public string Name { get; set; } = string.Empty;

    [StringLength(100)]
    [Display(Name = "Contact Person")]
    public string? ContactPerson { get; set; }

    [EmailAddress(ErrorMessage = "Enter a valid email address.")]
    [StringLength(150)]
    public string? Email { get; set; }

    [Phone(ErrorMessage = "Enter a valid phone number.")]
    [StringLength(20)]
    public string? Phone { get; set; }

    [StringLength(250)]
    [DataType(DataType.MultilineText)]
    public string? Address { get; set; }

    [Display(Name = "Active")]
    public bool IsActive { get; set; } = true;

    public ICollection<ProductSupplier> ProductSuppliers { get; set; } = new List<ProductSupplier>();
}
```

### `Models/ProductSupplier.cs`
```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace ClothingStore.Models;

public class ProductSupplier
{
    public int Id { get; set; }

    [Required]
    [Display(Name = "Product")]
    public int ProductId { get; set; }

    [Required]
    [Display(Name = "Supplier")]
    public int SupplierId { get; set; }

    [Range(0.01, 1000000, ErrorMessage = "Supply price must be greater than 0.")]
    [Column(TypeName = "decimal(18,2)")]
    [DataType(DataType.Currency)]
    [Display(Name = "Supply Price")]
    public decimal SupplyPrice { get; set; }

    [Range(0, 1000000)]
    [Display(Name = "Supplied Quantity")]
    public int SuppliedQuantity { get; set; }

    public Product? Product { get; set; }
    public Supplier? Supplier { get; set; }
}
```

---

## 3. `Data/ApplicationDbContext.cs`

```csharp
using ClothingStore.Models;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

namespace ClothingStore.Data;

public class ApplicationDbContext : IdentityDbContext<ApplicationUser>
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options) { }

    // Exactly 9 explicit DbSets; ApplicationUser is exposed by IdentityDbContext.Users => 10 domain models.
    public DbSet<Category> Categories => Set<Category>();
    public DbSet<Product> Products => Set<Product>();
    public DbSet<ProductVariant> ProductVariants => Set<ProductVariant>();
    public DbSet<Cart> Carts => Set<Cart>();
    public DbSet<CartItem> CartItems => Set<CartItem>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();
    public DbSet<Supplier> Suppliers => Set<Supplier>();
    public DbSet<ProductSupplier> ProductSuppliers => Set<ProductSupplier>();

    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder);

        // ---------- ApplicationUser ----------
        builder.Entity<ApplicationUser>(e =>
        {
            e.Property(u => u.FullName).IsRequired().HasMaxLength(100);
        });

        // ---------- Category ----------
        builder.Entity<Category>(e =>
        {
            e.HasKey(c => c.Id);
            e.Property(c => c.Name).IsRequired().HasMaxLength(50);
            e.Property(c => c.Description).HasMaxLength(500);
            e.Property(c => c.ImageUrl).HasMaxLength(300);
            e.HasIndex(c => c.Name).IsUnique();
        });

        // ---------- Product ----------
        builder.Entity<Product>(e =>
        {
            e.HasKey(p => p.Id);
            e.Property(p => p.Name).IsRequired().HasMaxLength(100);
            e.Property(p => p.Description).HasMaxLength(1000);
            e.Property(p => p.ImageUrl).HasMaxLength(300);
            e.Property(p => p.Price).HasPrecision(18, 2);

            // 1:N  Category -> Products
            e.HasOne(p => p.Category)
             .WithMany(c => c.Products)
             .HasForeignKey(p => p.CategoryId)
             .OnDelete(DeleteBehavior.Restrict);

            e.HasIndex(p => p.CategoryId);
        });

        // ---------- ProductVariant ----------
        builder.Entity<ProductVariant>(e =>
        {
            e.HasKey(v => v.Id);
            e.Property(v => v.Size).IsRequired().HasMaxLength(20);
            e.Property(v => v.Color).IsRequired().HasMaxLength(30);
            e.Property(v => v.SKU).IsRequired().HasMaxLength(50);
            e.Property(v => v.AdditionalPrice).HasPrecision(18, 2);

            // 1:N  Product -> ProductVariants
            e.HasOne(v => v.Product)
             .WithMany(p => p.ProductVariants)
             .HasForeignKey(v => v.ProductId)
             .OnDelete(DeleteBehavior.Cascade);

            e.HasIndex(v => v.SKU).IsUnique();
            e.HasIndex(v => new { v.ProductId, v.Size, v.Color }).IsUnique();
        });

        // ---------- Cart : ONE-TO-ONE with ApplicationUser ----------
        builder.Entity<Cart>(e =>
        {
            e.HasKey(c => c.Id);

            e.HasOne(c => c.ApplicationUser)
             .WithOne(u => u.Cart)
             .HasForeignKey<Cart>(c => c.ApplicationUserId)
             .OnDelete(DeleteBehavior.Cascade);

            e.HasIndex(c => c.ApplicationUserId).IsUnique();   // enforces 1:1
        });

        // ---------- CartItem ----------
        builder.Entity<CartItem>(e =>
        {
            e.HasKey(ci => ci.Id);
            e.Property(ci => ci.UnitPrice).HasPrecision(18, 2);

            // 1:N  Cart -> CartItems
            e.HasOne(ci => ci.Cart)
             .WithMany(c => c.CartItems)
             .HasForeignKey(ci => ci.CartId)
             .OnDelete(DeleteBehavior.Cascade);

            // 1:N  ProductVariant -> CartItems
            e.HasOne(ci => ci.ProductVariant)
             .WithMany(v => v.CartItems)
             .HasForeignKey(ci => ci.ProductVariantId)
             .OnDelete(DeleteBehavior.Cascade);

            e.HasIndex(ci => new { ci.CartId, ci.ProductVariantId }).IsUnique();
        });

        // ---------- Order ----------
        builder.Entity<Order>(e =>
        {
            e.HasKey(o => o.Id);
            e.Property(o => o.TotalAmount).HasPrecision(18, 2);
            e.Property(o => o.Status).IsRequired().HasMaxLength(20);
            e.Property(o => o.CustomerName).IsRequired().HasMaxLength(100);
            e.Property(o => o.PhoneNumber).IsRequired().HasMaxLength(20);
            e.Property(o => o.ShippingAddress).IsRequired().HasMaxLength(250);
            e.Property(o => o.City).IsRequired().HasMaxLength(60);

            // 1:N  ApplicationUser -> Orders (history must survive)
            e.HasOne(o => o.ApplicationUser)
             .WithMany(u => u.Orders)
             .HasForeignKey(o => o.ApplicationUserId)
             .OnDelete(DeleteBehavior.Restrict);

            e.HasIndex(o => o.Status);
            e.HasIndex(o => o.OrderDate);
        });

        // ---------- OrderItem ----------
        builder.Entity<OrderItem>(e =>
        {
            e.HasKey(oi => oi.Id);
            e.Property(oi => oi.UnitPrice).HasPrecision(18, 2);
            e.Property(oi => oi.Subtotal).HasPrecision(18, 2);

            // 1:N  Order -> OrderItems
            e.HasOne(oi => oi.Order)
             .WithMany(o => o.OrderItems)
             .HasForeignKey(oi => oi.OrderId)
             .OnDelete(DeleteBehavior.Cascade);

            // 1:N  ProductVariant -> OrderItems
            e.HasOne(oi => oi.ProductVariant)
             .WithMany(v => v.OrderItems)
             .HasForeignKey(oi => oi.ProductVariantId)
             .OnDelete(DeleteBehavior.Restrict);
        });

        // ---------- Supplier ----------
        builder.Entity<Supplier>(e =>
        {
            e.HasKey(s => s.Id);
            e.Property(s => s.Name).IsRequired().HasMaxLength(100);
            e.Property(s => s.ContactPerson).HasMaxLength(100);
            e.Property(s => s.Email).HasMaxLength(150);
            e.Property(s => s.Phone).HasMaxLength(20);
            e.Property(s => s.Address).HasMaxLength(250);
        });

        // ---------- ProductSupplier : MANY-TO-MANY with payload ----------
        builder.Entity<ProductSupplier>(e =>
        {
            e.HasKey(ps => ps.Id);
            e.Property(ps => ps.SupplyPrice).HasPrecision(18, 2);

            e.HasOne(ps => ps.Product)
             .WithMany(p => p.ProductSuppliers)
             .HasForeignKey(ps => ps.ProductId)
             .OnDelete(DeleteBehavior.Cascade);

            e.HasOne(ps => ps.Supplier)
             .WithMany(s => s.ProductSuppliers)
             .HasForeignKey(ps => ps.SupplierId)
             .OnDelete(DeleteBehavior.Cascade);

            e.HasIndex(ps => new { ps.ProductId, ps.SupplierId }).IsUnique();
        });
    }
}
```

---

## 4. ViewModels (`ViewModels/`) — never EF entities

```csharp
// ViewModels/AccountViewModels.cs
using System.ComponentModel.DataAnnotations;

namespace ClothingStore.ViewModels;

public class RegisterViewModel
{
    [Required, StringLength(100, MinimumLength = 3), Display(Name = "Full Name")]
    public string FullName { get; set; } = string.Empty;

    [Required, EmailAddress, Display(Name = "Email")]
    public string Email { get; set; } = string.Empty;

    [Required, Phone, Display(Name = "Phone Number")]
    public string PhoneNumber { get; set; } = string.Empty;

    [Required, StringLength(100, MinimumLength = 6), DataType(DataType.Password)]
    public string Password { get; set; } = string.Empty;

    [DataType(DataType.Password), Display(Name = "Confirm Password")]
    [Compare(nameof(Password), ErrorMessage = "Passwords do not match.")]
    public string ConfirmPassword { get; set; } = string.Empty;
}

public class LoginViewModel
{
    [Required, EmailAddress]
    public string Email { get; set; } = string.Empty;

    [Required, DataType(DataType.Password)]
    public string Password { get; set; } = string.Empty;

    [Display(Name = "Remember me")]
    public bool RememberMe { get; set; }
}

public class ProfileViewModel
{
    [Required, StringLength(100), Display(Name = "Full Name")]
    public string FullName { get; set; } = string.Empty;

    [Required, EmailAddress]
    public string Email { get; set; } = string.Empty;

    [Phone, Display(Name = "Phone Number")]
    public string? PhoneNumber { get; set; }

    public int TotalOrders { get; set; }
    public int CartItemCount { get; set; }
}
```

```csharp
// ViewModels/ProductViewModels.cs
using System.ComponentModel.DataAnnotations;
using ClothingStore.Models;
using Microsoft.AspNetCore.Http;

namespace ClothingStore.ViewModels;

/// <summary>Column-level projection target for product listings.</summary>
public class ProductListItemViewModel
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string? ImageUrl { get; set; }
    public string CategoryName { get; set; } = string.Empty;
    public bool IsActive { get; set; }
    public int TotalStock { get; set; }
}

public class ProductCatalogViewModel
{
    public IEnumerable<ProductListItemViewModel> Products { get; set; } = new List<ProductListItemViewModel>();
    public string? Name { get; set; }
    public int? CategoryId { get; set; }
    public string? Size { get; set; }
    public string? Color { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public bool InStockOnly { get; set; }
    public int Page { get; set; } = 1;
    public int TotalPages { get; set; }
}

public class ProductDetailsViewModel
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public decimal Price { get; set; }
    public string? ImageUrl { get; set; }
    public string CategoryName { get; set; } = string.Empty;
    public List<ProductVariant> Variants { get; set; } = new();
    public IEnumerable<string> Sizes => Variants.Where(v => v.IsActive).Select(v => v.Size).Distinct();
    public IEnumerable<string> Colors => Variants.Where(v => v.IsActive).Select(v => v.Color).Distinct();
}

public class ProductFormViewModel
{
    public int Id { get; set; }

    [Required, StringLength(100, MinimumLength = 2), Display(Name = "Product Name")]
    public string Name { get; set; } = string.Empty;

    [StringLength(1000), DataType(DataType.MultilineText)]
    public string? Description { get; set; }

    [Required, Range(0.01, 1000000), DataType(DataType.Currency)]
    public decimal Price { get; set; }

    [Required, Display(Name = "Category")]
    public int CategoryId { get; set; }

    [Display(Name = "Active")]
    public bool IsActive { get; set; } = true;

    [Display(Name = "Existing Image")]
    public string? ExistingImageUrl { get; set; }

    [Display(Name = "Image File (jpg, png, webp — max 2 MB)")]
    public IFormFile? ImageFile { get; set; }
}
```

```csharp
// ViewModels/CartCheckoutViewModels.cs
using System.ComponentModel.DataAnnotations;

namespace ClothingStore.ViewModels;

public class CartLineViewModel
{
    public int CartItemId { get; set; }
    public int ProductVariantId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public string? ImageUrl { get; set; }
    public string Size { get; set; } = string.Empty;
    public string Color { get; set; } = string.Empty;
    public string SKU { get; set; } = string.Empty;
    public int Quantity { get; set; }
    public int StockQuantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal Subtotal => Quantity * UnitPrice;
}

public class CartViewModel
{
    public List<CartLineViewModel> Lines { get; set; } = new();
    public decimal Total => Lines.Sum(l => l.Subtotal);
    public int ItemCount => Lines.Sum(l => l.Quantity);
}

public class AddToCartViewModel
{
    [Required]
    public int ProductId { get; set; }

    [Required(ErrorMessage = "Please select a size.")]
    public string Size { get; set; } = string.Empty;

    [Required(ErrorMessage = "Please select a color.")]
    public string Color { get; set; } = string.Empty;

    [Range(1, 100, ErrorMessage = "Quantity must be between 1 and 100.")]
    public int Quantity { get; set; } = 1;
}

public class CheckoutViewModel
{
    [Required, StringLength(100, MinimumLength = 3), Display(Name = "Full Name")]
    public string CustomerName { get; set; } = string.Empty;

    [Required, Phone, StringLength(20), Display(Name = "Phone")]
    public string PhoneNumber { get; set; } = string.Empty;

    [Required, StringLength(60), Display(Name = "City")]
    public string City { get; set; } = string.Empty;

    [Required, StringLength(250, MinimumLength = 5), DataType(DataType.MultilineText)]
    [Display(Name = "Shipping Address")]
    public string ShippingAddress { get; set; } = string.Empty;

    public CartViewModel Cart { get; set; } = new();
}
```

```csharp
// ViewModels/ReportViewModels.cs
namespace ClothingStore.ViewModels;

public class DashboardViewModel
{
    public int TotalCustomers { get; set; }
    public int TotalProducts { get; set; }
    public int TotalCategories { get; set; }
    public int TotalSuppliers { get; set; }
    public int TotalOrders { get; set; }
    public decimal TotalRevenue { get; set; }
    public int PendingOrders { get; set; }
    public int LowStockCount { get; set; }
    public List<OrderListItemViewModel> RecentOrders { get; set; } = new();
    public List<LowStockItemViewModel> LowStockItems { get; set; } = new();
}

public class OrderListItemViewModel
{
    public int Id { get; set; }
    public DateTime OrderDate { get; set; }
    public string CustomerName { get; set; } = string.Empty;
    public string? CustomerEmail { get; set; }
    public string Status { get; set; } = string.Empty;
    public decimal TotalAmount { get; set; }
    public int ItemCount { get; set; }
}

public class LowStockItemViewModel
{
    public int VariantId { get; set; }
    public string ProductName { get; set; } = string.Empty;
    public string Size { get; set; } = string.Empty;
    public string Color { get; set; } = string.Empty;
    public string SKU { get; set; } = string.Empty;
    public int StockQuantity { get; set; }
}

public class BestSellerViewModel
{
    public string ProductName { get; set; } = string.Empty;
    public int QuantitySold { get; set; }
    public decimal Revenue { get; set; }
}

public class SalesByDateViewModel
{
    public DateTime Date { get; set; }
    public int OrderCount { get; set; }
    public decimal Revenue { get; set; }
}

public class SalesByCategoryViewModel
{
    public string CategoryName { get; set; } = string.Empty;
    public int QuantitySold { get; set; }
    public decimal Revenue { get; set; }
}

public class ReportsViewModel
{
    public DashboardViewModel Summary { get; set; } = new();
    public decimal AverageOrderValue { get; set; }
    public int DeliveredOrders { get; set; }
    public int CancelledOrders { get; set; }
    public List<BestSellerViewModel> BestSellers { get; set; } = new();
    public List<SalesByDateViewModel> SalesByDate { get; set; } = new();
    public List<SalesByCategoryViewModel> SalesByCategory { get; set; } = new();
    public List<LowStockItemViewModel> LowStockItems { get; set; } = new();
}

public class CustomerListItemViewModel
{
    public string Id { get; set; } = string.Empty;
    public string FullName { get; set; } = string.Empty;
    public string? Email { get; set; }
    public string? PhoneNumber { get; set; }
    public int OrderCount { get; set; }
    public decimal TotalSpent { get; set; }
}

public class CustomerDashboardViewModel
{
    public string FullName { get; set; } = string.Empty;
    public int CartItemCount { get; set; }
    public int TotalOrders { get; set; }
    public List<OrderListItemViewModel> RecentOrders { get; set; } = new();
}
```

---

## 5. `Services/FileService.cs` — secure image CRUD

```csharp
namespace ClothingStore.Services;

public interface IFileService
{
    Task<(bool Success, string? RelativePath, string? Error)> SaveAsync(IFormFile file, string subFolder);
    void Delete(string? relativePath);
}

public class FileService : IFileService
{
    private static readonly string[] AllowedExtensions = { ".jpg", ".jpeg", ".png", ".webp" };
    private static readonly string[] AllowedMimeTypes  = { "image/jpeg", "image/png", "image/webp" };
    private const long MaxBytes = 2 * 1024 * 1024; // 2 MB

    private readonly IWebHostEnvironment _env;
    public FileService(IWebHostEnvironment env) => _env = env;

    public async Task<(bool Success, string? RelativePath, string? Error)> SaveAsync(IFormFile file, string subFolder)
    {
        if (file is null || file.Length == 0)
            return (false, null, "No file was uploaded.");

        if (file.Length > MaxBytes)
            return (false, null, "Image must be 2 MB or smaller.");

        var extension = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!AllowedExtensions.Contains(extension))
            return (false, null, "Only .jpg, .jpeg, .png and .webp files are allowed.");

        if (!AllowedMimeTypes.Contains(file.ContentType.ToLowerInvariant()))
            return (false, null, "Invalid image content type.");

        // Generated name only — the client file name is never trusted (blocks path traversal).
        var safeName = $"{Guid.NewGuid():N}{extension}";
        var folder = Path.Combine(_env.WebRootPath, "uploads", subFolder);
        Directory.CreateDirectory(folder);

        var fullPath = Path.Combine(folder, safeName);
        await using var stream = new FileStream(fullPath, FileMode.Create);
        await file.CopyToAsync(stream);

        return (true, $"/uploads/{subFolder}/{safeName}", null);
    }

    public void Delete(string? relativePath)
    {
        if (string.IsNullOrWhiteSpace(relativePath)) return;

        var fileName = Path.GetFileName(relativePath);
        var subFolder = Path.GetFileName(Path.GetDirectoryName(relativePath) ?? string.Empty);
        if (string.IsNullOrWhiteSpace(fileName) || string.IsNullOrWhiteSpace(subFolder)) return;

        var fullPath = Path.Combine(_env.WebRootPath, "uploads", subFolder, fileName);
        if (File.Exists(fullPath)) File.Delete(fullPath);
    }
}
```

Usage pattern in `AdminProductsController.Edit`:

```csharp
string? oldImage = null;
if (vm.ImageFile is not null)
{
    var (ok, path, error) = await _fileService.SaveAsync(vm.ImageFile, "products");
    if (!ok) { ModelState.AddModelError(nameof(vm.ImageFile), error!); /* reload dropdown, return View(vm); */ }
    oldImage = product.ImageUrl;
    product.ImageUrl = path;
}
await _context.SaveChangesAsync();
if (oldImage is not null) _fileService.Delete(oldImage);  // delete only after a successful save
```

---

## 6. `Services/CartService.cs`

```csharp
using ClothingStore.Data;
using ClothingStore.Models;
using ClothingStore.ViewModels;
using Microsoft.EntityFrameworkCore;

namespace ClothingStore.Services;

public interface ICartService
{
    Task<Cart> GetOrCreateCartAsync(string userId);
    Task<CartViewModel> GetCartViewModelAsync(string userId);
    Task<int> GetItemCountAsync(string userId);
    Task<(bool Success, string Message)> AddAsync(string userId, int productId, string size, string color, int quantity);
    Task<(bool Success, string Message)> UpdateQuantityAsync(string userId, int cartItemId, int quantity);
    Task<bool> RemoveAsync(string userId, int cartItemId);
    Task ClearAsync(string userId);
}

public class CartService : ICartService
{
    private readonly ApplicationDbContext _context;
    public CartService(ApplicationDbContext context) => _context = context;

    public async Task<Cart> GetOrCreateCartAsync(string userId)
    {
        var cart = await _context.Carts.FirstOrDefaultAsync(c => c.ApplicationUserId == userId);
        if (cart is null)
        {
            cart = new Cart { ApplicationUserId = userId };
            _context.Carts.Add(cart);
            await _context.SaveChangesAsync();
        }
        return cart;
    }

    public async Task<CartViewModel> GetCartViewModelAsync(string userId)
    {
        // Eager loading: Include + ThenInclude, then column-level projection.
        var lines = await _context.Carts
            .AsNoTracking()
            .Where(c => c.ApplicationUserId == userId)
            .SelectMany(c => c.CartItems)
            .Select(ci => new CartLineViewModel
            {
                CartItemId = ci.Id,
                ProductVariantId = ci.ProductVariantId,
                ProductName = ci.ProductVariant!.Product!.Name,
                ImageUrl = ci.ProductVariant.Product.ImageUrl,
                Size = ci.ProductVariant.Size,
                Color = ci.ProductVariant.Color,
                SKU = ci.ProductVariant.SKU,
                Quantity = ci.Quantity,
                StockQuantity = ci.ProductVariant.StockQuantity,
                UnitPrice = ci.UnitPrice
            })
            .ToListAsync();

        return new CartViewModel { Lines = lines };
    }

    public async Task<int> GetItemCountAsync(string userId) =>
        await _context.CartItems
            .Where(ci => ci.Cart!.ApplicationUserId == userId)
            .SumAsync(ci => (int?)ci.Quantity) ?? 0;

    public async Task<(bool Success, string Message)> AddAsync(
        string userId, int productId, string size, string color, int quantity)
    {
        if (quantity < 1) return (false, "Quantity must be at least 1.");

        // Price and stock always come from the database — never from the client.
        var variant = await _context.ProductVariants
            .Include(v => v.Product)
            .FirstOrDefaultAsync(v => v.ProductId == productId &&
                                      v.Size == size && v.Color == color && v.IsActive);

        if (variant is null || variant.Product is null || !variant.Product.IsActive)
            return (false, "The selected size/color combination is not available.");

        var cart = await GetOrCreateCartAsync(userId);
        var existing = await _context.CartItems
            .FirstOrDefaultAsync(ci => ci.CartId == cart.Id && ci.ProductVariantId == variant.Id);

        var requested = quantity + (existing?.Quantity ?? 0);
        if (requested > variant.StockQuantity)
            return (false, $"Only {variant.StockQuantity} item(s) left in stock.");

        var unitPrice = variant.Product.Price + variant.AdditionalPrice;

        if (existing is null)
            _context.CartItems.Add(new CartItem
            {
                CartId = cart.Id,
                ProductVariantId = variant.Id,
                Quantity = quantity,
                UnitPrice = unitPrice
            });
        else
        {
            existing.Quantity = requested;
            existing.UnitPrice = unitPrice;
        }

        cart.UpdatedAt = DateTime.UtcNow;
        await _context.SaveChangesAsync();
        return (true, "Item added to your cart.");
    }

    public async Task<(bool Success, string Message)> UpdateQuantityAsync(string userId, int cartItemId, int quantity)
    {
        if (quantity < 1) return (false, "Quantity must be at least 1.");

        var item = await _context.CartItems
            .Include(ci => ci.Cart)
            .Include(ci => ci.ProductVariant)
            .FirstOrDefaultAsync(ci => ci.Id == cartItemId && ci.Cart!.ApplicationUserId == userId);

        if (item?.ProductVariant is null) return (false, "Cart item not found.");
        if (quantity > item.ProductVariant.StockQuantity)
            return (false, $"Only {item.ProductVariant.StockQuantity} item(s) left in stock.");

        item.Quantity = quantity;
        item.Cart!.UpdatedAt = DateTime.UtcNow;
        await _context.SaveChangesAsync();
        return (true, "Cart updated.");
    }

    public async Task<bool> RemoveAsync(string userId, int cartItemId)
    {
        var item = await _context.CartItems
            .Include(ci => ci.Cart)
            .FirstOrDefaultAsync(ci => ci.Id == cartItemId && ci.Cart!.ApplicationUserId == userId);
        if (item is null) return false;

        _context.CartItems.Remove(item);
        await _context.SaveChangesAsync();
        return true;
    }

    public async Task ClearAsync(string userId)
    {
        var items = await _context.CartItems
            .Where(ci => ci.Cart!.ApplicationUserId == userId)
            .ToListAsync();
        _context.CartItems.RemoveRange(items);
        await _context.SaveChangesAsync();
    }
}
```

---

## 7. `Services/OrderService.cs` — transactional checkout

```csharp
using ClothingStore.Data;
using ClothingStore.Models;
using ClothingStore.ViewModels;
using Microsoft.EntityFrameworkCore;

namespace ClothingStore.Services;

public interface IOrderService
{
    Task<(bool Success, int OrderId, string Message)> PlaceOrderAsync(string userId, CheckoutViewModel model);
}

public class OrderService : IOrderService
{
    private readonly ApplicationDbContext _context;
    public OrderService(ApplicationDbContext context) => _context = context;

    public async Task<(bool Success, int OrderId, string Message)> PlaceOrderAsync(
        string userId, CheckoutViewModel model)
    {
        // Reload the cart from the database: quantities and prices posted by the client are ignored.
        var cart = await _context.Carts
            .Include(c => c.CartItems).ThenInclude(ci => ci.ProductVariant).ThenInclude(pv => pv!.Product)
            .FirstOrDefaultAsync(c => c.ApplicationUserId == userId);

        if (cart is null || cart.CartItems.Count == 0)
            return (false, 0, "Your cart is empty.");

        await using var transaction = await _context.Database.BeginTransactionAsync();
        try
        {
            // Second stock validation, at checkout time.
            foreach (var item in cart.CartItems)
            {
                var v = item.ProductVariant;
                if (v is null || !v.IsActive || v.Product is null || !v.Product.IsActive)
                    return (false, 0, "One of the items is no longer available.");
                if (item.Quantity > v.StockQuantity)
                    return (false, 0, $"'{v.Product.Name}' ({v.Size}/{v.Color}) has only {v.StockQuantity} left.");
            }

            var order = new Order
            {
                ApplicationUserId = userId,
                OrderDate = DateTime.UtcNow,
                Status = OrderStatuses.Pending,
                CustomerName = model.CustomerName,
                PhoneNumber = model.PhoneNumber,
                ShippingAddress = model.ShippingAddress,
                City = model.City
            };

            decimal total = 0m;
            foreach (var item in cart.CartItems)
            {
                var v = item.ProductVariant!;
                var unitPrice = v.Product!.Price + v.AdditionalPrice;   // server-side price
                var subtotal = unitPrice * item.Quantity;
                total += subtotal;

                order.OrderItems.Add(new OrderItem
                {
                    ProductVariantId = v.Id,
                    Quantity = item.Quantity,
                    UnitPrice = unitPrice,
                    Subtotal = subtotal
                });

                v.StockQuantity -= item.Quantity;   // reduce stock
            }

            order.TotalAmount = total;
            _context.Orders.Add(order);

            _context.CartItems.RemoveRange(cart.CartItems);   // clear the cart
            cart.UpdatedAt = DateTime.UtcNow;

            await _context.SaveChangesAsync();
            await transaction.CommitAsync();
            return (true, order.Id, "Your order has been placed successfully.");
        }
        catch
        {
            await transaction.RollbackAsync();
            return (false, 0, "We could not process your order. Please try again.");
        }
    }
}
```

---

## 8. `Data/DbInitializer.cs` — idempotent seeding

```csharp
using ClothingStore.Models;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;

namespace ClothingStore.Data;

public static class DbInitializer
{
    public const string AdminRole = "Admin";
    public const string CustomerRole = "Customer";

    public static async Task SeedAsync(IServiceProvider services)
    {
        var context = services.GetRequiredService<ApplicationDbContext>();
        var userManager = services.GetRequiredService<UserManager<ApplicationUser>>();
        var roleManager = services.GetRequiredService<RoleManager<IdentityRole>>();

        await context.Database.MigrateAsync();

        // ---- Roles ----
        foreach (var role in new[] { AdminRole, CustomerRole })
            if (!await roleManager.RoleExistsAsync(role))
                await roleManager.CreateAsync(new IdentityRole(role));

        // ---- Users (passwords are hashed by Identity) ----
        var admin = await userManager.FindByEmailAsync("admin@clothingstore.com");
        if (admin is null)
        {
            admin = new ApplicationUser
            {
                UserName = "admin@clothingstore.com",
                Email = "admin@clothingstore.com",
                FullName = "Store Administrator",
                PhoneNumber = "+201000000001",
                EmailConfirmed = true
            };
            await userManager.CreateAsync(admin, "Admin@123");
            await userManager.AddToRoleAsync(admin, AdminRole);
        }

        var customer = await userManager.FindByEmailAsync("customer@clothingstore.com");
        if (customer is null)
        {
            customer = new ApplicationUser
            {
                UserName = "customer@clothingstore.com",
                Email = "customer@clothingstore.com",
                FullName = "Sara Customer",
                PhoneNumber = "+201000000002",
                EmailConfirmed = true
            };
            await userManager.CreateAsync(customer, "Customer@123");
            await userManager.AddToRoleAsync(customer, CustomerRole);
        }

        if (!await context.Carts.AnyAsync(c => c.ApplicationUserId == customer.Id))
        {
            context.Carts.Add(new Cart { ApplicationUserId = customer.Id });
            await context.SaveChangesAsync();
        }

        // ---- Categories ----
        if (!await context.Categories.AnyAsync())
        {
            context.Categories.AddRange(
                new Category { Name = "Men",         Description = "Men's clothing: shirts, trousers, jackets.", IsActive = true },
                new Category { Name = "Women",       Description = "Women's clothing: dresses, tops, jeans.",    IsActive = true },
                new Category { Name = "Kids",        Description = "Children's clothing for all ages.",          IsActive = true },
                new Category { Name = "Shoes",       Description = "Sneakers, boots and formal shoes.",          IsActive = true },
                new Category { Name = "Accessories", Description = "Belts, scarves, hats and bags.",             IsActive = true });
            await context.SaveChangesAsync();
        }

        // ---- Products + Variants ----
        if (!await context.Products.AnyAsync())
        {
            var men  = await context.Categories.FirstAsync(c => c.Name == "Men");
            var women= await context.Categories.FirstAsync(c => c.Name == "Women");
            var kids = await context.Categories.FirstAsync(c => c.Name == "Kids");
            var shoes= await context.Categories.FirstAsync(c => c.Name == "Shoes");
            var acc  = await context.Categories.FirstAsync(c => c.Name == "Accessories");

            var products = new List<Product>
            {
                NewProduct("Classic Oxford Shirt",  "Breathable cotton oxford shirt with a button-down collar.", 39.99m, men.Id,
                    ("S","White",25,0m), ("M","White",30,0m), ("L","White",18,0m), ("M","Light Blue",12,2.00m), ("L","Light Blue",4,2.00m)),
                NewProduct("Slim Fit Chinos",       "Stretch cotton chinos with a tailored slim leg.", 44.50m, men.Id,
                    ("30","Beige",20,0m), ("32","Beige",15,0m), ("34","Navy",10,1.50m), ("36","Navy",3,1.50m)),
                NewProduct("Men's Denim Jacket",    "Mid-wash rigid denim jacket with chest pockets.", 79.00m, men.Id,
                    ("M","Indigo",8,0m), ("L","Indigo",6,0m), ("XL","Black",5,3.00m)),
                NewProduct("Floral Summer Dress",   "Lightweight viscose midi dress with a floral print.", 54.90m, women.Id,
                    ("XS","Coral",10,0m), ("S","Coral",14,0m), ("M","Coral",16,0m), ("M","Green",9,1.00m), ("L","Green",2,1.00m)),
                NewProduct("Women's Knit Cardigan", "Soft ribbed knit cardigan with mother-of-pearl buttons.", 49.00m, women.Id,
                    ("S","Cream",12,0m), ("M","Cream",11,0m), ("L","Charcoal",7,2.50m)),
                NewProduct("High-Waist Jeans",      "High-rise skinny jeans in comfort-stretch denim.", 59.95m, women.Id,
                    ("26","Blue",13,0m), ("28","Blue",17,0m), ("30","Black",9,2.00m), ("32","Black",4,2.00m)),
                NewProduct("Kids Cotton T-Shirt",   "100% organic cotton tee with a printed motif.", 14.99m, kids.Id,
                    ("4Y","Yellow",30,0m), ("6Y","Yellow",28,0m), ("8Y","Red",22,0m), ("10Y","Red",5,0.50m)),
                NewProduct("Kids Hooded Sweatshirt","Brushed-back fleece hoodie with a kangaroo pocket.", 24.50m, kids.Id,
                    ("4Y","Grey",18,0m), ("6Y","Grey",16,0m), ("8Y","Navy",12,1.00m)),
                NewProduct("Running Sneakers",      "Cushioned mesh running shoes with a rubber outsole.", 89.99m, shoes.Id,
                    ("40","White",10,0m), ("41","White",12,0m), ("42","Black",8,4.00m), ("43","Black",3,4.00m)),
                NewProduct("Leather Chelsea Boots", "Full-grain leather Chelsea boots with elastic side panels.", 129.00m, shoes.Id,
                    ("41","Brown",6,0m), ("42","Brown",5,0m), ("43","Black",4,5.00m)),
                NewProduct("Leather Belt",          "Genuine leather belt with a brushed metal buckle.", 22.00m, acc.Id,
                    ("M","Brown",26,0m), ("L","Brown",21,0m), ("L","Black",19,0m)),
                NewProduct("Wool Scarf",            "Warm lambswool scarf with fringed edges.", 27.50m, acc.Id,
                    ("One Size","Grey",24,0m), ("One Size","Burgundy",14,0m), ("One Size","Navy",2,0m))
            };

            context.Products.AddRange(products);
            await context.SaveChangesAsync();
        }

        // ---- Suppliers ----
        if (!await context.Suppliers.AnyAsync())
        {
            context.Suppliers.AddRange(
                new Supplier { Name = "Nile Textiles Co.",    ContactPerson = "Omar Hassan",  Email = "sales@niletextiles.com",  Phone = "+201122334455", Address = "12 Industrial Zone, Cairo",   IsActive = true },
                new Supplier { Name = "Aegean Garments Ltd.", ContactPerson = "Elena Petrou", Email = "orders@aegeangarments.gr", Phone = "+302101234567", Address = "45 Port Avenue, Thessaloniki", IsActive = true },
                new Supplier { Name = "UrbanStep Footwear",   ContactPerson = "Marco Rossi",  Email = "b2b@urbanstep.it",        Phone = "+390212345678", Address = "8 Via Moda, Milan",           IsActive = true });
            await context.SaveChangesAsync();
        }

        // ---- ProductSuppliers (M:N with payload) ----
        if (!await context.ProductSuppliers.AnyAsync())
        {
            var nile   = await context.Suppliers.FirstAsync(s => s.Name == "Nile Textiles Co.");
            var aegean = await context.Suppliers.FirstAsync(s => s.Name == "Aegean Garments Ltd.");
            var urban  = await context.Suppliers.FirstAsync(s => s.Name == "UrbanStep Footwear");
            var byName = await context.Products.ToDictionaryAsync(p => p.Name, p => p.Id);

            void Link(string product, int supplierId, decimal price, int qty) =>
                context.ProductSuppliers.Add(new ProductSupplier
                {
                    ProductId = byName[product], SupplierId = supplierId,
                    SupplyPrice = price, SuppliedQuantity = qty
                });

            Link("Classic Oxford Shirt",   nile.Id,   22.00m, 200);
            Link("Classic Oxford Shirt",   aegean.Id, 24.50m, 120);
            Link("Slim Fit Chinos",        nile.Id,   26.00m, 150);
            Link("Men's Denim Jacket",     aegean.Id, 48.00m,  80);
            Link("Floral Summer Dress",    aegean.Id, 31.00m, 160);
            Link("Floral Summer Dress",    nile.Id,   29.75m, 100);
            Link("Women's Knit Cardigan",  aegean.Id, 28.00m, 110);
            Link("High-Waist Jeans",       nile.Id,   34.00m, 140);
            Link("Kids Cotton T-Shirt",    nile.Id,    7.50m, 300);
            Link("Kids Hooded Sweatshirt", nile.Id,   13.00m, 180);
            Link("Running Sneakers",       urban.Id,  52.00m,  90);
            Link("Leather Chelsea Boots",  urban.Id,  78.00m,  60);
            Link("Leather Belt",           urban.Id,  11.00m, 220);
            Link("Wool Scarf",             aegean.Id, 15.00m, 130);
            Link("Wool Scarf",             nile.Id,   14.25m, 100);

            await context.SaveChangesAsync();
        }
    }

    private static Product NewProduct(
        string name, string description, decimal price, int categoryId,
        params (string Size, string Color, int Stock, decimal Extra)[] variants)
    {
        var slug = new string(name.Where(char.IsLetterOrDigit).ToArray()).ToUpperInvariant();
        var product = new Product
        {
            Name = name,
            Description = description,
            Price = price,
            CategoryId = categoryId,
            IsActive = true,
            CreatedAt = DateTime.UtcNow
        };

        var i = 1;
        foreach (var v in variants)
        {
            product.ProductVariants.Add(new ProductVariant
            {
                Size = v.Size,
                Color = v.Color,
                StockQuantity = v.Stock,
                AdditionalPrice = v.Extra,
                SKU = $"{(slug.Length > 6 ? slug[..6] : slug)}-{i:D2}-{v.Size}-{v.Color.Replace(" ", string.Empty).ToUpperInvariant()}",
                IsActive = true
            });
            i++;
        }
        return product;
    }
}
```

---

## 9. `Program.cs`

```csharp
using ClothingStore.Data;
using ClothingStore.Models;
using ClothingStore.Services;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

builder.Services
    .AddIdentity<ApplicationUser, IdentityRole>(options =>
    {
        options.Password.RequiredLength = 6;
        options.Password.RequireDigit = true;
        options.Password.RequireLowercase = true;
        options.Password.RequireUppercase = true;
        options.Password.RequireNonAlphanumeric = true;
        options.User.RequireUniqueEmail = true;
        options.Lockout.MaxFailedAccessAttempts = 5;
        options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(5);
    })
    .AddEntityFrameworkStores<ApplicationDbContext>()
    .AddDefaultTokenProviders();

builder.Services.ConfigureApplicationCookie(options =>
{
    options.LoginPath = "/Account/Login";
    options.LogoutPath = "/Account/Logout";
    options.AccessDeniedPath = "/Account/AccessDenied";
});

builder.Services.AddScoped<IFileService, FileService>();
builder.Services.AddScoped<ICartService, CartService>();
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddControllersWithViews();

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();

app.MapControllerRoute(
    name: "areaLike",
    pattern: "Admin/{controller=AdminDashboard}/{action=Index}/{id?}");

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

// Apply migrations and seed data at startup.
using (var scope = app.Services.CreateScope())
{
    await DbInitializer.SeedAsync(scope.ServiceProvider);
}

app.Run();
```

## 10. `appsettings.json`

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=ClothingStoreDb;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
  },
  "Logging": {
    "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" }
  },
  "AllowedHosts": "*"
}
```

> For SQL Server Express use:
> `Server=.\\SQLEXPRESS;Database=ClothingStoreDb;Trusted_Connection=True;TrustServerCertificate=True`
> No secrets are hard-coded in source files; the connection string lives in configuration only.