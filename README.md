# Bilişim Kulübü Web Sunucusu

**Hazırlayan:** Burak ÖZGEN

**Sunucu Portu:** 8055

## Proje Hakkında ve Yapılan Adımlar

Bu proje, Bilişim Sistemleri Altyapı ve Teknolojileri dersi kapsamında Linux ortamında Nginx web sunucusu kurulumu, otomasyon betikleri, zamanlanmış görevler ve sistem yönetimi adımlarını içeren dönem ödevidir.

* **Adım 0 (Depoyu Alma):** `bsat-kulup-sunucu` adıyla herkese açık bir GitHub deposu oluşturuldu, SSH anahtarı tanımlanarak yerel Linux ortamına klonlandı ve `kanitlar/` dizini hazırlandı.

* **Adım 1 (Makineyi Tanıma):** Sistemin bellek durumu (`free`), disk kullanımı (`df`), işlemci çekirdek sayısı (`nproc`) ve ağ arayüzleri (`ip`) incelenerek çıktılar `kanitlar/1-makine.txt` dosyasına kaydedildi.

* **Adım 2 (Kulüp Klasörü):** `kulup` kullanıcı grubu oluşturuldu, web dosyalarının barınacağı `/srv/kulup` dizini açılarak sahiplik ve erişim izinleri (`drwxrwxr-x`) yapılandırıldı.

* **Adım 3 (Web Sunucusu):** Nginx web sunucusu kuruldu, yapılandırma dosyası belirlenen özel porta ve `/srv/kulup` kök dizinine yönlendirilerek servis etkinleştirildi.

* **Adım 4 (Duyuru Betiği):** `duyurular.txt` dosyasındaki satırları okuyup HTML sayfasına dönüştüren `duyuru.sh` betiği tamamlandı, çalıştırma izni verildi ve 5 dakikada bir çalışacak şekilde `cron` görevine eklendi.

* **Adım 5 (Ağdan Kontrol):** `ss` komutu ile belirlenen portun dinlendiği doğrulandı ve `curl` ile yerel sunucuya istek atılarak `200 OK` HTTP yanıtı alındığı kanıtlandı.

* **Adım 6 (Günlüklere Bakma):** Nginx servisine ait systemd günlükleri (`journalctl`) ve sunucu erişim günlüklerinin (`/var/log/nginx/access.log`) son satırları incelenerek kaydedildi.

* **Adım 7 (Yedek Alma):** `/srv/kulup` dizininin içeriği `tar` komutu kullanılarak günün tarihini taşıyan sıkıştırılmış bir arşiv dosyasına yedeklendi ve içeriği doğrulandı.

## Yapay Zekâ Kullanımı

Bu ödev kapsamında kabuk betiğindeki (`duyuru.sh`) sözdizimi kontrolleri, dokümantasyon şablonunun oluşturulması ve Git sürüm kontrol adımlarının planlanması süreçlerinde yapay zekâ araçlarından yararlanılmıştır. Sistem üzerinde çalıştırılan tüm Linux komutları ve üretilen kanıt çıktıları birebir tarafımca uygulanıp incelenmiştir.