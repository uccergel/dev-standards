# İsimlendirme

Bu belge kod, dosya, API ve veritabanı adlarını belirler. Klasör adları `architecture.md`'de,
wiki dosya adları `wiki.md`'de, commit biçimi `workflow.md`'dedir.

Kurallar her dilin genel kabul görmüş rehberine dayanır (bkz. sondaki "Dayanak").
Burada yazılmayan bir durumda o dilin rehberi geçerlidir.

## Genel ilkeler

1. **Kod İngilizce.** Değişken, fonksiyon, sınıf, dosya, URL, alan ve tablo adları İngilizce.
   Kullanıcıya görünen metin, yorum ve commit özeti Türkçe olabilir.
2. **ASCII.** Hiçbir adda Türkçe karakter ve boşluk yok (`ı`, `ş`, `ğ`… yalnızca metinde).
3. **Bir kavram, bir ad.** Bir domain kavramı backend modelinden iOS'taki tipe kadar her
   katmanda aynı İngilizce kelimeyle anılır (`Order` bir yerde `Siparis`, öbür yerde
   `Purchase` olmaz). Kavramın Türkçe karşılığı projenin domain eşleme tablosunda durur.
4. **Kısaltma yok.** `customer`, `cust` değil; `quantity`, `qty` değil. İstisna: herkesin
   bildiği kısaltmalar (`id`, `url`, `api`, `http`, `db`, `ui`, `config`, `stats`).
5. **Ad, ne olduğunu söyler.**
   - Fonksiyon fiille başlar: `calculate_total`, `fetchOrders`, `sendInvite`.
   - Boolean soru gibi okunur: `is_active`, `has_access`, `canEdit`, `shouldRetry`.
   - Koleksiyon çoğuldur: `orders`, `orderIds`; tekil öğe tekildir: `order`.
   - Birimi olan sayı birimini taşır: `timeout_seconds`, `durationMs`, `size_bytes`.
6. **Kısaltmalar kelime gibi yazılır** (Swift hariç, aşağıya bak): `ApiClient`, `userId`,
   `HtmlRenderer`; `APIClient`, `userID` değil.

## Biçim özeti

| Ne | Python / Django | TypeScript / React | Swift |
|----|-----------------|--------------------|-------|
| Dosya | `snake_case.py` | `kebab-case.ts(x)` | `PascalCase.swift` (ana tipin adı) |
| Klasör | `snake_case` | `kebab-case` | `PascalCase` |
| Sınıf / tip / bileşen | `PascalCase` | `PascalCase` | `PascalCase` |
| Fonksiyon / metot | `snake_case` | `camelCase` | `lowerCamelCase` |
| Değişken / alan | `snake_case` | `camelCase` | `lowerCamelCase` |
| Sabit | `UPPER_SNAKE_CASE` | `UPPER_SNAKE_CASE` | `lowerCamelCase` (`static let`) |
| Enum üyesi | `UPPER_SNAKE_CASE` | `PascalCase` | `lowerCamelCase` |
| Private | `_prefix` | `private` anahtar kelimesi (`_` öneki yok); modül içi yardımcı export edilmez | `private` anahtar kelimesi |

## Türkçe karşılık ve amaç yorumu

Ad İngilizce olduğu için, dışarıya açılan her adın üstünde **Türkçe karşılığını ve ne için
kullanıldığını** söyleyen bir doküman yorumu bulunur. Yorum dilin kendi doküman biçimiyle
yazılır (docstring, JSDoc, `///`); böylece editör ad üzerine gelindiğinde gösterir.

**Biçim:** `<Türkçe karşılık>: <ne için kullanılır>.` Tek cümle yeterlidir; gerekiyorsa
ikinci satıra kural, birim veya kısıt eklenir.

**Zorunlu olanlar:**
- Sınıf, model, tip, arayüz/protokol, enum ve `choices` sınıfı
- Servis fonksiyonu, dışa açılan (export edilen / public) fonksiyon ve metot
- React bileşeni ve hook
- Model alanı: yorum yerine `verbose_name` (Türkçe karşılık) ve gerekiyorsa `help_text`
  (amaç) kullanılır; admin, form ve OpenAPI şeması bunları kendiliğinden gösterir.
- API tipindeki alan, adı tek başına anlaşılmıyorsa (birim, hesap yöntemi, olası değerler)
- `.env.example`'daki her değişken (bir üst satırda `#` yorumu)

**Gerekmeyenler:** yerel değişkenler, private yardımcılar ve adı zaten her şeyi söyleyen
basit getter/setter. Yorum adı tekrar etmez, adın söyleyemediğini söyler.

```python
class Order(models.Model):
    """Sipariş: müşterinin tek seferde verdiği ürün talebi; faturanın kaynağıdır."""

    customer = models.ForeignKey(
        Customer, on_delete=models.PROTECT, related_name="orders",
        verbose_name="müşteri", help_text="Siparişi veren müşteri.",
    )
    total = models.DecimalField(
        max_digits=12, decimal_places=2,
        verbose_name="toplam tutar", help_text="KDV dahil, TL.",
    )


def calculate_order_total(order: Order) -> Decimal:
    """Sipariş toplamı hesaplama: kalem tutarları - indirim + KDV."""
```

```ts
/** Sipariş formu: yeni sipariş oluşturur veya mevcut siparişi düzenler. */
export function OrderForm({ order, onSubmit }: OrderFormProps) { … }

/** Sipariş listesi sorgusu: filtreye uyan siparişleri sayfalı getirir. */
export function useOrders(filters: OrderFilters) { … }
```

```swift
/// Sipariş listesi ekranı: kullanıcının siparişlerini duruma göre gruplar.
struct OrderListView: View { … }
```

```bash
# Yönetim paneli açık mı: prod'da false, gerektiğinde geçici true.
ADMIN_ENABLED=false
```

Bir domain kavramının Türkçe karşılığı her yerde aynıdır ve projenin domain eşleme
tablosundakiyle örtüşür (`Order` her yorumda "sipariş"tir, bir yerde "talep" olmaz).

## Python / Django

- **App adı:** tekil, `snake_case` domain adı: `order`, `inventory`, `stock_movement`.
- **Model:** tekil `PascalCase`: `Order`, `OrderItem`. Tablo, kolon, constraint ve index
  adları aşağıdaki "Veritabanı" bölümüne uyar.
- **Model alanları:**
  - FK hedefin adıyla, `_id` eki olmadan: `customer = ForeignKey(Customer)`
    (Django kolonu `customer_id` olarak kendisi açar).
  - `related_name` çoğul: `orders`, `items`.
  - `choices` sabitleri model içinde `TextChoices`: `class Status(models.TextChoices)`,
    üyeler `UPPER_SNAKE_CASE`, değerler `lower_snake_case`: `PAID = "paid"`.
- **Servis:** `services/<konu>.py`; fonksiyonlar fiil + nesne: `create_order`,
  `calculate_order_total`. Servis sınıfı gerekiyorsa `<Konu>Service`.
- **Serializer:** `<Model>Serializer`; okuma ve yazma şekli ayrıysa
  `<Model>ReadSerializer` / `<Model>WriteSerializer`; uç özelse `<Eylem><Model>Serializer`
  (`CancelOrderSerializer`).
- **View:** `<Model>ViewSet`, tek amaçlı view `<Konu>View` (`DashboardSummaryView`).
- **Management command:** `<app>_<fiil>_<nesne>`: `order_import_csv`, `inventory_sync_stock`.
- **Migration:** otomatik adlar kabul; veri migrasyonu ve elle yazılan migration
  `--name <ne_yapiyor>` ile adlandırılır (`0012_backfill_order_numbers`).
- **Test:** `tests/test_<modül>.py`; test fonksiyonu `test_<durum>_<beklenen>`:
  `test_cancel_paid_order_returns_409`.

## Veritabanı

Varsayılan veritabanı PostgreSQL'dir; kurallar onun davranışına göre yazılmıştır.

### Genel

- Tüm adlar **küçük harf `snake_case`**, ASCII. PostgreSQL tırnaksız adları küçük harfe
  çevirir; büyük harfli veya tırnak gerektiren ad (`"OrderItem"`) açılmaz.
- Ad en fazla **63 bayt**tır (PostgreSQL sınırı; uzunu sessizce kesilir). Django `Index`
  adı için sınır **30 karakter**dir.
- **SQL'in ayrılmış kelimeleri** (`order`, `user`, `group`, `table`, `limit`, `offset`,
  `default`) ve her şeye uyan belirsiz kelimeler (`type`, `data`, `value`) kolon veya tablo
  adı olmaz. Yerine anlamı daraltan ad:
  `sort_order` / `position`, `owner`, `user_group`, `kind` / `category`.

### Tablo

- Django'nun varsayılanı kullanılır: `<app>_<model>`, tekil (`order_orderitem`,
  `inventory_stockmovement`). `db_table` yalnızca var olan bir tabloya bağlanırken yazılır.
- Django dışı (Prisma, elle SQL) tablolar tekil `snake_case` isimdir: `order_item`.
- Çoka çok ara tablo Django'nunki gibi iki tarafın adıyla: `<app>_<model>_<alan>`;
  elle açılıyorsa `<tablo_a>_<tablo_b>` (alfabetik). Ara tabloda ek veri varsa kendi
  anlamlı adıyla bir model olur (`membership`, `order_item`).

### Kolon

| Ne | Kural | Örnek |
|----|-------|-------|
| Birincil anahtar | `id` | `id` |
| Yabancı anahtar | `<ilişki>_id` | `customer_id`, `created_by_id` |
| Zaman damgası (`timestamptz`) | `_at` | `created_at`, `paid_at`, `deleted_at` |
| Yalnızca tarih (`date`) | `_date` | `due_date`, `birth_date` |
| Boolean | `is_` / `has_` / `can_` | `is_active`, `has_invoice` |
| Para (`numeric`) | para birimi ayrı kolon veya adda | `total_amount` + `currency`, `price_try` |
| Birimi olan sayı | birim sonda | `duration_seconds`, `weight_grams`, `size_bytes` |
| Sayaç | `_count` | `item_count`, `retry_count` |
| Seçenek / durum | tekil isim, değer `lower_snake_case` | `status = 'paid'` |
| JSON | içeriği söyleyen isim, `data` / `info` değil | `shipping_address`, `raw_payload` |

- Her tabloda `created_at` ve gerekiyorsa `updated_at` bulunur; ikisi de `timestamptz`.
- Yumuşak silme (soft delete) varsa kolon `deleted_at`'tir, `is_deleted` değil; ne zaman
  silindiği de bilinir.
- Kolon adı tablo adını tekrar etmez: `order_order.number`, `order_order.order_number` değil.

### Constraint ve index

Ad **her zaman açıkça verilir** ve PostgreSQL'in kendi varsayılan eklerini kullanır;
böylece `psql`, hata mesajları ve otomatik üretilenlerle aynı dili konuşur.
Biçim: `<tablo>_<kolonlar>_<ek>`.

| Tür | Ek | Örnek |
|-----|----|-------|
| Birincil anahtar | `pkey` | `order_order_pkey` (otomatik) |
| Yabancı anahtar | `fkey` | Django üretir; elle yazılırsa `order_order_customer_id_fkey` |
| Tekillik (unique) | `key` | `order_order_customer_id_number_key` |
| Check | `check` | `order_order_total_amount_gte_0_check` |
| Index | `idx` | `order_order_status_created_at_idx` |
| Exclusion | `excl` | `booking_booking_room_id_period_excl` |

- Kısmi (`WHERE`) index veya constraint koşulu adda söylenir:
  `order_order_number_active_key` (yalnızca `deleted_at IS NULL` satırlarında tekil).
- Ad 63 bayta (Django `Index` için 30 karaktere) sığmazsa tablo öneki atılır, kolon
  adları kısaltılmaz: `order_status_created_idx`. Kısaltma yerine anlamlı bir özet seçilir.

```python
class Meta:
    db_table_comment = "Sipariş: müşterinin tek seferde verdiği ürün talebi."
    constraints = [
        models.UniqueConstraint(
            fields=["customer", "number"], name="order_order_customer_id_number_key"
        ),
        models.CheckConstraint(
            condition=Q(total_amount__gte=0), name="order_order_total_amount_gte_0_check"
        ),
    ]
    indexes = [
        models.Index(fields=["status", "created_at"], name="order_status_created_idx"),
    ]
```

### Veritabanı yorumları

Türkçe karşılık ve amaç kuralı veritabanına da taşınır; rapor aracı veya `psql` ile
bakan biri modeli açmadan anlamı görür.

- Her model `Meta.db_table_comment` taşır (`<Türkçe karşılık>: <ne için kullanılır>.`).
- Kolon için `db_comment` yalnızca birim, hesap yöntemi veya olası değerler adından
  anlaşılmıyorsa yazılır; Türkçe karşılık zaten `verbose_name`'dedir.
- Django dışında `COMMENT ON TABLE` / `COMMENT ON COLUMN` kullanılır.

### Diğer nesneler

| Nesne | Kural | Örnek |
|-------|-------|-------|
| Veritabanı | proje adı, `snake_case` | `myapp` |
| Uygulama rolü | `<veritabanı>_app` | `myapp_app` |
| Salt okunur rol | `<veritabanı>_readonly` | `myapp_readonly` (rapor, yedek testi) |
| View | `<konu>_view` | `order_daily_summary_view` |
| Materialized view | `<konu>_mv` | `sales_monthly_mv` |
| Fonksiyon | fiil + nesne | `calculate_order_total()` |
| Trigger | `<tablo>_<zaman>_<olay>_trg` | `order_order_before_update_trg` |
| Şema | varsayılan `public`; ayrı şema yalnızca gerekçesiyle | `reporting` |

### Prisma

Prisma'da model `PascalCase` tekil, alan `camelCase` yazılır (Prisma'nın kuralı);
veritabanı adları yine bu bölüme uyar. Eşleme `@@map` ve `@map` ile yapılır:

```prisma
/// Sipariş kalemi: bir siparişteki tek ürün satırı ve miktarı.
model OrderItem {
  id        Int      @id @default(autoincrement())
  orderId   Int      @map("order_id")
  createdAt DateTime @default(now()) @map("created_at") @db.Timestamptz
  @@map("order_item")
}
```

## API

- **URL segmentleri `kebab-case`, kaynaklar çoğul isim:** `/api/v1/shift-types/`,
  `/api/v1/orders/{id}/items/`. Sonda `/` olur (Django varsayılanı).
- App adı URL'de de `kebab-case` ve çoğul: `stock_movement` app'i `/api/v1/stock-movements/` altında.
- Fiil yalnızca kaynağa uymayan eylemde, kaynaktan sonra: `POST /orders/{id}/cancel/`.
- **Router:** `basename` tekil `kebab-case` (`order-item`); `path(..., name=...)` `kebab-case`
  (`dashboard-summary`).
- **JSON alanları ve query parametreleri `snake_case`.** Backend ne dönüyorsa istemci tipi
  aynı adla yazar; istemcide `camelCase`'e çeviren ara katman kurulmaz. Gerekçe: DRF'nin
  ve Python'un doğal biçimi budur, Stripe ve GitHub gibi yaygın API'ler de `snake_case`
  kullanır; dönüşüm katmanı ek bağımlılık ve "aynı alanın iki adı" demektir, bir alan her
  katmanda aynı adla aranıp bulunur. (Swift bunu `convertFromSnakeCase` ile kendisi çözer.)
  JSON'daki bu alanlar TypeScript'te genel `camelCase` kuralının tek istisnasıdır.
- Liste yanıtı sayfalama zarfı DRF'nin varsayılanı: `count`, `next`, `previous`, `results`.

## TypeScript / React

- **Tüm dosya ve klasör adları `kebab-case`**, bileşen dosyaları dahil:
  `order-form.tsx` içinde `export function OrderForm`. Gerekçe: Google TypeScript Style
  Guide dosya adlarını küçük harfle ister; shadcn/ui, Next.js ve Angular aynı düzeni
  kullanır; macOS ve Windows dosya sistemleri büyük/küçük harfe duyarsız olduğundan
  `PascalCase` dosyalarda yalnızca harf büyüklüğünü değiştiren yeniden adlandırmalar
  git'te kırılır. Tek biçim, bileşen mi yardımcı mı diye düşünmeyi de ortadan kaldırır.
- **Feature dosya ekleri** (`features/<domain>/`):

  | Dosya | İçerik |
  |-------|--------|
  | `<domain>.api.ts` | HTTP çağrıları |
  | `<domain>.types.ts` | API tipleri |
  | `<domain>.schema.ts` | zod şemaları |
  | `<domain>.keys.ts` | TanStack Query anahtarları (`orderKeys`) |
  | `use-<konu>.ts` | hook (`use-order-queries.ts` → `useOrders`, `useCreateOrder`) |
  | `<konu>-store.ts` | Zustand store (`useSidebarStore`) |
  | `<dosya>.test.ts(x)` | test, test edilen dosyanın yanında |
  | `index.ts` | feature'ın dışarı açtığı API |

- **Tipler:** `PascalCase`, `I` / `T` öneki yok (`Order`, `IOrder` değil). Props tipi
  `<Bileşen>Props`. İstek / yanıt tipi `<Eylem><Kaynak>Request` / `...Response`
  (`CreateOrderRequest`).
- **Fonksiyonlar:** hook `use` ile başlar; olay işleyici bileşen içinde `handle<Olay>`,
  prop olarak `on<Olay>` (`onSubmit={handleSubmit}`); HTTP fonksiyonu fiil + kaynak
  (`getOrder`, `listOrders`, `createOrder`, `updateOrder`, `deleteOrder`).
- **Route dosyaları** TanStack Router'ın kuralına uyar (`$orderId.tsx`, `_layout.tsx`).
- Yalnızca gerçekten sabit, modül düzeyi değerler `UPPER_SNAKE_CASE` (`MAX_UPLOAD_BYTES`).
- Sabit değer kümeleri için `enum` yerine string union tercih edilir
  (`type OrderStatus = "pending" | "paid"`); değerler backend'deki `choices` değerleriyle aynıdır.

## Swift / iOS

- Swift API Design Guidelines geçerlidir. Bu yüzden kısaltmalar **büyük harf** kalır
  (`userID`, `baseURL`, `HTMLView`), genel ilke 6'nın istisnası budur.
- Dosya adı içindeki ana tipin adıdır: `OrderListView.swift`. Extension dosyası
  `<Tip>+<Konu>.swift` (`Date+Formatting.swift`).
- View `...View`, view modeli `...ViewModel`, servis `...Service`, istemci `...Client`.
- Protokol yetenek bildiriyorsa `-able` / `-ing` (`Identifiable`), rol bildiriyorsa isim
  (`OrderRepository`).
- API modelleri JSON'la aynı kavram adını taşır; `snake_case` dönüşümü
  `JSONDecoder.keyDecodingStrategy = .convertFromSnakeCase` ile yapılır, elle `CodingKeys`
  yalnızca ad gerçekten farklıysa yazılır.
- Yerel SPM paketleri `<Ön ek><Alan>` biçiminde `PascalCase`: `AppModels`, `AppFeatures`.

## Kotlin / Android

Kotlin coding conventions geçerlidir: dosya adı ana sınıfın adı (`OrderRepository.kt`),
paketler küçük harf ve noktalı (`com.example.app.order`), Composable fonksiyonlar `PascalCase`.

## Ortam değişkenleri ve ayarlar

- `UPPER_SNAKE_CASE`. Aç/kapa bayrakları `_ENABLED` ile biter (`ADMIN_ENABLED`).
- Süre ve boyut birimini taşır: `JWT_ACCESS_MINUTES`, `MAX_UPLOAD_MB`.
- İstemci paketine gömülen değişkenler kendi önekini taşır (`VITE_`, `EXPO_PUBLIC_`) ve
  bunlara secret konmaz (bkz. `security.md`).

## Git

- **Dal adı:** `<tür>/<kisa-aciklama>`; tür commit türleriyle aynı (`feat`, `fix`, `refactor`,
  `docs`, `test`, `chore`…), açıklama `kebab-case`, ASCII, 2–5 kelime, Türkçe olabilir:
  `feat/siparis-iptali`, `fix/login-rate-limit`.
- **Commit scope:** küçük harf; domain adı (`order`) veya alt proje klasörü (`web`, `ios`).

## İsimlendirme ve SOLID

İyi bir ad tasarımı da ele verir: adı koymakta zorlanılan bir sınıf genellikle fazla iş
yapıyordur. SOLID prensipleri adlara şöyle yansır:

- **S: Tek sorumluluk.** Bir sınıfın veya fonksiyonun adı tek bir sorumluluğu anlatır.
  - Adında "and/ve" geçiyorsa (`validate_and_save_order`) ikiye bölünür.
  - `Manager`, `Helper`, `Utils`, `Common`, `Misc`, `Processor` gibi içi boş adlar
    kullanılmaz; ne yönettiği yazılır (`OrderNumberGenerator`, `InvoicePdfRenderer`).
  - Amaç yorumu tek cümleye sığmıyorsa bu da sorumluluğun bölünmesi gerektiğinin işaretidir.
- **O: Genişlemeye açık, değişikliğe kapalı.** Değişen davranış, rolüyle adlandırılmış bir
  genişleme noktasının arkasına konur: `PricingStrategy` → `StandardPricingStrategy`,
  `CampaignPricingStrategy`. Yeni davranış yeni bir sınıf olarak eklenir, mevcut fonksiyona
  `if kind == ...` dalı olarak değil.
- **L: Yerine geçebilirlik.** Alt tip, üst tipin adını sonda taşır ve onun sözleşmesini
  bozmaz: `PaymentGateway` → `StripePaymentGateway`, `FakePaymentGateway`. Üst tipin
  yerine konduğunda farklı davranan bir alt tip, adıyla değil tasarımıyla düzeltilir.
- **I: Arayüz ayrımı.** Arayüz/protokol küçüktür ve yeteneğiyle adlandırılır:
  her şeyi kapsayan tek bir `OrderService` arayüzü yerine `OrderReader` ve `OrderWriter`.
  Swift'te yetenek bildiren protokol `-able` / `-ing` ile biter (`Exportable`).
- **D: Bağımlılığın tersine çevrilmesi.** Üst katman soyut adı bilir, somut uygulamayı
  bilmez. Soyutlama **rol** adını, somut uygulama **teknoloji veya kaynak** önekini taşır:
  `OrderRepository` (soyut) → `DjangoOrderRepository`, `ApiOrderRepository`,
  `InMemoryOrderRepository` (test). `Impl` eki ve `I` öneki kullanılmaz.

**Ölçü:** Soyutlama (arayüz, strateji, repository) yalnızca en az iki uygulaması varsa veya
test için yerine sahte konması gerekiyorsa açılır. Tek uygulaması olan bir arayüz ad
kirliliğidir; Django'da varsayılan, `architecture.md`'deki `services/` fonksiyonlarıdır.

## Mevcut projeler

Bu standarttan önce yazılmış kod toplu olarak yeniden adlandırılmaz (`workflow.md` → Küçük
diff). Mevcut bir klasöre eklenen yeni dosya o klasörün yerleşik düzenine uyar; tutarlılık
standarttan önce gelir. Yeni klasör, yeni app ve yeni feature bu belgeye göre adlandırılır. Türkçe karşılık ve
amaç yorumu yeni yazılan ve değiştirilen adlara eklenir; eski koda toplu yorum eklenmez.
Projenin sapmaları kendi `CLAUDE.md`'sinde yazılır.

## Dayanak

| Alan | Rehber |
|------|--------|
| Python | PEP 8 (Style Guide for Python Code) |
| Django | Django coding style ve model alan adları için Django dokümantasyonu |
| TypeScript | Google TypeScript Style Guide; React için React dokümantasyonu (hook ve bileşen adları) |
| Swift | Swift API Design Guidelines |
| Kotlin | Kotlin coding conventions |
| Veritabanı | PostgreSQL dokümantasyonu (tanımlayıcı kuralları, varsayılan constraint ekleri) |
| REST API | Kaynak odaklı URL tasarımı (çoğul isim, küçük harf, kelime ayırıcı tire) |
| Git | Conventional Commits |

Bu belge ile rehber çelişirse bu belge geçerlidir; çelişkinin gerekçesi ilgili maddede yazılıdır
(ör. JSON alanlarının `snake_case` kalması).
