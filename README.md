# ESP32 Captive Portal
ESP32 tabanlı mikrodenetleyiciler üzerinde Wi-Fi Access Point (AP), DNS yönlendirme ve HTTP Captive Portal veri akışını yakalamak amacıyla geliştirilmiş, harici kütüphane gerektirmeyen bir Arduino/ESP32 projesidir.

---

## Özellikler

* **Yapılandırılabilir SSID & Güvenlik Modu:** `AP_SSID` ile yayınlanacak ağ adı belirlenir; `AP_PASS` boş bırakılırsa açık (şifresiz) ağ, 8+ karakter verilirse WPA2 şifreli ağ oluşturulur.
* **DNS Catch-All Yönlendirmesi:** Tüm alan adları (`*`) ESP32'nin AP IP adresine (`192.168.4.1`) yönlendirilir.
* **LittleFS Kalıcı Kayıt:** Form üzerinden gönderilen veriler `115200` baud Serial Monitor'e yazdırılır ve ESP32 flash belleğindeki `/creds.txt` dosyasına satır satır eklenir.
* **Seri Port Komutları:** Serial Monitor üzerinden `d`, `c` ve `h` komutlarıyla kayıt yönetimi yapılabilir.

---

## Donanım ve Yazılım Gereksinimleri

* **Kart:** ESP32 / ESP32-S3 / ESP32-C3 (ilgili kart Arduino IDE'de seçilmelidir)
* **Geliştirme Ortamı:** Arduino IDE + esp32 board paketi
* **Dahili Kütüphaneler:** `WiFi.h`, `DNSServer.h`, `WebServer.h`, `LittleFS.h` (harici kütüphane kurulumu gerekmez)

---

## Kurulum ve Kullanım

1. Kodda `AP_SSID` ve isteğe bağlı olarak `AP_PASS` değerlerini düzenleyin.
2. Arduino IDE'de "Tools > Board" menüsünden kendi ESP32 kartınızı ve ilgili portu seçin.
3. Kodu derleyip ESP32'ye yükleyin.
4. Serial Monitorü açın ve hızı 115200 baud olarak ayarlayın.

### Serial Monitor Komutları

| Komut | Açıklama |
| :--- | :--- |
| `d` + Enter | `/creds.txt` içindeki kayıtlı verileri Serial Monitor'e döker |
| `c` + Enter | `/creds.txt` dosyasını siler |
| `h` + Enter | Kullanılabilir seri port komutlarını listeler |

---

## Ekran Görüntüleri ve Çalışma Kanıtları
### ESP32 Çalışırken Görünüm

<p align="center">
  <img src="images/esp32.png" alt="ESP32 Çalışırken" width="300" />
</p>

### Captive Portal Ekranı
![Serial Monitor Çıktısı](images/captive-portal.png)


### Serial Monitor Çıktısı (115200 Baud)
![Serial Monitor Çıktısı](images/serial-monitor.png)

---

## Bilinen Davranışlar ve Test Notları

* İşletim sistemlerinin (özellikle iOS, Android ve Windows) Captive Network Assistant / ağ doğrulama mekanizmaları, internet erişimi olmayan veya yalnızca HTTP (80. port) üzerinden yanıt veren test ortamlarında her cihazda/sürümde otomatik pencereyi garanti etmeyebilir.
* Test sırasında cihazda daha önce kaydedilmiş aynı SSID varsa **Ağı Unut** yapıp yeniden bağlanmak ve tarayıcıdan `http://192.168.4.1` adresini kontrol etmek yardımcı olur.
