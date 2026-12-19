# Bilişim Kulübü Sunucusu

**Ad Soyad:** Mehmet Kadir Birlik
**Port:** 8009

## Yapılan Adımlar

- **Adım 1 (Makineyi Tanıma):** `free`, `df`, `nproc` ve `ip` komutları kullanılarak sistemin bellek, kök dizin disk alanı, işlemci çekirdeği sayısı ve ağ arayüzleri incelendi.
- **Adım 2 (Kulüp Klasörü):** `kulup` grubu oluşturularak kullanıcı gruba eklendi; `/srv/kulup` dizini oluşturulup sahipliği ve `775` erişim izinleri ayarlandı.
- **Adım 3 (Web Sunucusu):** Nginx kuruldu, `8009` portunu dinleyip `/srv/kulup` dizinini yayınlayacak şekilde yapılandırıldı ve açılışta otomatik başlaması için etkinleştirildi.
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` dosyasındaki satırlardan HTML sayfası üreten `duyuru.sh` betiği tamamlandı, çalıştırma izni verildi ve her 5 dakikada bir çalışacak şekilde cron'a eklendi.
- **Adım 5 (Ağ Kontrolü):** `ss` ile `8009` portunun dinlendiği, `curl -I` ve tarayıcı üzerinden `200 OK` yanıtının döndüğü doğrulandı.
- **Adım 6 (Günlükler):** `journalctl` ile Nginx servis günlüğü, `tail` ile `/var/log/nginx/access.log` erişim günlüğü kontrol edildi.
- **Adım 7 (Yedekleme):** `/srv/kulup` klasörü tarihli sıkıştırılmış arşiv olarak `~/yedek` klasörüne yedeklendi ve arşivin içeriği açılmadan listelendi.

## Yapay Zekâ Kullanımı

Komutların parametrelerini kontrol etmek, `duyuru.sh` betiğindeki satır sayma (`wc -l`) ve tarih (`date`) kısımlarını doğrulamak, örnek dosya içeriklerini ve `README.md` metnini oluşturmak için yapay zekâdan yararlanıldı.
