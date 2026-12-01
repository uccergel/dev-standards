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

## Python / Django

- **App adı:** tekil, `snake_case` domain adı: `order`, `inventory`, `stock_movement`.
- **Model:** tekil `PascalCase`: `Order`, `OrderItem`. Tablo adı Django'nun varsayılanı
  (`<app>_<model>`); `db_table` yalnızca eski bir tabloya bağlanırken yazılır.
- **Model alanları:**
  - FK hedefin adıyla, `_id` eki olmadan: `customer = ForeignKey(Customer)`.
  - `related_name` çoğul: `orders`, `items`.
  - Zaman damgası `_at` (`created_at`, `paid_at`), yalnızca tarih `_date` (`due_date`).
  - Boolean `is_` / `has_` ile başlar: `is_active`, `has_invoice`.
  - `choices` sabitleri model içinde `TextChoices`: `class Status(models.TextChoices)`,
    üyeler `UPPER_SNAKE_CASE`, değerler `lower_snake_case`: `PAID = "paid"`.
- **Constraint ve index adı zorunlu ve açıklayıcı:** `<model>_<alanlar>_<tür>`.
  Tür eki: `uniq`, `chk`, `idx`. Ör. `order_customer_number_uniq`, `order_total_gte_0_chk`.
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

## Mevcut projeler

Bu standarttan önce yazılmış kod toplu olarak yeniden adlandırılmaz (`workflow.md` → Küçük
diff). Mevcut bir klasöre eklenen yeni dosya o klasörün yerleşik düzenine uyar; tutarlılık
standarttan önce gelir. Yeni klasör, yeni app ve yeni feature bu belgeye göre adlandırılır.
Projenin sapmaları kendi `CLAUDE.md`'sinde yazılır.

## Dayanak

| Alan | Rehber |
|------|--------|
| Python | PEP 8 (Style Guide for Python Code) |
| Django | Django coding style ve model alan adları için Django dokümantasyonu |
| TypeScript | Google TypeScript Style Guide; React için React dokümantasyonu (hook ve bileşen adları) |
| Swift | Swift API Design Guidelines |
| Kotlin | Kotlin coding conventions |
| REST API | Kaynak odaklı URL tasarımı (çoğul isim, küçük harf, kelime ayırıcı tire) |
| Git | Conventional Commits |

Bu belge ile rehber çelişirse bu belge geçerlidir; çelişkinin gerekçesi ilgili maddede yazılıdır
(ör. JSON alanlarının `snake_case` kalması).
