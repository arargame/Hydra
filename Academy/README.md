# Hydra Academy

Hydra ekosisteminin (Core → WebApi → RazorClassLibrary → referans uygulama Tentacle)
mimarisini, tasarım kararlarını ve şu anki olgunluk seviyesini belgeleyen, bir kitap
gibi ilerleyen doküman seti.

**Neden "Academy"?** Bu klasör bir API referansı değil. Amaç, ekibe yeni katılan
birinin (ya da altı ay sonra buraya dönen bizim) "bu neden böyle yapılmış" sorusuna
kod okumadan cevap bulabilmesi. Her bölüm gerçek koda referans verir, uydurma örnek
kullanmaz — bir iddia varsa yanında dosya yolu ve satırı vardır.

**Nasıl okunmalı?** Sırayla. Bölüm 1 "ne var" sorusunu cevaplıyor, Bölüm 2 "nasıl
çalışıyor" sorusunu, Bölüm 3 tek bir alt sistemi mercek altına alıp puanlıyor, Bölüm 4
öğrenilenleri sıfırdan bir örnek üzerinde uyguluyor, Bölüm 5 ise tek bir özelliği
(yetkilendirme) katman katman değil dikey olarak, core'dan ekrana kadar izliyor.

Her bölümün sonunda ⭐ **İleride Yapılacaklar** başlığı var — bugün doğru olan ama
gelecekte gözden geçirilmesi gereken kararlar orada toplanıyor. Bu doküman seti canlı;
mimari değiştikçe güncellenecek, eskiyen iddialar silinecek.

---

## Bölüm 1 — Mimari (Ne var, hangi katman ne iş yapıyor)

| # | Doküman | İçerik |
|---|---|---|
| 1.1 | [01-Architecture/01-hydra-core.md](01-Architecture/01-hydra-core.md) | Çekirdek DLL: `BaseObject`, `Repository<T>`/`Service<T>`, DAL, DTO/`ViewDTO`/`TableDTO` sözleşmesi, Filter sistemi |
| 1.2 | [01-Architecture/02-hydra-webapi.md](01-Architecture/02-hydra-webapi.md) | Genel REST katmanı: `MainController<T>`, DI kayıtları, generic CRUD endpoint'leri |
| 1.3 | [01-Architecture/03-hydra-razorclasslibrary.md](01-Architecture/03-hydra-razorclasslibrary.md) | Blazor component kiti: generic CRUD view'ları, `ApiClient<T>`, `LookupService`, theming |
| 1.4 | [01-Architecture/04-tentacle-reference-app.md](01-Architecture/04-tentacle-reference-app.md) | Tentacle referans uygulaması: Hydra'yı gerçek bir problemde (iş takibi) nasıl kullandığımız |

## Bölüm 2 — Çekirdek Sistemler (Nasıl çalışıyor, derinlemesine)

| # | Doküman | İçerik |
|---|---|---|
| 2.1 | [02-Core-Systems/01-table-dto-and-statelessness.md](02-Core-Systems/01-table-dto-and-statelessness.md) | `TableDTO`'nun backend↔frontend arasında taşınma hikayesi; bu mimarinin adı, stateless doğası |
| 2.2 | [02-Core-Systems/02-components-and-theming.md](02-Core-Systems/02-components-and-theming.md) | Bir Blazor component'i nasıl çalışır; HTML/CSS'i dışarıdan enjekte etme yolları |
| 2.3 | [02-Core-Systems/03-journey-of-a-value.md](02-Core-Systems/03-journey-of-a-value.md) | *A Journey of a Value* — bir filtre kutusuna yazılan `"a"` harfinin SQL `WHERE`'e kadar giden ve geri dönen tam yolculuğu |
| 2.4 | [02-Core-Systems/04-service-and-repository-architecture.md](02-Core-Systems/04-service-and-repository-architecture.md) | `Service<T>` ve `Repository<T>` Mimarisi: Generic DAL, CQRS partial ayrışması, derin Change Tracking & Audit Logging, Unit of Work, LRU Cache ve DI Lazy Factory |
| 2.5 | [02-Core-Systems/05-validation-and-secure-error-handling.md](02-Core-Systems/05-validation-and-secure-error-handling.md) | Uçtan uca validasyon ve güvenli hata yönetimi: çok katmanlı doğrulama, CWE-209 güvenlik kalkanı, `ValidationManager`, `IValidatableObject` ve Blazor form motoru |
| 2.6 | [02-Core-Systems/06-create-story-lifecycle.md](02-Core-Systems/06-create-story-lifecycle.md) | *Create Story* — Bir varlığın Blazor UI formundan SQL Server'a, oradan response zarfı ile arayüze dönüşüne kadarki uçtan uca yaşam döngüsü ve sahte hata (false failure) post-mortemi |

## Bölüm 3 — Alt Sistem İncelemesi: File Management

| # | Doküman | İçerik |
|---|---|---|
| 3.1 | [03-FileManagement-Review/01-current-state-audit.md](03-FileManagement-Review/01-current-state-audit.md) | Mevcut dosya işleme kodunun tam envanteri, 10 üzerinden puan, `Hydra.FileManagement` olarak ayrıştırma önerisi |

## Bölüm 4 — Örnek Proje Kitabı: Product Kataloğu

Product / ProductCategory / ProductImage (CustomFile) / ProductOwner (SystemUser) /
Role / Permission / Log — `BaseObject` üzerinden sıfırdan kurulan bir örnek modül.
Her bölüm yazılıp test edildikten sonra puanlanacak, kitabın sonunda ⭐ önerilerin
toplandığı bir "gelecek çalışmalar" bölümü olacak.

| # | Doküman | Durum |
|---|---|---|
| 4.0 | [04-Sample-Project-Book/00-outline.md](04-Sample-Project-Book/00-outline.md) | Kitabın tam bölüm planı |
| 4.1 | [04-Sample-Project-Book/01-baseobject-and-first-entities.md](04-Sample-Project-Book/01-baseobject-and-first-entities.md) | `BaseObject` anatomisi + `Product`/`ProductCategory` tanımı |
| 4.2+ | — | Sıradaki bölümler için bkz. outline — henüz yazılmadı |

## Bölüm 5 — Access Management Story

`SystemUser`/`Role`/`Permission` üçlüsü üzerinden, bir entity tanımının Hydra
core'dan Tentacle'daki gerçek bir Dashboard ekranına kadar uçtan uca izlendiği
dikey kesit — Login/JWT akışı dahil.

| # | Doküman | İçerik |
|---|---|---|
| 5.0 | [05-Access-Management-Story/00-outline.md](05-Access-Management-Story/00-outline.md) | Bölüm planı |
| 5.1 | [05-Access-Management-Story/01-core-entities-and-relationships.md](05-Access-Management-Story/01-core-entities-and-relationships.md) | Entity'ler ve üç köprü tablo |
| 5.2 | [05-Access-Management-Story/02-viewdto-service-controller-layer.md](05-Access-Management-Story/02-viewdto-service-controller-layer.md) | ViewDTO konvansiyonu, Service/Controller katmanı |
| 5.3 | [05-Access-Management-Story/03-dashboard-pages-and-collection-views.md](05-Access-Management-Story/03-dashboard-pages-and-collection-views.md) | List/Details/Edit/Collection view'ları, eksik collection bağlantısı |
| 5.4 | [05-Access-Management-Story/04-login-to-dashboard-and-gaps.md](05-Access-Management-Story/04-login-to-dashboard-and-gaps.md) | Login → JWT → Dashboard akışı, bugünkü boşluklar |
| 5.5 | [05-Access-Management-Story/05-permission-matrix-and-granular-security.md](05-Access-Management-Story/05-permission-matrix-and-granular-security.md) | GedenLines'tan Hydra'ya Permission evrimi, 5 katmanlı yetkilendirme mimarisi (`ControllerActionBased`, `NavMenuBased`, `ViewBased`, `ComponentBased`, `EntityPropertyBased`) ve `TableDTO`/`MetaColumnDTO` ile kolon/property seviyesinde dinamik veri güvenliği |
| 5.6 | [05-Access-Management-Story/05-default-admin-seed.md](05-Access-Management-Story/05-default-admin-seed.md) | Jenerik, config-driven "Default Admin" seed'i: `DbInitializer.SeedDefaultAdmin`, her Hydra tabanlı uygulamanın ilk açılışta kullanabileceği Role+SystemUser+wildcard Permission |
| 5.7 | [05-Access-Management-Story/07-permission-enforcement-and-status-codes.md](05-Access-Management-Story/07-permission-enforcement-and-status-codes.md) | 5.5'in 1. katmanının uygulanması: deny-by-default `PermissionAuthorizationFilter`, JWT'nin etkinleştirilmesi, login zincirinin onarımı; ve durum kodu yönetimi — `HydraStatusCatalog`, `/status/{code}` sayfası, satır içi uyarı şeridi |
| 5.8 | [05-Access-Management-Story/08-completing-the-five-layers.md](05-Access-Management-Story/08-completing-the-five-layers.md) | Beş katmanın tamamlanması: sayfa/buton/kolon bazlı izinler, uçları keşfeden `EndpointPermissionScanner`, köprü ekranları ve GedenLines'tan portlanan Link/Unlink |

## Bölüm 6 — Yeni Bir Hydra Uygulaması (ilk açılış kontrol listesi)

Hydra'yı kullanan yeni bir uygulamanın (WebApi + Blazor) ilk açılışta düştüğü her nokta ve
kalıcı çözümü; ayrıca bir Hydra entity'sini (ör. `SystemUser`) neden kalıtımla değil bire bir
ilişkiyle genişlettiğimiz. Kaynak: Blocked Pixel Heroes platformunun ilk açılışı.

| # | Doküman | İçerik |
|---|---|---|
| 6.1 | [06-New-App-Checklist/01-new-hydra-app-checklist.md](06-New-App-Checklist/01-new-hydra-app-checklist.md) | DI eksikleri, `Hydra:PlatformId`, Blazor'da `[Authorize]` tuzağı, render mode kalıbı, güvenlik ayarları, `BaseObject<T>` ve kompozisyon |

---

## Kaynak repo haritası

Bu dokümanlar dört repoyu birlikte kapsıyor, hepsi `C:\Users\ararg\source\AIRepos\` altında kardeş klasörler:

- **Hydra** — çekirdek DLL + `Hydra.WebApi` + `Hydra.RazorClassLibrary` (bu üçü tek solution: `Hydra.sln`)
- **Tentacle** — Hydra'yı kullanan referans uygulama, kendi solution'ı (`HydraTentacle.sln`)

`Hydra/Docs/` klasörüyle karıştırmayın: `Docs/` geliştirici notları (belirli bir hatanın
neden olduğu, belirli bir invariant'ın ne olduğu) tutuyor — kısa, göreve odaklı.
`Academy/` ise "sıfırdan anlat" perspektifiyle yazılıyor, mimarinin bütününü hedefliyor.
İkisi çelişmemeli; bir gerçek ikisinde de aynı olmalı.
