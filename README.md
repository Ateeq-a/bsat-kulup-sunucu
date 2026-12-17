# BSAT Kulüp Sunucusu

## Öğrenci Bilgileri
- Ad Soyad: ATEIK AHMED MUBARAK HESN
- Port: 8569

## Proje Hakkında
Bu projede, Bilişim Kulübü duyurularını yayınlamak için Linux üzerinde bir web sunucusu kurulmuştur. Nginx kullanılarak duyurular web üzerinden erişilebilir hale getirilmiştir.

## Yapılan Çalışmalar

### Adım 0 – GitHub Deposu
GitHub üzerinde `bsat-kulup-sunucu` adında herkese açık bir depo oluşturuldu. Depo Ubuntu ortamına klonlandı ve Git bağlantısı yapılandırıldı.

### Adım 1 – Makine Bilgileri
Linux sisteminin bellek, disk, işlemci çekirdeği ve ağ bilgileri ilgili komutlarla kontrol edildi. Sonuçlar `kanitlar/1-makine.txt` dosyasına kaydedildi.

### Adım 2 – Kulüp Klasörü ve İzinler
`kulup` grubu oluşturuldu ve kullanıcı bu gruba eklendi. `/srv/kulup` klasörü oluşturularak sahiplik ve erişim izinleri ayarlandı.

### Adım 3 – Nginx Web Sunucusu
Nginx kuruldu ve web sunucusu yapılandırıldı. Sunucunun 8569 portunda çalışması ve `/srv/kulup` klasöründeki sayfaları yayınlaması sağlandı.

### Adım 4 – Duyuru Betiği ve Cron
`duyurular.txt` dosyası oluşturuldu ve duyuruları HTML sayfasına dönüştüren `duyuru.sh` betiği hazırlandı. Cron kullanılarak betiğin her 5 dakikada bir otomatik çalışması sağlandı.

### Adım 5 – Ağ Kontrolü
Sunucunun 8569 portunu dinlediği kontrol edildi. `curl` komutuyla HTTP isteği gönderildi ve 200 OK yanıtı doğrulandı. Web sayfası tarayıcı üzerinden de kontrol edildi.

### Adım 6 – Nginx Günlükleri
Nginx servis günlükleri ve erişim günlükleri incelendi. Sunucu istekleri ve servis olayları kontrol edilerek sonuçlar kaydedildi.

### Adım 7 – Yedekleme
`/srv/kulup` klasörünün tarih içeren sıkıştırılmış yedeği oluşturuldu. Yedek dosyasının içeriği kontrol edildi.

## Yapay Zekâ Kullanımı
ChatGPT aşağıdaki konularda yardımcı araç olarak kullanılmıştır:

- Linux komutlarının ne işe yaradığını anlamak ve kullanımlarını öğrenmek.
- Komut çıktılarının analiz edilmesi, sonuçların yorumlanması ve işlemlerin doğru çalışıp çalışmadığının kontrol edilmesi.
