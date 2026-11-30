# Namazım — Android başlangıç sürümü

Bu depo, GitHub Actions üzerinde APK derlemek için hazırlanmıştır. Android Studio gerekmez.

## APK alma
1. Bu klasörün içindeki dosyaları GitHub deposunun kök dizinine yükleyin (ZIP dosyasını değil, ZIP içeriğini).
2. `Actions` sekmesinde `Namazım APK oluştur` iş akışını açın.
3. Tamamlanan çalışmanın içindeki `Namazim-debug-apk` dosyasını indirin.

## Bu ilk prototipte bulunanlar
- Koyu yeşil / altın renkli temel arayüz
- Konum izni isteme ve Aladhan API üzerinden yöntem 13 ile vakitleri çekme
- Namaz durumunu kaydetme ve saat bilgisini gösterme
- 03:00 sonrası yeni gün için işaretleri sıfırlama mantığı
- Kıble açısını API ile hesaplama (pusula sensörü arayüzü henüz tamamlanmadı)
- Namaz bazında alarm aç/kapat tercihlerini yerel olarak saklama

## Henüz tamamlanmayanlar
- Arka planda güvenilir konum güncellemesi ve tam vakit geri sayım doğrulaması
- Gerçek pusula sensörü, yön kalibrasyonu ve yeşil kıble doğrulaması
- Kerahat vakitlerinin hesaplanıp listelenmesi
- Alarm zamanlaması (vakit başı/sonu), ses seçimi ve ses denemesi
- Tam Arapça Kur'an metni ve Diyanet Türkçe meal entegrasyonu

Bu nedenle bu dosya, istenen tüm özellikleri tamamlanmış nihai uygulama değildir; derlenebilir başlangıç prototipidir. Vakit API'si Aladhan kullanır; Diyanet yöntemiyle birebir eşleşme cihaz/yerel takvimle doğrulanmalıdır.
