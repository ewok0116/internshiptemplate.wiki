# Food Ordering Project Wiki

## Proje Hakkında

Bu proje, Full Stack Development prensipleri kullanılarak geliştirilmiş kapsamlı bir yemek sipariş uygulamasıdır. Proje, modern yazılım mimarisi yaklaşımlarını benimser ve üç ana katmandan oluşur:

- **Frontend**: Android mobil uygulama (MVVM mimarisi)
- **Backend**: Web Service katmanı (Clean Architecture benzeri yapı)
- **Database**: SQL veritabanı (ANSI uyumlu)

## Mimari Yapı

### Backend Mimarisi

Backend katmanı, Clean Architecture prensiplerinden ilham alınarak üç ana katmandan oluşur:

```
📁 Backend
├── 📁 Core          # Temel business logic ve domain entities
├── 📁 Feature       # Entity bazlı feature'lar
├── 📁 Infrastructure # Veritabanı bağlantısı ve external services
└── 📄 Program.cs    # Uygulama başlangıç noktası
```

**Özellikler:**
- Vertical Slice Architecture benzeri yaklaşım
- Entity başına ayrı klasör yapısı
- RESTful API endpoint'leri
- Postman ile test edilmiş API'ler

### Frontend Mimarisi

Android uygulaması MVVM (Model-View-ViewModel) pattern'i kullanır:

```
📁 Frontend
├── 📁 presentation  # UI katmanı (Views, ViewModels)
├── 📁 data
│   ├── 📁 remote   # API bağlantıları (ApiClient, ApiService)
│   └── 📁 repository # Repository pattern implementation
├── 📁 domain       # Use cases ve business logic
└── 📁 di           # Dependency injection
```

**Kullanılan Teknolojiler:**
- **Retrofit**: HTTP client
- **Repository Pattern**: Veri yönetimi
- **DTO Mapping**: Data transfer objects
- **AES256 Encryption**: Hassas bilgi güvenliği

## Kurulum ve Çalıştırma

### Ön Gereksinimler

- Android Studio
- .NET SDK
- SQL Server (ANSI uyumlu)

## Uygulama Kullanımı

### Başlangıç Süreci

1. **Startup Page**: Uygulama açıldıktan sonra MainScrollable (Productların gösterildiği sayfa) Page'den back button ile açılan sayfa
2. **Database Configuration**: Veritabanı bağlantısı yapılandırması, şifre kontrolü için şifre belirleme.
3. **Şifre Kontrolü**: Güvenlik için şifre girişi
4. **Config Screen**: Veritabanı ayarları sayfası en başta açılan sayfa

### Ana Özellikler

#### Ana Sayfa (MainScrollable Page)
- Arama çubuğu ile ürün filtreleme
- Kategori bazlı filtreleme butonları
- Yiyecek ve içecek seçimi

#### Sepet Sistemi
- Dinamik sepet butonu (sağ alt köşe)
- Seçilen ürün sayısı gösterimi
- CartPage'e yönlendirme

#### Ödeme Sistemi
- PaymentMethodDialog
- Desteklenen ödeme yöntemleri (Manuel olarak belirlenmiştir):
  - ✅ Credit Card
  - ✅ Multinet
  - ✅ Edenred

## Güvenlik

### Encryption
- **AES256** şifreleme algoritması
- Hassas bilgilerin güvenli saklanması
- **ConfigHelper** sınıfı ile yönetim

### Veri Akışı Testleri
- Mock data'dan gerçek veritabanına geçiş
- Repository pattern testleri
- DTO mapping doğrulaması

## Proje Gelişim Süreci

### Faz 1: Frontend Temel Yapı
- [x] MVVM mimarisi kurulumu
- [x] View katmanı oluşturma
- [x] Mock data ile test
- [x] Temel dialog'lar

### Faz 2: Veritabanı Tasarımı
- [x] FoodOrdering veritabanı
- [x] ANSI uyumlu yapı
- [x] Entity tasarımı

### Faz 3: Backend Geliştirme
- [x] Clean Architecture yapısı
- [x] Feature bazlı klasörleme
- [x] RESTful API'ler
- [x] Postman testleri

### Faz 4: Frontend-Backend Entegrasyonu
- [x] API bağlantıları
- [x] Repository pattern
- [x] DTO mapping
- [x] Encryption ekleme

### Faz 5: Son Optimizasyonlar
- [x] Startup page düzenleme
- [x] Config flow iyileştirme
- [x] Güvenlik artırma

## Gelecek Planları

### Yakın Vadeli Hedefler
- [ ] **Dependency Injection** tam implementasyonu
- [ ] **Unit Test** yazılması
- [ ] Constructor seviyesinde DI optimizasyonu

### Uzun Vadeli Hedefler
- [ ] **DevOps** katmanı ekleme
- [ ] **CI/CD** pipeline kurulumu
- [ ] **Cloud deployment**
- [ ] **Performance optimization**

## Bilinen Sorunlar ve Çözümler

### Dependency Injection
**Sorun**: DI tam anlamıyla implement edilememiş, constructor seviyesinde kalmış.
**Çözüm**: İlerleyen süreçte DI framework'ü entegre edilecek.

### Veri Tekrarı
**Sorun**: Use case'lerin kullanıldığı yerlerde veri tekrardan oluşuyor.
**Çözüm**: Singleton pattern veya proper DI ile çözülebilir.

## Notlar

### Geliştirme Deneyimi
Bu proje, Full Stack Development'in üç ana bileşenini (Frontend, Backend, Database) tam anlamıyla anlamak ve uygulamak amacıyla geliştirilmiştir. Proje sürecinde:

- Modern mimari yaklaşımlar benimsenmiş
- Clean Code prensipleri uygulanmış
- Güvenlik önlemleri alınmış
- Test odaklı geliştirme yapılmış

### Teknik Kararlar
- **ANSI SQL** kullanımı: Platform bağımsızlığı için
- **MVVM Pattern**: Maintainable kod yapısı için
- **Clean Architecture**: Loose coupling için
- **AES256 Encryption**: Veri güvenliği için

---

Bu projenin rapor ve wiki kısmı türkçe yazılmıştır. Kalan kısımlar ingilizcedir.

---

## Geliştirici
**Bülay Ecem Çakallı**
