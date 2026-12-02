# 6.1 — Yeni bir Hydra uygulaması: ilk açılış kontrol listesi

> Kaynak: Blocked Pixel Heroes platformunun (Hydra'nın ikinci gerçek tüketicisi) ilk açılışı,
> 2 Aralık 2026. Aşağıdaki her madde o gün gerçekten çıkan bir derleme ya da çalışma zamanı
> hatasıdır. Tentacle bunları yıllar içinde kendi kodunda "sessizce" çözmüş; yeni bir uygulama
> aynı satırları bilmeden yazmıyorsa ilk açılışta düşüyor.

Bu sayfanın amacı: Hydra'yı kullanan **yeni** bir uygulama (WebApi + Blazor) kurarken hiçbir
şeyi unutmamak. Maddeler Hydra'ya taşındıkça (her birinin yanında bir "kalıcı çözüm" var) bu
liste kısalmalı.

---

## A. WebApi tarafı

### A1. `AddHydraDependencies` her şeyi kaydetmiyor

Belirti (uygulama açılırken):

```
Unable to resolve service for type 'Hydra.DI.HttpContextDI.IHttpContextAccessorAbstraction'
while attempting to activate 'Hydra.DI.ControllerInjector'.
Unable to resolve service for type 'Hydra.DI.RepositoryInjector'
while attempting to activate 'Hydra.DAL.Repositories.LogRepository'.
```

Çözüm — uygulamanın kendi DI uzantısına (Tentacle: `AddTentacleDependencies`):

```csharp
services.AddScoped<DbContext>(provider => provider.GetRequiredService<UygulamaDbContext>());
services.AddHttpContextAccessor();
services.AddScoped<IHttpContextAccessorAbstraction, HttpContextAccessorWrapper>();
services.AddScoped<RepositoryInjector>();
services.AddScoped<FileService>();
```

**Kalıcı çözüm:** bu dört satır `AddHydraDependencies`'in içine taşınmalı; Hydra'nın kendi
ihtiyacı olan servisleri tüketicinin bilmesi gerekmemeli.

### A2. ViewDTO'lar ek assembly'den otomatik yüklenmiyor

`AddHydraDependencies(configuration, typeof(Entity).Assembly)` ek assembly'yi servis taraması için
kullanır ama **ViewDTO** için kullanmaz. Unutulursa ekranlar çıplak entity kolonlarına düşer:

```csharp
ViewDTORegistryLoader.LoadAllViewDTOs(typeof(BirEntity).Assembly);
```

### A3. `Hydra:PlatformId` her uygulamada (API ve Blazor ayrı ayrı) zorunlu

Belirti (Blazor'da ilk sayfa açılırken):

```
InvalidOperationException: Hydra:PlatformId not configured in appsettings.json
   at Hydra.RazorClassLibrary.Services.Logging.ClientLogService..ctor
```

Her uygulama kendine ait bir GUID ile `appsettings.json`'a yazar (gizli değildir, logların hangi
uygulamadan geldiğini söyler). WebApi'ninki ilk açılışta `Platform` tablosuna seed edilir.

```json
"Hydra": { "PlatformId": "<her uygulama için yeni bir GUID>" }
```

**Kalıcı çözüm:** eksikse uygulamanın adından türetilmiş sabit bir GUID ile devam edip uyarı
loglamak; ya da başlangıçta (sayfa açılırken değil) anlaşılır bir hata vermek.

### A4. Fluent `ResponseObject` API'si arayüz döndürüyor

`new ResponseObject().UseDefaultMessages()` → `IResponseObject`. Kendi controller'ınızda yardımcı
metot yazarken parametreyi somut tip değil arayüz olarak alın:

```csharp
private JsonResult Deny(IResponseObject response, int statusCode) { ... }   // ResponseObject DEĞİL
```

### A5. `MainController<T>` global namespace'te

`using Hydra.WebApi.Controllers;` yetmez; `MainController<T>` namespace'siz tanımlı. Uygulama
controller'larında doğrudan `: MainController<Entity>` yazılır, `AddApplicationPart(typeof(MainController<>).Assembly)`
ile Hydra'nın kendi controller'ları eklenir.

### A6. Güvenlik: internete açılacaksa iki ayar şart

- `SystemUserController.LoginAsync` içinde geliştirme kolaylığı olarak **şifresiz admin girişi**
  var (`admin` adlı kullanıcı). İnternete açık bir API'de bu kapı kapatılmalı (uygulamada bir
  middleware ile `/api/SystemUser/Login` Development dışında kapatılabilir; kalıcı çözüm bu
  bypass'ın Hydra'dan kaldırılması ya da `IsDevelopment()` ile sınırlanması).
- `JwtTokenManager`, `JwtSecretKey` yoksa **herkesin bildiği bir yedek anahtara** düşer.
  Development dışında `Secrets:JwtSecretKey` yoksa uygulama hiç başlamamalı.

---

## B. Blazor tarafı

### B1. Sayfalarda sunucu tarafı `[Authorize]` kullanmayın

Belirti:

```
InvalidOperationException: Unable to find the required 'IAuthenticationService' service.
Please add all the required services by calling 'IServiceCollection.AddAuthentication'
```

Neden: Hydra'da oturum **tarayıcıda** tutulur (JWT, `localStorage`, `HydraAuthenticationStateProvider`).
Sayfanın HTTP isteği sunucuya geldiğinde kullanıcı anonimdir; `[Authorize]` gören ASP.NET
Core yetkilendirme ara katmanı bir "challenge" başlatmaya çalışır ve kayıtlı bir kimlik doğrulama
şeması bulamadığı için düşer.

Doğrusu: koruma `HydraRouteGuard` (Routes.razor) + sayfada `[HydraRequirePermission("Entity", "Select")]`.
Herkese açık sayfalar `AnonymousPaths` listesine yazılır ya da `[AllowAnonymous]` alır.

### B2. Statik (SSR) + interaktif sayfaları birlikte kullanmak

Herkese açık sayfalar Static SSR, panel sayfaları Interactive Server olacaksa .NET 9 kalıbı:

```razor
@* App.razor *@
<HeadOutlet @rendermode="PageRenderMode" />
<Routes @rendermode="PageRenderMode" />
@code {
    [CascadingParameter] private HttpContext HttpContext { get; set; } = default!;
    private IComponentRenderMode? PageRenderMode =>
        HttpContext.AcceptsInteractiveRouting() ? InteractiveServer : null;
}
```

Statik kalacak sayfalara `@attribute [ExcludeFromInteractiveRouting]`.

### B3. Generic ekranların klasör adı entity adıyla aynı olmasın

`Pages/Player/Index.razor` → namespace `...Pages.Player`. Aynı dosyada `T="Player"` yazıldığında
C# isim çözümlemesi bazı durumlarda namespace'i tipe tercih eder. Klasöre ek verin:
`Pages/Admin/PlayerScreens/`.

---

## C. Hydra entity'sini genişletmek: kalıtım değil, bire bir ilişki

Soru: "Oyuncu (`Player`) bir `SystemUser` değil mi? Neden `Player : SystemUser` yazmıyoruz?"

Hydra'nın taban sınıfı **kendine referans veren generic** bir yapıdır (CRTP):

```csharp
public abstract class BaseObject<T> where T : BaseObject<T> { ... }

public class SystemUser : BaseObject<SystemUser> { ... }   // T = SystemUser
```

`T` her yerde "bu nesnenin kendi tipi" olarak kullanılır: `Repository<T>`, `Service<T>`,
`MainController<T>`, `ViewDTO` kaydı, `TableDTO` üretimi, tablo adı. Şimdi kalıtımla genişletelim:

```csharp
public class Player : SystemUser { ... }
// Player'ın taban zinciri: Player → SystemUser → BaseObject<SystemUser>
// Yani Player bir BaseObject<Player> DEĞİL, bir BaseObject<SystemUser>.
```

Sonuçları:

| Nerede | Ne olur |
|---|---|
| `MainController<Player>` | **Derlenmez.** Kısıt `where T : BaseObject<T>` → `Player : BaseObject<Player>` olmalı; değil. |
| `Service<Player>`, `Repository<Player>` | Aynı kısıt → derlenmez. Player için hazır CRUD, grid, form, izin yok. |
| `BaseObject<T>` içindeki metotlar | `T` = `SystemUser` olduğu için `Player`'ı değil `SystemUser`'ı döndürür/karşılaştırır (`Clone`, `GetModifiedProperties`, `UniqueProperty`). |
| EF Core | `Player` ve `SystemUser` aynı hiyerarşide olduğu için tek tabloya (TPH, `Discriminator` kolonu) ya da tablo-başına-tip eşlemesine girer; Hydra'nın `SystemUser` tablosu ve onu ham SQL ile okuyan `TableService` bozulur. |
| Yetkilendirme | Her oyuncu satırı aynı zamanda `SystemUser` tablosunda; admin "kullanıcılar" ekranı oyuncu alanlarıyla dolar. |

Doğrusu **kompozisyon**: ayrı bir entity, bire bir bağ.

```csharp
public class Player : BaseObject<Player>          // T = Player: bütün generic altyapı çalışır
{
    public Guid SystemUserId { get; set; }        // unique index → bire bir
    [ForeignKey(nameof(SystemUserId))]
    public SystemUser? SystemUser { get; set; }

    // Sadece oyuncuya ait alanlar; e-posta ve nickname SystemUser'da kalır (DRY)
}
```

```csharp
modelBuilder.Entity<Player>().HasIndex(x => x.SystemUserId).IsUnique();
modelBuilder.Entity<Player>().HasOne(x => x.SystemUser).WithOne()
            .HasForeignKey<Player>(x => x.SystemUserId)
            .OnDelete(DeleteBehavior.Restrict);
```

Kazanç: `Player` için `MainController<Player>`, grid, form, detay sekmeleri, izinler hazır;
`SystemUser` ve access-management tabloları hiç değişmez; aynı kalıp her "Hydra entity'sini
genişletme" ihtiyacında (Employee ↔ SystemUser gibi) tekrar kullanılır.

---

## D. Özet kontrol listesi

- [ ] WebApi: `AddDbContext` + `services.AddScoped<DbContext>(…)`
- [ ] WebApi: `AddHttpContextAccessor`, `IHttpContextAccessorAbstraction`, `RepositoryInjector`, `FileService` (A1)
- [ ] WebApi: `ViewDTORegistryLoader.LoadAllViewDTOs(...)` (A2)
- [ ] WebApi + Blazor: `Hydra:PlatformId` (A3)
- [ ] WebApi: `SyncHydraPermissions(...)` ve `DbInitializer.InitializeAsync<…>()`
- [ ] WebApi: `Secrets:JwtSecretKey`, şifresiz admin girişinin kapatılması (A6)
- [ ] Blazor: `AddHydraRazorLibrary()`, API `HttpClient` BaseAddress'i
- [ ] Blazor: `HydraRouteGuard` + `[HydraRequirePermission]`; `[Authorize]` yok (B1)
- [ ] Blazor: render mode kalıbı (B2), klasör adları (B3)
- [ ] Hydra entity'si genişletilecekse: kompozisyon, bire bir (C)
