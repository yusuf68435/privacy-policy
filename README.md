# Saç & Sağlık Takip

Saçkıran (alopesi) ve genel sağlık takibi için, tamamen **cihazda çalışan** bir web uygulaması. Hiçbir veri sunucuya gönderilmez; her şey tarayıcının yerel deposunda (localStorage) tutulur.

## Özellikler

- **📸 Saçkıran takibi** — Tarih, bölge, tahmini boyut, durum (yeni/stabil/kötüleşti/iyileşiyor), kaşıntı şiddeti ve **fotoğraf** ile kayıt. Fotoğraflar zaman içindeki değişimi karşılaştırmak için saklanır.
- **💊 İlaç / tedavi hatırlatıcı** — İlaç, krem, vitamin tanımla; günlük/haftalık/gerektikçe sıklık ve saatler belirle; "Bugün" ekranından alınanları işaretle.
- **📔 Belirti & sağlık günlüğü** — Günlük stres, uyku, ruh hali, kaşıntı/dökülme şiddeti, belirtiler ve beslenme notları.
- **🗓️ Doktor randevu/notları** — Yaklaşan randevular ve geçmiş muayene notları.
- **⬇️⬆️ Yedek al / geri yükle** — Tüm veriyi JSON olarak dışa/içe aktarma (cihaz değiştirirken veri kaybını önler).

## Kullanım

`index.html` dosyasını bir tarayıcıda açmanız yeterli. GitHub Pages ile yayınlandığında telefon ana ekranına "uygulama" olarak da eklenebilir (PWA — çevrimdışı çalışır).

## Önemli

Bu uygulama tıbbi tavsiye vermez ve hekim muayenesinin yerini tutmaz. Tedaviyle ilgili kararları doktorunuzla görüşün.

## Gizlilik

Veriler yalnızca kullandığınız cihazda/tarayıcıda saklanır. Tarayıcı verilerini temizlerseniz veya farklı bir cihaza geçerseniz veriler taşınmaz — düzenli olarak "Yedek Al" özelliğini kullanın.
