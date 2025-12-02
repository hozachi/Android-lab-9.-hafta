# TravelApp - Seyahat Rehberi Uygulaması

## Öğrenci Bilgileri
- **Öğrenci Numarası:** 220404941
- **Ad Soyad:** HOZEIFA SHEKHANI

## Proje Açıklaması

Bu proje, React Navigation kullanarak geliştirilmiş bir seyahat rehberi uygulamasıdır. Uygulama, Stack Navigator ve Bottom Tab Navigator kullanarak çok ekranlı bir navigasyon deneyimi sunar.

## Özellikler

- ✅ Stack Navigator ile ekranlar arası gezinme
- ✅ Route params ile ekranlar arası veri aktarımı
- ✅ Bottom Tab Navigator ile ana navigasyon
- ✅ Özelleştirilmiş iconlar ve stillendirme
- ✅ Dinamik içerik gösterimi

## Kurulum

### Ön Koşullar

- Node.js ve npm yüklü olmalıdır
- Expo CLI yüklü olmalıdır
- Fiziksel cihazınızda Expo Go uygulaması yüklü olmalıdır

### Adımlar

1. Projeyi klonlayın veya indirin:
```bash
git clone [YOUR_REPOSITORY_URL]
cd TravelApp
```

2. Bağımlılıkları yükleyin:
```bash
npm install
```

3. Uygulamayı başlatın:
```bash
npx expo start
```

4. Expo Go uygulamasını kullanarak QR kodu tarayın veya emülatörde çalıştırın.

## Proje Yapısı

```
TravelApp/
├── App.js                 # Ana uygulama dosyası ve navigasyon yapılandırması
├── screens/
│   ├── HomeScreen.js      # Ana ekran (seyahat lokasyonları listesi)
│   ├── DetailsScreen.js   # Detay ekranı (lokasyon bilgileri)
│   └── SettingsScreen.js  # Ayarlar ekranı
├── assets/                # Görseller ve diğer varlıklar
├── package.json           # Proje bağımlılıkları
└── README.md             # Bu dosya
```

## Kullanılan Teknolojiler

- **React Native**: Mobil uygulama geliştirme framework'ü
- **Expo**: React Native geliştirme platformu
- **React Navigation**: Navigasyon kütüphanesi
  - `@react-navigation/native`: Temel navigasyon paketi
  - `@react-navigation/native-stack`: Stack Navigator
  - `@react-navigation/bottom-tabs`: Bottom Tab Navigator
- **Expo Vector Icons**: Icon kütüphanesi (Ionicons)

## Ekranlar

### Explore Tab (Ana Ekran)
- Seyahat lokasyonlarının listesi (Paris, London, Tokyo)
- Her lokasyon için detay sayfasına geçiş butonu

### Details Screen
- Seçilen lokasyonun adı
- Lokasyonun rating bilgisi
- Rating'e göre dinamik mesaj gösterimi

### Settings Tab
- Uygulama versiyon bilgisi

## Commit Geçmişi

Proje aşağıdaki commit'ler ile geliştirilmiştir:

1. `chore: ilk proje kurulumu` - Proje başlangıcı
2. `feat: proje kurulumu ve navigation bağımlılıklarının kurulumu (Bölüm 1)` - Navigation bağımlılıkları
3. `feat: Home ve Details ekranları ile stack navigator uygulaması (Bölüm 2)` - Stack Navigator
4. `feat: ekranlar arasında veri aktarmak için route params ekleme (Bölüm 3)` - Route params
5. `feat: Explore ve Settings tabları ile bottom tab navigator uygulaması (Bölüm 4)` - Tab Navigator
6. `feat: navigasyona icon'lar ve özel stillendirme ekleme (Bölüm 5)` - Iconlar ve stillendirme

## Lisans

Bu proje eğitim amaçlı geliştirilmiştir.

