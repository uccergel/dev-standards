# Standart kütüphaneler

Her istemci ve backend için "bu ihtiyaçta bunu kullan" listesi. Amaç, aynı işi her projede
başka bir kütüphaneyle yapmamak: bir projede öğrenilen her şey öbüründe de geçerli olsun.

## İlkeler

1. **Önce platformun kendisi.** Dil, framework veya işletim sistemi bir ihtiyacı karşılıyorsa
   kütüphane eklenmez (iOS'ta Swift Charts, Django'da yerleşik Redis cache gibi).
2. **Bir ihtiyaç, bir kütüphane.** Listede karşılığı olan ihtiyaç için başka kütüphane
   eklenmez. Listede olmayan bir ihtiyaç çıkarsa kütüphane gerekçesiyle önerilir ve onay
   alınır (`workflow.md` → Kural 4); işe yararsa bu listeye taşınır.
3. **Sabit sürüm.** Her bağımlılık sabit sürümle girer (`security.md` → Bağımlılıklar).
   Bu belge sürüm yazmaz; sürüm projenin lockfile'ındadır.
4. **Web ve mobil aynı dili konuşur.** TypeScript istemcilerde aynı ihtiyaç için mümkünse
   aynı kütüphane veya aynı API'yi taşıyan karşılığı seçilir (Sonner ↔ sonner-native,
   Tailwind ↔ NativeWind, lucide ↔ lucide-react-native).
5. **Sapma yazılır.** Bir proje listeden saparsa (ör. standarttan önce kuruldu) sapma
   gerekçesiyle projenin `CLAUDE.md`'sinde durur.

## Backend (`backend/`, Django)

| İhtiyaç | Standart | Not |
|---------|----------|-----|
| Framework | Django + Django REST Framework | |
| Kimlik doğrulama | `djangorestframework-simplejwt` | Ayarlar `architecture.md` → Auth |
| OpenAPI şeması | `drf-spectacular` | Yalnızca dev'de açık |
| Filtreleme | `django-filter` | |
| CORS | `django-cors-headers` | Tek origin deploy'da çoğu zaman gerekmez |
| Ortam değişkenleri | `django-environ` | `DATABASE_URL` biçimini de okur |
| PostgreSQL sürücüsü | `psycopg[binary]` (psycopg 3) | `psycopg2` yeni projede kullanılmaz |
| Cache, hız sınırı sayaçları | Django'nun yerleşik `RedisCache` backend'i | `django-redis` gerekmez |
| Statik dosya | `whitenoise` | |
| Uygulama sunucusu | `gunicorn` | |
| Dışarıya HTTP isteği | `httpx` | Her istekte açık `timeout` |
| Zamanlanmış iş | Management command + cron / Dokploy zamanlayıcı | |
| Kuyruk (gerçekten gerekirse) | Celery + Redis | Önce zamanlanmış iş yeterli mi bakılır |
| Excel okuma/yazma | `openpyxl` | |
| Görsel işleme | `Pillow` | |
| Test | `pytest` + `pytest-django` + `factory-boy` | |
| Lint ve biçim | `ruff` (check + format) | |
| Katman sınırları | `import-linter` | `architecture.md` → Katman kuralları |
| Bağımlılık açığı taraması | `pip-audit` | |

## Web (`web/`, React + Vite + TypeScript)

| İhtiyaç | Standart | Not |
|---------|----------|-----|
| Derleme | Vite | Web + API tek uygulamaysa TanStack Start |
| Routing | TanStack Router (dosya tabanlı) | |
| Server state | TanStack Query | `architecture.md` → Katman kuralları |
| UI state | Zustand | Yalnızca UI state |
| HTTP istemcisi | `fetch` tabanlı ortak istemci (`packages/shared` api-core) | Yeni projede axios eklenmez |
| Bileşen kütüphanesi | shadcn/ui (Radix tabanlı) | `components/ui/` CLI ile eklenir, elle düzenlenmez |
| Stil | Tailwind CSS + `tw-animate-css` | |
| İkon | `lucide-react` | shadcn'in varsayılanı |
| Form | React Hook Form + `@hookform/resolvers` | shadcn `Form` bileşeniyle |
| Doğrulama şeması | `zod` | Şemalar `packages/shared`'da, mobil ile ortak |
| Tablo | TanStack Table | shadcn `Data Table` deseniyle |
| Grafik | Recharts | shadcn `Chart` bileşeniyle |
| Toast | Sonner | shadcn `Sonner` bileşeniyle |
| Animasyonlu sayı | NumberFlow (`@number-flow/react`) | Sayaç, KPI kartı, fiyat |
| Genel animasyon | Motion (`motion`) | Geçiş, giriş/çıkış, layout animasyonu |
| Hazır animasyonlu bileşen | Magic UI | shadcn CLI ile kopyalanır, Motion kullanır |
| Tarih işlemleri | `date-fns` (`tr` locale) | |
| Tarih seçici | shadcn `Calendar` / `Date Picker` | `react-day-picker` üstünde |
| Komut paleti, arama | shadcn `Command` (`cmdk`) | |
| Alttan açılan panel | shadcn `Drawer` (`vaul`) | |
| Zengin metin editörü | Tiptap | |
| HTML temizleme | `DOMPurify` | Dışarıdan gelen HTML her zaman temizlenir |
| Excel dışa aktarma | `exceljs` | npm'deki `xlsx` paketi güncellenmiyor ve bilinen açığı var |
| Birim ve bileşen testi | Vitest + Testing Library | |
| Uçtan uca test | Playwright | |
| Lint ve biçim | ESLint (`typescript-eslint`) + Prettier (`prettier-plugin-tailwindcss`) | |

## Mobil (`mobile/`, Expo + React Native)

| İhtiyaç | Standart | Not |
|---------|----------|-----|
| Framework | Expo (managed, Continuous Native Generation) | `architecture.md` → Klasör adları |
| Routing | Expo Router | |
| Server state / UI state | TanStack Query / Zustand | Web ile aynı |
| Form ve doğrulama | React Hook Form + `zod` | Şemalar `packages/shared`'dan |
| Stil | NativeWind | Web'deki Tailwind sınıfları |
| Bileşen kütüphanesi | React Native Reusables | shadcn/ui'nin React Native karşılığı, NativeWind üstünde |
| İkon | `lucide-react-native` | iOS'a özel ekranda `expo-symbols` (SF Symbols) |
| Animasyon | `react-native-reanimated` | Animasyonlu sayı da Reanimated ile |
| Dokunma hareketleri (gesture) | `react-native-gesture-handler` | |
| Toast | `sonner-native` | Web'deki Sonner ile aynı API |
| Alttan açılan panel | `@gorhom/bottom-sheet` | |
| Uzun liste | `@shopify/flash-list` | `FlatList` yalnızca kısa listede |
| Görsel | `expo-image` | |
| Grafik | `victory-native` | |
| Token saklama | `expo-secure-store` | `security.md` → Mobil |
| Basit anahtar-değer | `@react-native-async-storage/async-storage` | Hassas veri konmaz |
| Yerel veritabanı | `expo-sqlite` + `drizzle-orm` | |
| Tarih işlemleri / seçici | `date-fns` / `@react-native-community/datetimepicker` | |
| Titreşim | `expo-haptics` | |
| Bildirim | `expo-notifications` | |
| Derleme ve güncelleme | EAS Build + EAS Update | |
| Test | `jest-expo` + `@testing-library/react-native` | |
| Lint ve biçim | `eslint-config-expo` + Prettier | |

## iOS (`ios/`, Swift + SwiftUI)

Native iOS'ta varsayılan **sıfır üçüncü parti bağımlılıktır**; aşağıdakilerin neredeyse
tamamı Apple'ın kendi framework'üdür.

| İhtiyaç | Standart | Not |
|---------|----------|-----|
| UI | SwiftUI | |
| State | Observation (`@Observable`) | `ObservableObject` yeni kodda kullanılmaz |
| Navigasyon | `NavigationStack` + `navigationDestination` | |
| Eşzamanlılık | Swift Concurrency (`async/await`), Swift 6 strict concurrency | |
| HTTP | `URLSession` (async) | |
| JSON | `Codable` + `.convertFromSnakeCase` | `naming.md` → Swift |
| Token saklama | Keychain (Security framework, projede küçük bir sarmalayıcı) | `security.md` → Mobil |
| Yerel veritabanı | SwiftData | |
| Ayarlar | `@AppStorage` / `UserDefaults` | Hassas veri konmaz |
| Grafik | Swift Charts | |
| Animasyonlu sayı | `.contentTransition(.numericText())` | |
| Animasyon | SwiftUI animasyonları, `PhaseAnimator`, `KeyframeAnimator`, `.symbolEffect` | |
| Toast | Tasarım paketinde ortak bir `ToastModifier` | Sistem karşılığı yok; her ekranda ayrı yazılmaz |
| İkon | SF Symbols | |
| Görsel | `AsyncImage`; önbellek gerekiyorsa Nuke | |
| Titreşim | `.sensoryFeedback` | |
| Loglama | `os.Logger` | |
| Yerelleştirme | String Catalog (`.xcstrings`) | |
| Test | Swift Testing; UI testi XCTest | |
| Biçim | `swift-format` (Xcode ile gelir) | |

## Android (`android/`, Kotlin + Jetpack Compose)

| İhtiyaç | Standart | Not |
|---------|----------|-----|
| UI | Jetpack Compose + Material 3 | |
| Navigasyon | Navigation Compose (tip güvenli rotalar) | |
| State | `ViewModel` + `StateFlow` | |
| Eşzamanlılık | Kotlin Coroutines + Flow | |
| Bağımlılık enjeksiyonu | Hilt | |
| HTTP | Retrofit + OkHttp | |
| JSON | `kotlinx.serialization` | `snake_case` alanlar `@SerialName` ile |
| Token saklama | Android Keystore ile şifrelenmiş DataStore | `EncryptedSharedPreferences` kullanımdan kalktı |
| Yerel veritabanı | Room | |
| Ayarlar | DataStore (Preferences) | |
| Görsel | Coil | |
| Grafik | Vico | |
| Animasyonlu sayı | `AnimatedContent` / `animate*AsState` | |
| Animasyon | Compose animasyon API'leri; karmaşık sahnede Lottie Compose | |
| Toast | Material 3 `SnackbarHost` | |
| Test | JUnit + Turbine (Flow) + Compose UI test | |
| Lint ve biçim | ktlint + Android Lint | |
| Derleme | Gradle Kotlin DSL + version catalog (`libs.versions.toml`) | |

## Ortak paket (`packages/shared/`)

| İçerik | Standart |
|--------|----------|
| API tipleri | `src/types/api.ts` (`architecture.md` → API sözleşmesi) |
| Doğrulama şemaları | `zod` |
| TanStack Query anahtarları | `<domain>Keys` (`naming.md` → TypeScript) |
| HTTP istemcisi (api-core) | `fetch` tabanlı; token yenileme ve hata zarfı burada |
