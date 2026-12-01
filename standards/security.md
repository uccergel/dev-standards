# Güvenlik kontrol listesi

Bu liste gerçek güvenlik denetimlerinde **gerçekten bulunan** açıklardan çıkarıldı.
Yeni bir proje internete açılmadan önce bu liste baştan sona geçilir;
uyulmayan madde varsa projenin wiki'sinde gerekçesiyle yazılır.

Bir değişiklik aşağıdaki alanlardan birine dokunuyorsa (auth, ayarlar, deploy, bağımlılık,
dosya yükleme) ilgili maddeleri değişiklikten sonra yeniden kontrol et.

## Denetim belgesi

Bir projenin güvenlik denetimi `wiki/referans/guvenlik-denetimi.md`'de tutulur (mevcut
projelerde kökteki `security_error.md` de kabul edilir). Belgenin başında **tek bir özet
tablosu** olur; bulgunun güncel durumu orada yazılır, dağınık notlarda değil:

```markdown
| #    | Önem      | Bulgu                                   | Durum                          |
|------|-----------|-----------------------------------------|--------------------------------|
| G-01 | 🔴 Kritik | `SECRET_KEY` prod'da varsayılana düşüyor | ✅ Düzeltildi                  |
| G-06 | 🟠 Orta   | SPA'da CSP yok                           | 🟡 Kısmen: CSP Report-Only     |
| G-11 | 🟡 Düşük  | İmajlar sabit sürümde değil              | ⏳ Açık                        |
| G-16 | ⚪ Bilgi  | Banner sürüm sızdırıyor                  | ➖ Kabul edildi: gerekçe       |
```

- İlk sütun bulgu kimliği (`G-01`, `Y-2`…): harf öneki + numara, belge içinde tekil.
- `Durum` değerleri: `✅ Düzeltildi` · `🟡 Kısmen: <ne kaldı>` · `⏳ Açık` ·
  `➖ Kabul edildi: <gerekçe>`. Kısmi ve kabul edilen durumda kalan iş / gerekçe yazılır.
- Bulgu kapandığında yalnızca bu hücre güncellenir; ayrıntı aşağıdaki bölümünde kalır.
- Bu biçim makinece okunur: dash (`dash.uccergel.com`) açık ve kısmi bulguları öneri
  olarak gösterir; `Durum` sütunu olmayan tablo okunmaz.

## Secret yönetimi
- [ ] `.env`, `.env.*` (`.env.example` hariç) ve `Local.xcconfig` `.gitignore`'da.
- [ ] Her secret için commit'lenmiş bir örnek var (`.env.example`), değer olarak yer tutucu.
- [ ] `SECRET_KEY` / `AUTH_SECRET` prod'da **zorunlu**: tanımlı değilse uygulama açılmaz,
      güvensiz varsayılana düşmez.
- [ ] Repo geçmişinde sızmış secret varsa değiştirildi (rotate); geçmişten silmek yetmez.
- [ ] Üçüncü parti API anahtarları (Gemini, Google Books, Raindrop…) yalnızca sunucuda okunur;
      `VITE_*` / `EXPO_PUBLIC_*` değişkenlerine **asla** secret konmaz, çünkü bunlar istemci
      paketine gömülür.

## Kimlik doğrulama
- [ ] Login, refresh ve parola uçlarında hız sınırı var (ör. login 5/dk/IP); aşılınca `429` + `Retry-After`.
- [ ] Hız sınırı istemci IP'sini doğru alıyor: proxy sayısı ayarlı (`NUM_PROXIES`), `X-Forwarded-For` ile atlatılamıyor.
- [ ] Hız sınırı sayaçları cache düşerse kapalı kalmıyor (fail-open değil) veya bu bilinçli kabul edildi.
- [ ] Refresh token iptal edilebiliyor (blacklist); çıkış, parola değişimi ve sıfırlama mevcut oturumları düşürüyor.
- [ ] Kayıt (register) internete açık kurulumda varsayılan olarak **kapalı** veya davet kodlu.
- [ ] Yetki kontrolü nesne düzeyinde: bir kullanıcı başka kullanıcının kaydını ID değiştirerek okuyamıyor/değiştiremiyor.

## Yönetim yüzeyleri
- [ ] Django admin prod'da varsayılan kapalı (`ADMIN_ENABLED=False` → `/admin/` 404); gerektiğinde geçici açılır.
- [ ] Admin açıksa admin login'inde de hız sınırı var.
- [ ] API kullanıcısı superuser değil.
- [ ] OpenAPI şeması, Swagger UI ve Redoc yalnızca dev'de açık (`API_DOCS_ENABLED`).

## HTTP ve tarayıcı
- [ ] Django proxy arkasında HTTPS'i tanıyor (`SECURE_PROXY_SSL_HEADER`); HSTS, `SECURE_SSL_REDIRECT`, secure cookie açık.
- [ ] Web yanıtlarında güvenlik başlıkları var: CSP, `X-Frame-Options`/`frame-ancestors`, `X-Content-Type-Options`, `Referrer-Policy`.
- [ ] Başlıklar canlıda `curl -I https://<alan-adı>` ile doğrulandı.
- [ ] CORS yalnızca bilinen web origin'lerine açık; `*` yok.
- [ ] Sunucu sürüm bilgisi gizli (`server_tokens off`, banner yok).

## Girdi ve dosya yükleme
- [ ] İstek gövdesi için üst sınır var (`DATA_UPLOAD_MAX_MEMORY_SIZE`); aşılırsa `413`.
- [ ] Yüklenen dosyalarda boyut ve tür sınırı var; medya dosyaları kalıcı bir volume'da.
- [ ] Geçersiz sorgu parametresi `400` döner, `500` değil.
- [ ] Harici servisten (LLM, fiyat feed'i, OCR) gelen veri doğrulanmadan DB'ye yazılmaz; LLM çıktısı kullanıcı onayından geçer.
- [ ] Hata yanıtlarında stack trace, SQL veya harici servisin ham hata metni sızmıyor.

## Bağımlılıklar ve tedarik zinciri
- [ ] Python bağımlılıkları sabit sürümle (`==`), npm lockfile commit'li. `"latest"` sürüm aralığı yok.
- [ ] Docker imajları ve CDN script'leri sabit sürümle; `:latest` / `@latest` yok.
- [ ] Bilinen açık taraması düzenli yapılıyor: `npm audit`, `pip-audit` (veya OSV). CI'da çalışıyor.
- [ ] Kullanılmayan bağımlılık temizlendi.
- [ ] `docker.sock`'a erişen konteyner yok; varsa gerekçesi yazılı.

## Loglama ve kurtarma
- [ ] Güvenlik olayları ayrı bir logger'a yazılıyor: başarısız login, throttle (`429`), yetki reddi.
- [ ] Veritabanı yedeği otomatik alınıyor ve **geri yükleme en az bir kez denendi**.
      Hazır script'ler: `scripts/pg-backup.sh` (gece) ve `scripts/pg-restore-test.sh`
      (haftalık geri yükleme denemesi); sonucu dash'e bildirir. Kurulum: `scripts/README.md`.

## Mobil ve iOS
- [ ] Token'lar Keychain / SecureStore'da; erişim sınıfı `AfterFirstUnlockThisDeviceOnly` gibi cihaza bağlı.
- [ ] Uygulama arka plana geçince hassas ekran gizleniyor (privacy cover).
- [ ] Yeniden kurulumda eski Keychain oturumu temizleniyor.
- [ ] `DEVELOPMENT_TEAM` ve imza bilgileri `Local.xcconfig`'te, repoda değil.

## Veri bütünlüğü
- [ ] Birden fazla satır yazan işlemler `transaction.atomic` içinde.
- [ ] Yarış durumuna açık iş kuralları (ör. stoktan fazla satış) DB kilidi veya constraint ile korunuyor, yalnızca serializer kontrolüyle değil.
- [ ] Finansal veya geçmiş verisi PROTECT FK ile korunuyor; kazara silinemiyor.

## Regresyon testleri

Düzeltilen her güvenlik açığı için bir test yazılır (ör. `<app>/tests/test_security.py`). Ayar tabanlı korumalar (admin kapalı,
docs kapalı, HSTS açık) da testle sabitlenir; böylece bir ayar değişikliği korumayı sessizce kaldıramaz.
