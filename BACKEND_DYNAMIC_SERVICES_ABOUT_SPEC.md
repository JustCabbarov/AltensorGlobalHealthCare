du  # Backend Developer Texniki Tapşırıq (Spec): Dinamik `Services` və `About Us` Arxitekturası

> **Məqsəd:** Hazırda frontend-də statik (`src/data/services.js`, `src/data/navigation.js`, `src/pages/AboutPage.jsx`) olan **Services** (3 səviyyəli ZagrebMed modeli: Kateqoriya → Alt-kateqoriya → Prosedur Detail) və **About Us** (əsas səhifə + 5 alt-səhifə) bölmələrini mövcud **.NET 8 Clean Architecture + PostgreSQL** arxitekturası üzərindən **100% dinamik və Admin Paneldən idarə olunan** hala gətirmək.

---

## 1. Mövcud Backend Vəziyyətinin Xülasəsi

Layihədə baza infrastruktur artıq qurulub, lakin ZagrebMed-in real funksionallığını qarşılamaq üçün bir sıra boşluqlar var:

| Mövcud olanlar | Çatışmayan / Yenilənməli hissələr |
|---|---|
| `ServiceCategory` (`ParentId`, `SubCategories`, `Services`) | `ShowInHeaderNav`, `ShowOnHomePage` flag-ları yoxdur; `Slug` qlobal unique-dir (müxtəlif kateqoriyalar altında eyni alt-kateqoriya slug-u, məs. `examination` yaratmaq olmur). |
| `MedicalService` (`About`, `Preparation`, `Steps`, `Precautions`, `Result`, `ClinicServices`) | `Candidate` (Az/En/Ru), `HeroImageUrl`, `TreatmentPackageNote`, `RelatedPackageId`, `PromoBannerUrl` sahələri yoxdur. |
| `ClinicService` (Klinika + Qiymət əlaqəsi) | `DELETE` endpoint-i yoxdur; `CategoryDto.Services`-də `StartingPrice` hesablanmır. |
| `Doctor` (yalnız `ClinicId`-yə bağlıdır) | **Həkim ↔ Prosedur (Many-to-Many)** əlaqəsi yoxdur (`DoctorMedicalService`). Prosedur və kateqoriya səhifələrində aidiyyəti həkimləri qaytarmaq olmur. |
| `FaqItem` (yalnız `Category` string) | Prosedur detail səhifəsinə bağlı FAQ (`MedicalServiceId`) yoxdur. `AdminService.CreateFaqAsync` yalnız `Az` sahəsini yazır (`En`/`Ru` yazılmır). |
| `Review` (`ClinicId`, `DoctorId`) | Prosedura bağlı rəy (`MedicalServiceId`) yoxdur. |
| `CmsPage` (`Slug`, `TitleAz/En/Ru`, `HeadingAz/En/Ru`, `ContentAz/En/Ru`) | `ParentSlug`, `ShowInMenu`, `DisplayOrder`, `PageType`, `SubtitleAz/En/Ru` yoxdur. `AdminService.UpsertCmsPageAsync` yalnız `Az` dillərini saxlayır, `En`/`Ru`-nu ötürür! `GET /api/admin/pages` və `DELETE` yoxdur. |
| `ContactMessage` (`POST /api/public/contact`) | Admin tərəfdən gələn mesajları oxumaq və "cavablandı" işarələmək üçün endpoint yoxdur. |
| About Us struktur blokları | **Mission / Value Pillars (6 kart)**, **Team Members (Koordinatorlar)** və **How It Works Steps (6 addımlı akkordeon)** üçün entity və CRUD endpoint-ləri yoxdur. |

---

## 2. HİSSƏ A — Dinamik `Services` Modulu (3 Səviyyəli Struktur)

ZagrebMed URL və biznes modeli:
1. **Ümumi Kataloq:** `/en/services` → Bütün aktiv kateqoriyalar, alt-kateqoriyalar və prosedurlar (3 səviyyəli ağac).
2. **Header Dropdown (2 səviyyə):** Yalnız `ShowInHeaderNav = true` olan ana kateqoriyalar + onların alt-kateqoriyaları.
3. **Ana Kateqoriya Səhifəsi:** `/en/services/:categorySlug` (məs: `/en/services/dentistry`) → Alt-kateqoriyalar + prosedurlar + əlaqəli **Klinikalar** + əlaqəli **Həkimlər** + **Pasient Rəyləri**.
4. **Alt-Kateqoriya Səhifəsi:** `/en/services/:categorySlug/:subSlug` (məs: `/en/services/dentistry/dental-implants`) → Alt-kateqoriyanın prosedurları + əlaqəli **Klinikalar** + **Həkimlər** + **Rəylər**.
5. **Prosedur Detail Səhifəsi:** `/en/services/:categorySlug/:subSlug/:procedureSlug` (məs: `/en/services/dentistry/dental-implants/dental-implants`) → Başlıq, `Starting from €...`, `About`, `HeroImage`, `Candidate`, `Preparation`, `Treatment (Steps)`, `Result`, `Precautions`, `Treatment package`, `Traveling from abroad?` (bağlı `TreatmentPackage` promo bloku), **Klinikalar (+ qiymətlər)**, **Həkimlər**, **Rəylər**, **Prosedur F.A.Q.-ları**.

### 2.1 Domain Entity Dəyişiklikləri (`AltensorGlobalHealthCare.Domain/Entities/CatalogEntities.cs`)

#### A) `ServiceCategory` — əlavə ediləcək sahələr:
```csharp
public bool ShowInHeaderNav { get; set; } = true;   // Header SERVICES dropdown-da görünsünmü?
public bool ShowOnHomePage { get; set; } = false;   // Ana səhifə ServicesSection-da görünsünmü?
public string? MetaTitleAz { get; set; }
public string? MetaTitleEn { get; set; }
public string? MetaTitleRu { get; set; }
public string? MetaDescriptionAz { get; set; }
public string? MetaDescriptionEn { get; set; }
public string? MetaDescriptionRu { get; set; }
```
> **Vacib DB/Index dəyişikliyi (`EntityConfigurations.cs`):**
> Hazırda `ServiceCategoryConfiguration`-da `builder.HasIndex(c => c.Slug).IsUnique();` var. ZagrebMed-də `examination` kimi alt-kateqoriyalar həm `dentistry/examination`, həm `orthopaedics/examination`, həm də `plastic-surgery/examination` altında mövcuddur.
> Buna görə unikal indeks **`(ParentId, Slug)`** üzərindən qurulmalıdır (PostgreSQL-də `ParentId IS NULL` halları üçün filtered unique index və ya `AreNullsDistinct(false)`).

#### B) `MedicalService` — əlavə ediləcək sahələr:
```csharp
// ZagrebMed-dəki "Candidate" bölməsi
public string? CandidateAz { get; set; }
public string? CandidateEn { get; set; }
public string? CandidateRu { get; set; }

// Prosedur səhifəsindəki əsas şəkil (About altında)
public string? HeroImageUrl { get; set; }

// Opsional "Treatment package" mətn bloku
public string? PackageInfoAz { get; set; }
public string? PackageInfoEn { get; set; }
public string? PackageInfoRu { get; set; }

// "Traveling from abroad?" cross-sell promo bloku üçün All-in-one paketə link
public Guid? RelatedPackageId { get; set; }
public virtual TreatmentPackage? RelatedPackage { get; set; }
public string? PromoBannerUrl { get; set; }

// Əlaqələr (Navigation properties)
public virtual ICollection<DoctorMedicalService> DoctorServices { get; set; } = new List<DoctorMedicalService>();
public virtual ICollection<FaqItem> Faqs { get; set; } = new List<FaqItem>();
public virtual ICollection<Review> Reviews { get; set; } = new List<Review>();
```

#### C) Yeni Join Entity: `DoctorMedicalService`
Həkimləri konkret prosedurlara bağlamaq üçün (`CatalogEntities.cs`):
```csharp
public class DoctorMedicalService : BaseEntity, IAuditableEntity
{
    public Guid DoctorId { get; set; }
    public virtual Doctor Doctor { get; set; } = null!;

    public Guid MedicalServiceId { get; set; }
    public virtual MedicalService MedicalService { get; set; } = null!;

    public int DisplayOrder { get; set; }
    public DateTime CreatedAtUtc { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAtUtc { get; set; }
}
```
* `EntityConfigurations.cs`: Composite unique index `(DoctorId, MedicalServiceId)`, Cascade delete.
* `Doctor` entity-sinə `public virtual ICollection<DoctorMedicalService> DoctorServices { get; set; } = new List<DoctorMedicalService>();` əlavə olunsun.

#### D) `FaqItem` və `Review` (`ContentEntities.cs`):
* `FaqItem`-ə əlavə et:
  ```csharp
  public Guid? MedicalServiceId { get; set; }
  public virtual MedicalService? MedicalService { get; set; }
  public Guid? ServiceCategoryId { get; set; }
  public virtual ServiceCategory? ServiceCategory { get; set; }
  ```
  *(Ümumi sayt FAQ-ları üçün hər ikisi `null` qalır; prosedur detail FAQ-ları üçün `MedicalServiceId` doldurulur.)*
* `Review`-a əlavə et:
  ```csharp
  public Guid? MedicalServiceId { get; set; }
  public virtual MedicalService? MedicalService { get; set; }
  ```

### 2.2 Public API Yeniləmələri (`PublicController.cs` & `PublicPortalService.cs`)

| Endpoint | Dəyişiklik / Yeni Cavab Strukturu |
|---|---|
| `GET /api/public/categories?headerOnly=false&homeOnly=false` | `CategoryDto`-ya `ParentId`, `ShowInHeaderNav`, `ShowOnHomePage` əlavə et. `Services` içində `StartingPrice` və `Currency` (aktiv `ClinicServices`-dən minimum qiymət) hesablanıb qaytarılsın. `headerOnly=true` göndərildikdə yalnız `ShowInHeaderNav == true` ana kateqoriyalar + alt-kateqoriyaları qayıtsın. |
| `GET /api/public/categories/{categorySlug}` | Cavab `CategoryDetailDto` olsun: kateqoriyanın özü + `SubCategories` (hər birinin `Services`-i ilə) + bu kateqoriya/alt-kateqoriyaların prosedurlarını icra edən **unikal `Clinics`**, **unikal `Doctors`** və əlaqəli **`Reviews`**. |
| `GET /api/public/categories/{categorySlug}/{subSlug}` *(YENİ)* | Alt-kateqoriya səhifəsi üçün: `ParentCategorySlug`, `ParentCategoryTitle`, alt-kateqoriyanın `Services` siyahısı + əlaqəli `Clinics`, `Doctors`, `Reviews`. |
| `GET /api/public/services/{slug}` | `MedicalServiceDetailDto`-nu genişləndir: `ParentCategoryId`, `ParentCategorySlug`, `ParentCategoryName`, `CategorySlug`, `Candidate`, `HeroImageUrl`, `PackageInfo`, `PromoBannerUrl`, `RelatedPackage` (`TreatmentPackageDto?`), `AvailableClinics` (`ClinicPriceDto[]` + `ClinicCoverUrl`, `ShortDescription`), `AvailableDoctors` (`DoctorDto[]`), `Reviews` (`ReviewDto[]`), `Faqs` (`FaqItemDto[]`). |
| `GET /api/public/clinics` | `ClinicSummaryDto`-ya `Description` (lokalizasiya olunmuş) əlavə et (həm Clinics səhifəsində, həm About Us Medical Partners karuselində istifadə olunacaq). |

### 2.3 Admin API Yeniləmələri (`AdminController.cs` & `AdminService.cs`)

> **Vacib Qayda:** Admin Panel redaktə zamanı **bütün 3 dili (`Az`, `En`, `Ru`) eyni vaxtda** görməlidir və həm aktiv, həm də deaktiv (`IsActive = false`) qeydləri görməlidir. Ona görə Admin üçün `/public/*` deyil, xüsusi `/api/admin/*` GET endpoint-ləri lazımdır.

| Method & Route | Məqsəd |
|---|---|
| `GET /api/admin/categories` *(YENİ)* | Bütün kateqoriya və alt-kateqoriyaları iyerarxik formada, **bütün 3 dildə** (`TitleAz/En/Ru`, `DescriptionAz/En/Ru`, `ParentId`, `ShowInHeaderNav`, `ShowOnHomePage`, `IsActive`, `DisplayOrder`, `ServicesCount`) qaytarır. |
| `POST /api/admin/categories` & `PUT /api/admin/categories/{id}` | Mövcud DTO-ya `ShowInHeaderNav`, `ShowOnHomePage` və meta sahələrini əlavə et. `ParentId` özü-özünə (circular reference) bərabər ola bilməz validasiyası əlavə et. |
| `GET /api/admin/services?categoryId=&search=` *(YENİ)* | Bütün prosedurların siyahısı (kateqoriya + alt-kateqoriya adı, `ClinicsCount`, `DoctorsCount`, `StartingPrice`, `IsActive`, `IsMostSearched`). |
| `GET /api/admin/services/{id}` *(YENİ)* | Tək prosedurun redaktə üçün tam detalları (`Title/About/Candidate/Preparation/Steps/Precautions/Result/PackageInfo` 3 dildə, `HeroImageUrl`, `PromoBannerUrl`, `RelatedPackageId`, bağlı `ClinicPrices[]`, bağlı `DoctorIds[]`, bağlı `Faqs[]`). |
| `POST /api/admin/services` & `PUT /api/admin/services/{id}` | Yeni sahələri (`CandidateAz/En/Ru`, `PackageInfoAz/En/Ru`, `RelatedPackageId`) qəbul edib saxlasın. |
| `POST /api/admin/services/{id}/hero-image` *(YENİ)* | Prosedur əsas şəklini `wwwroot/uploads/services/heroes` qovluğuna yükləyir. |
| `POST /api/admin/services/{id}/promo-banner` *(YENİ)* | "Traveling from abroad?" promo banner şəklini yükləyir. |
| `POST /api/admin/services/price` *(Mövcud)* | Klinika + Prosedur qiyməti (`PriceFrom`, `Currency`, `IsActive`) əlavə/yenilə. |
| `DELETE /api/admin/services/{serviceId}/clinics/{clinicId}` *(YENİ)* | Prosedurdan klinika qiymətini silmək. |
| `PUT /api/admin/services/{serviceId}/doctors` *(YENİ)* | Body: `{ "doctorIds": ["guid1", "guid2"] }` — Proseduru icra edən həkimləri sinxronlaşdırır (`DoctorMedicalService`). |
| `GET /api/admin/faq?medicalServiceId=` *(YENİ)* | Ümumi və ya konkret prosedura aid FAQ-ları 3 dildə qaytarır. |
| `POST /api/admin/faq` & `PUT /api/admin/faq/{id}` *(Yenilə)* | **3 dildə** (`QuestionAz/En/Ru`, `AnswerAz/En/Ru`, `Category`, `MedicalServiceId`, `DisplayOrder`, `IsActive`) qəbul etsin (hazırda yalnız `Az` saxlayır!). |

---

## 3. HİSSƏ B — Dinamik `About Us` Modulu (CMS + Strukturlaşdırılmış Bloklar)

ZagrebMed-in `/en/about-us` və 5 alt-səhifəsi:
1. `/en/about-us` (Əsas səhifə):
   * Intro (`Heading` + `Content`)
   * **Mission Banner** (`MissionTitle`, `MissionText`, badge)
   * **Value Pillars** (6 kart: `Easy to use`, `Supported`, `Customized`, `Protected`, `Without added costs`, `Accessible`)
   * **Team Section** (Komanda üzvləri: foto, ad, bio, sitat, email, telefon)
   * **Medical Partners Carousel** (mövcud `Clinics` cədvəlindən `LogoUrl` + `Description`)
   * **How It Works Accordion** (6 addım: `1. Send inquiry` ... `6. Your opinion matters to us`)
2. `/en/about-us/how-it-works` — Eyni 6 addımlı `How It Works` akkordeonu + opsional intro mətn.
3. `/en/about-us/airline-partner` — Dinamik CMS səhifəsi (rich-text/HTML).
4. `/en/about-us/obzor-holidays-travel-partner` — Dinamik CMS səhifəsi (rich-text/HTML).
5. `/en/about-us/official-editorial-partner` — Dinamik CMS səhifəsi (rich-text/HTML).
6. `/en/about-us/contact` — Əlaqə forması (`POST /api/public/contact`) + Dinamik Koordinator/Əlaqə kartı (foto, ad, vəzifə, mətn, telefon, WhatsApp, sosial şəbəkə linkləri).

### 3.1 Domain Entity Dəyişiklikləri (`AltensorGlobalHealthCare.Domain/Entities/ContentEntities.cs`)

#### A) `CmsPage` — yeniləmə:
```csharp
public class CmsPage : BaseEntity, IAuditableEntity
{
    public string Slug { get; set; } = string.Empty;        // about-us, how-it-works, airline-partner, ...
    public string? ParentSlug { get; set; }                 // "about-us" -> About Us menyu/sidebar-da görünsün
    public string PageType { get; set; } = "Standard";      // "AboutOverview" | "HowItWorks" | "Contact" | "Standard"

    public string TitleAz { get; set; } = string.Empty;
    public string? TitleEn { get; set; }
    public string? TitleRu { get; set; }

    public string? HeadingAz { get; set; }
    public string? HeadingEn { get; set; }
    public string? HeadingRu { get; set; }

    public string? SubtitleAz { get; set; }
    public string? SubtitleEn { get; set; }
    public string? SubtitleRu { get; set; }

    public string ContentAz { get; set; } = string.Empty;
    public string? ContentEn { get; set; }
    public string? ContentRu { get; set; }

    // About Overview üçün Mission Banner (yalnız about-us səhifəsində istifadə olunur)
    public string? MissionTitleAz { get; set; }
    public string? MissionTitleEn { get; set; }
    public string? MissionTitleRu { get; set; }
    public string? MissionTextAz { get; set; }
    public string? MissionTextEn { get; set; }
    public string? MissionTextRu { get; set; }

    public string? HeroImageUrl { get; set; }
    public bool ShowInMenu { get; set; } = true;
    public int DisplayOrder { get; set; }
    public bool IsPublished { get; set; } = true;

    public DateTime CreatedAtUtc { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAtUtc { get; set; }
}
```

#### B) Yeni Entity: `AboutPillar` (6 dəyər kartı)
```csharp
public class AboutPillar : BaseEntity, IAuditableEntity
{
    public string TitleAz { get; set; } = string.Empty;
    public string? TitleEn { get; set; }
    public string? TitleRu { get; set; }

    public string DescriptionAz { get; set; } = string.Empty;
    public string? DescriptionEn { get; set; }
    public string? DescriptionRu { get; set; }

    public string? IconKey { get; set; }
    public int DisplayOrder { get; set; }
    public bool IsActive { get; set; } = true;

    public DateTime CreatedAtUtc { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAtUtc { get; set; }
}
```

#### C) Yeni Entity: `TeamMember` (About Us Team + Contact Coordinator kartı)
```csharp
public class TeamMember : BaseEntity, IAuditableEntity, ISoftDelete
{
    public string FullName { get; set; } = string.Empty;
    public string? RoleAz { get; set; }
    public string? RoleEn { get; set; }
    public string? RoleRu { get; set; }

    public string? BioAz { get; set; }
    public string? BioEn { get; set; }
    public string? BioRu { get; set; }

    public string? QuoteAz { get; set; }
    public string? QuoteEn { get; set; }
    public string? QuoteRu { get; set; }

    public string? Email { get; set; }
    public string? Phone { get; set; }
    public string? WhatsAppUrl { get; set; }
    public string? PhotoUrl { get; set; }

    public bool IsPrimaryCoordinator { get; set; } // Contact səhifəsində və CTA bannerlərdə göstərilən əsas koordinator
    public int DisplayOrder { get; set; }
    public bool IsActive { get; set; } = true;

    public DateTime CreatedAtUtc { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAtUtc { get; set; }
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAtUtc { get; set; }
}
```

#### D) Yeni Entity: `HowItWorksStep` (6 addımlı akkordeon)
```csharp
public class HowItWorksStep : BaseEntity, IAuditableEntity
{
    public int StepNumber { get; set; }
    public string TitleAz { get; set; } = string.Empty;
    public string? TitleEn { get; set; }
    public string? TitleRu { get; set; }

    public string ContentAz { get; set; } = string.Empty; // HTML / rich text dəstəyi
    public string? ContentEn { get; set; }
    public string? ContentRu { get; set; }

    public string? CtaLabelAz { get; set; }
    public string? CtaLabelEn { get; set; }
    public string? CtaLabelRu { get; set; }
    public string? CtaUrl { get; set; }

    public int DisplayOrder { get; set; }
    public bool IsActive { get; set; } = true;

    public DateTime CreatedAtUtc { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAtUtc { get; set; }
}
```

### 3.2 About Us Public API Endpoint-ləri (`PublicController.cs`)

| Method & Route | Məqsəd |
|---|---|
| `GET /api/public/about-us` *(YENİ — birləşdirilmiş cavab)* | Tək sorğu ilə `/en/about-us` səhifəsi üçün hər şeyi qaytarır: `Page` (`CmsPageDto` + Mission), `SubPages` (sidebar & header dropdown menyusu üçün slug+title list), `Pillars[]`, `TeamMembers[]`, `HowItWorksSteps[]`, `PrimaryCoordinator` (`TeamMemberDto?`). |
| `GET /api/public/pages?parentSlug=about-us` *(YENİ)* | Header-dəki `ABOUT US` dropdown menyusunu və sol sidebar-ı dinamik doldurmaq üçün (`Slug`, `Title`, `PageType`, `DisplayOrder`). |
| `GET /api/public/pages/{slug}` *(Mövcud — yenilə)* | `Subtitle`, `MissionTitle`, `MissionText`, `HeroImageUrl`, `PageType` sahələrini də qaytarsın. |
| `GET /api/public/how-it-works` *(YENİ)* | `Page` (`how-it-works` CMS səhifəsi) + `Steps[]` (`HowItWorksStepDto[]`). |
| `POST /api/public/contact` *(Mövcud)* | Əlaqə mesajını `ContactMessages` cədvəlinə yazır + (opsional) `INotificationDispatcher` ilə koordinatora Telegram/Email bildirişi göndərir. |

### 3.3 About Us Admin API Endpoint-ləri (`AdminController.cs`)

| Method & Route | Məqsəd |
|---|---|
| `GET /api/admin/pages` | Bütün CMS səhifələri (3 dildə tam sahələr + `IsPublished`, `ShowInMenu`, `ParentSlug`, `DisplayOrder`). |
| `GET /api/admin/pages/{slug}` | Tək CMS səhifəsinin 3 dildə tam məlumatı. |
| `POST /api/admin/pages` *(Yenilə)* | **Multilingual DTO (`UpsertCmsPageRequestDto`)** qəbul etsin — `Az`, `En`, `Ru` bütün sahələri saxlasın! |
| `DELETE /api/admin/pages/{slug}` | Dinamik yaradılmış alt-səhifəni silmək (`about-us` və `contact` kimi sistem səhifələri silinmədən qoruna bilər). |
| `GET/POST/PUT/DELETE /api/admin/about/pillars` | 6 value pillar kartının 3 dildə tam CRUD-u. |
| `GET/POST/PUT/DELETE /api/admin/about/team` + `POST /api/admin/about/team/{id}/photo` | Komanda üzvlərinin 3 dildə CRUD-u + portret şəkli yükləmə (`wwwroot/uploads/team`). |
| `GET/POST/PUT/DELETE /api/admin/about/how-it-works` | `How It Works` addımlarının 3 dildə CRUD-u. |
| `GET /api/admin/contact-messages?isHandled=` & `PATCH /api/admin/contact-messages/{id}/handle` | Contact səhifəsindən gələn mesajları görmək və cavablandı işarələmək. |

---

## 4. Database, Repository & Seed Tapşırıqları

1. **`ApplicationDbContext.cs`:**
   * Yeni `DbSet`-lər əlavə et: `DoctorMedicalServices`, `AboutPillars`, `TeamMembers`, `HowItWorksSteps`.
2. **`EntityConfigurations.cs`:**
   * `ServiceCategory`: unikal indeksi `(ParentId, Slug)` olaraq yenilə.
   * `DoctorMedicalService`, `AboutPillar`, `TeamMember`, `HowItWorksStep` konfiqurasiyalarını əlavə et.
   * `FaqItem.MedicalServiceId`, `Review.MedicalServiceId`, `MedicalService.RelatedPackageId` üçün `DeleteBehavior.SetNull` təyin et.
3. **`SpecificRepositories.cs`:**
   * `ServiceCategoryRepository.GetHierarchyAsync`: `.ThenInclude(s => s.ClinicServices.Where(cs => cs.IsActive))` əlavə et ki, qiymətlər ("Starting from") gəlsin.
   * `MedicalServiceRepository.GetBySlugWithClinicsAsync`: əlavə include-lar:
     * `.Include(s => s.Category).ThenInclude(c => c.Parent)`
     * `.Include(s => s.ClinicServices.Where(cs => cs.IsActive)).ThenInclude(cs => cs.Clinic)`
     * `.Include(s => s.DoctorServices).ThenInclude(ds => ds.Doctor).ThenInclude(d => d.Clinic)`
     * `.Include(s => s.Faqs.Where(f => f.IsActive))`
     * `.Include(s => s.Reviews.Where(r => r.IsPublished))`
     * `.Include(s => s.RelatedPackage)`
4. **`IUnitOfWork` & `UnitOfWork.cs`:** Yeni repository-ləri qeydiyyatdan keçir.
5. **Migration:** EF Core migration yarat (`AddDynamicServicesAndAboutUs`) və `Program.cs`-dəki `EnsureCreatedAsync()` əvəzinə production-a uyğun `MigrateAsync()` strategiyasını nəzərdən keçir.
6. **`DatabaseSeeder.cs`:**
   * Mövcud 4 kateqoriya/xidmətə əlavə olaraq ZagrebMed nümunəsinə uyğun `Dentistry → Dental Implants → Dental Implants` (və `Orthopaedics → Knee → Total Knee Replacement`) üçün `Candidate`, `ClinicService`, `DoctorMedicalService`, `FaqItem` seed dataları əlavə et.
   * `CmsPages` seed-inə `about-us` (Mission ilə), `how-it-works`, `airline-partner`, `obzor-holidays-travel-partner`, `official-editorial-partner`, `contact` səhifələrini (`ParentSlug = "about-us"`) 3 dildə əlavə et.
   * 6 `AboutPillar`, 1–2 `TeamMember` (Ivana Šajn `IsPrimaryCoordinator = true`), və 6 `HowItWorksStep` seed datası əlavə et.

---

## 5. Yoxlama Siyahısı (Acceptance Criteria)

- [ ] Admin Paneldən ana kateqoriya (məs: `Dentistry`), onun altında alt-kateqoriya (`Dental Implants`), onun altında prosedur (`Dental Implants`), prosedura aid klinika qiymətləri, həkimlər və FAQ-lar yaradıla bilir.
- [ ] Müxtəlif ana kateqoriyalar altında eyni slug-lu alt-kateqoriya (`dentistry/examination`, `orthopaedics/examination`) xətasız yaradıla bilir.
- [ ] `GET /api/public/services/{slug}` prosedurun bütün detallarını (`About`, `Candidate`, `Preparation`, `Steps`, `Result`, `Precautions`, `StartingPrice`, `AvailableClinics`, `AvailableDoctors`, `Reviews`, `Faqs`, `RelatedPackage`) seçilmiş dildə (`?lang=az|en|ru` və ya `Accept-Language`) qaytarır.
- [ ] `GET /api/public/categories/{categorySlug}` və `GET /api/public/categories/{categorySlug}/{subSlug}` alt-kateqoriyaları, prosedurları, əlaqəli klinikaları, həkimləri və rəyləri qaytarır.
- [ ] `GET /api/public/about-us` və `GET /api/public/pages/{slug}` bütün About Us kontentini, menyu elementlərini, 6 pillar-ı, komanda üzvlərini və 6 `How it works` addımını dinamik qaytarır.
- [ ] Bütün Admin `POST`/`PUT` endpoint-ləri **3 dili (`Az`, `En`, `Ru`)** itkisiz saxlayır.
