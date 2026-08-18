# ClothingStore

مشروع متجر ملابس إلكتروني (E-Commerce) مبني بـ **ASP.NET Core MVC** و **.NET 9** و **Entity Framework Core** و **SQL Server** — مادة البرمجة المرئية (Visual Programming).

An online clothing store built with ASP.NET Core MVC, EF Core and SQL Server.

---

## نظرة عامة | Overview

نظام متجر ملابس يبيع خمسة أقسام: **رجالي، نسائي، أطفال، أحذية، إكسسوارات**، مع كتالوج منتجات، سلة مشتريات مخزّنة في قاعدة البيانات، عملية دفع بحسابات على السيرفر، تتبّع حالة الطلب، ولوحة تحكم إدارية مع تقارير.

| الدور | الصلاحيات |
|------|-----------|
| **Admin** | إدارة التصنيفات والمنتجات والمتغيّرات والموردين وربط المنتج بالمورد والطلبات والعملاء والتقارير |
| **Customer** | التسجيل والدخول، تصفّح وبحث وفلترة المنتجات، اختيار المقاس واللون، السلة، الدفع، متابعة طلباته وحالتها |

---

## التقنيات | Tech Stack

| الطبقة | التقنية |
|--------|---------|
| Runtime | .NET 9 |
| Language | C# 13 |
| Web | ASP.NET Core MVC + Razor Views |
| ORM | Entity Framework Core 9 |
| Database | SQL Server (LocalDB / Express) |
| Auth | ASP.NET Core Identity |
| UI | Bootstrap 5, HTML5, CSS3, jQuery Validation |

---

## النماذج العشرة | The 10 Domain Models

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

> جداول ASP.NET Core Identity الداخلية لا تُحسب كنماذج نطاق. الـ ViewModels والـ DTOs مسموحة وليست كيانات EF Core.

---

## العلاقات | Relationships

| النوع | العلاقة | التنفيذ |
|-------|---------|---------|
| **1:1** | `ApplicationUser` ↔ `Cart` | `HasOne().WithOne().HasForeignKey<Cart>()` + فهرس فريد على `ApplicationUserId` |
| **1:N** | `Category` → `Products` | `Products.CategoryId` (Restrict) |
| **1:N** | `Product` → `ProductVariants` | Cascade |
| **1:N** | `Cart` → `CartItems` | Cascade |
| **1:N** | `ApplicationUser` → `Orders` | Restrict (حفظ سجل الطلبات) |
| **1:N** | `Order` → `OrderItems` | Cascade |
| **1:N** | `ProductVariant` → `CartItems` / `OrderItems` | Cascade / Restrict |
| **M:N** | `Product` ↔ `Supplier` | عبر `ProductSupplier` مع بيانات إضافية: `SupplyPrice`, `SuppliedQuantity` وفهرس فريد مركّب |

---

## الميزات | Features

- كتالوج منتجات مع صور ومقاسات وألوان ومخزون وأسعار
- بحث وفلترة على مستوى الصفوف بـ LINQ `Where()`: الاسم، التصنيف، المقاس، اللون، نطاق السعر، التوفّر
- إسقاط على مستوى الأعمدة بـ `.Select()` في كل صفحات القوائم
- تحميل مسبق بـ `.Include()` و `.ThenInclude()` لتجنّب مشكلة N+1
- سلة مشتريات حقيقية مخزّنة في قاعدة البيانات مع التحقق من المخزون
- عملية دفع داخل Transaction: إنشاء الطلب + خصم المخزون + تفريغ السلة معًا أو لا شيء
- الأسعار والمجاميع تُحسب على السيرفر فقط ولا يُثق بأي قيمة من المتصفح
- حالات الطلب: Pending, Confirmed, Processing, Shipped, Delivered, Cancelled
- إدارة كاملة للصور: رفع، عرض، استبدال مع حذف القديم، حذف من القرص
- تحقق من الامتداد ونوع MIME والحجم مع اسم ملف فريد آمن
- CRUD كامل لكل الكيانات الإدارية
- لوحة تحكم للأدمن + تقارير: الإيرادات، المنتجات الأكثر بيعًا، المخزون المنخفض، المبيعات بالتاريخ والتصنيف
- لوحة تحكم للعميل
- واجهة Bootstrap 5 متجاوبة مع Partial Views و Tag Helpers و ViewBag/ViewData
- تحقق من المدخلات على السيرفر والعميل بـ Data Annotations
- حماية Anti-forgery والتحقق من ملكية البيانات

---

## التشغيل السريع | Quick Start

```bash
git clone https://github.com/bdalmtyahmdalbkary-max/ClothingStore.git
cd ClothingStore

dotnet restore
dotnet build

dotnet tool install --global dotnet-ef      # أول مرة فقط
dotnet ef database update

dotnet run
```

ثم افتح الرابط الذي يظهر في الطرفية (مثل `https://localhost:7183`).

**سلسلة الاتصال** في `appsettings.json`:

```json
"DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=ClothingStoreDb;Trusted_Connection=True;TrustServerCertificate=True"
```

الشرح الكامل خطوة بخطوة في `docs/SetupGuide.md`.

---

## الحسابات الافتراضية | Default Accounts

تُنشأ تلقائيًا عند أول تشغيل عبر `DbInitializer`:

| الدور | البريد | كلمة المرور |
|------|--------|-------------|
| Admin | `admin@clothingstore.com` | `Admin@123` |
| Customer | `customer@clothingstore.com` | `Customer@123` |

> ⚠️ للاستخدام الأكاديمي والتجريبي فقط — غيّرها قبل أي نشر حقيقي.

---

## البيانات الأولية | Seed Data

- الأدوار: `Admin`, `Customer`
- مستخدمان بكلمات مرور مُشفّرة عبر Identity
- 5 تصنيفات: Men, Women, Kids, Shoes, Accessories
- 12 منتج ملابس واقعي
- متغيّرات متعددة لكل منتج (مقاسات وألوان ومخزون و SKU)
- 3 موردين
- 15 علاقة منتج-مورد بأسعار توريد مختلفة

البيانات تُزرع بشكل غير تكراري (idempotent) — إعادة التشغيل لا تُكرّرها.

---

## بنية المشروع | Project Structure

```
ClothingStore/
├─ Controllers/          # الكنترولرات + مجلد Admin
├─ Data/                 # ApplicationDbContext + DbInitializer
├─ Models/               # النماذج العشرة فقط
├─ ViewModels/           # ليست كيانات قاعدة بيانات
├─ Services/             # FileService, CartService, OrderService
├─ Views/                # Razor Views + Shared partials
├─ wwwroot/uploads/      # products, categories
├─ Migrations/
└─ Program.cs
```

---

## التوثيق | Documentation

| الملف | المحتوى |
|-------|---------|
| `DOCUMENTATION.md` | التوثيق الكامل بـ 29 قسمًا مع قائمة التحقق النهائية |
| `docs/DatabaseDesign.md` | مخطط الجداول + الكود المرجعي الكامل للكيانات و `ApplicationDbContext` والخدمات والبيانات الأولية |
| `docs/ClassDiagram.mmd` | مخطط الفئات بصيغة Mermaid مع المفاتيح والعلاقات |
| `docs/SetupGuide.md` | خطوات الإنشاء والبناء والهجرات والتشغيل + حل المشاكل |
| `docs/UserGuide.md` | دليل المستخدم خطوة بخطوة للأدمن والعميل |

---

## ملاحظات أمنية | Security Notes

- كلمات المرور مخزّنة كـ hash عبر ASP.NET Core Identity فقط — لا نص صريح إطلاقًا
- التصاريح مفروضة بـ `[Authorize]` و `[Authorize(Roles = "...")]` على مستوى الكنترولر لا بإخفاء الروابط
- العميل لا يرى إلا طلباته: التحقق من الملكية في الاستعلام نفسه
- الأسعار والمجاميع تُحسب من قاعدة البيانات ولا تُقرأ من الطلب
- رفع الملفات محمي: قائمة امتدادات وأنواع MIME مسموحة + حد للحجم + اسم مولّد بـ Guid
- لا أسرار مكتوبة في الكود — سلسلة الاتصال في الإعدادات، ويُنصح بـ `dotnet user-secrets` أثناء التطوير

---

## الترخيص | License

مشروع أكاديمي لمادة البرمجة المرئية. الاستخدام التعليمي مسموح.