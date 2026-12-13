# ArduinoTR-HID-PoC

**Uyarı:** Bu proje yalnızca siber güvenlik eğitimi, HID tabanlı vektörleri analiz etme ve savunma mekanizmalarını test etme amacıyla hazırlanmıştır. Yetkisiz sistemlerde kullanılmamalıdır.

## Genel Bakış 
ATmega32U4 mikrodenetleyicili Arduino Pro Micro kullanarak geliştirdiğim USB-HID kavram kanıtı (PoC) ve güvenlik analizi çalışması. Bu kart, dahili USB haberleşme desteği sayesinde bilgisayara takıldığında kendini standart bir klavye (HID) olarak tanıtıp sistemi kandırabilir. Bu sayede saniyeler içinde Win + R kısayolunu tetikleyerek PowerShell konsolunu başlatabilir ve tanımlanan komutları (payload) sanki kullanıcı yazıyormuş gibi sisteme enjekte edebilir.

Standart Arduino Keyboard.h kütüphanesi yalnızca US-EN düzenini desteklediği için Türkçe Q sistemlerde özel karakterler ($, =, /, {, [, i vb.) hatalı basılıyordu. Bu sorunu aşmak için tuş kombinasyonlarını Türkçe düzene göre eşleştiren typeCharTR yapısını yazdım. Ayrıca uzun Base64 dizilerinin kartın kısıtlı geçici belleğini (SRAM) doldurmaması için verileri kalıcı program belleğinde (PROGMEM) tutacak şekilde optimize ettim.

## Donanım
*Projede `Atmega32U4` mikrodenetleyicisine sahip `Arduino Pro Micro (5V / 16Mhz)` geliştirme kartı ve bir adet Micro USB veri kablosu kullanılmıştır.*

![Donanım 1](images/Pro_micro.png)

## Çalışma Mantığı 
1. Kart bilgisayara kendini klavye olarak tanıtıp bağlandıktan sonra sürücülerin tanıması için kısa bir süre (4 saniye) bekler.
2. `Win + R` kısayolu ile çalıştır penceresini açıp PowerShell başlatır.
3. Flash bellekte (`PROGMEM`) tutulan Base64 komutunu Türkçe klavye filtrelemesinden geçirerek çalıştırır.

*Not: Etik ve güvenlik kuralları gereği depodaki kod yalnızca mekanizmayı doğrulayan zararsız bir komut (`start-Process notepad`) içerir.*

## Base64 (UTF-16LE) Komut Üretimi ve Doğrulama 
Test amaçlı kendi komutunuzu PowerShell `-enc` parametresine uygun formata çevirmek için:

**Linux Terminal:**
```bash
echo -n "Start-Process notepad" | iconv -t UTF-16LE | base64 -w 0
```

**Windows PowerShell:**
```powershell
$cmd = 'Start-Process notepad'
[Convert]::ToBase64String([System.Text.Encoding]::Unicode.GetBytes($cmd))
```

### Mevcut Base64 yükünün içeriğini çözüp doğrulamak için:

**Linux Terminal:**
```bash
echo "<BASE64_PAYLOAD>" | base64 -d | iconv -f UTF-16LE
```

**Windows PowerShell:**
```powershell
[System.Text.Encoding]::Unicode.GetString([Convert]::FromBase64String("<BASE64_PAYLOAD>"))
```

## Savunma ve Önlemler 
*Not: Gerçek saldırı senaryolarında saldırganlar zararsız bir program olan notepad'i açmak yerine uzaktaki bir sunucuya ters bağlantı kuran veya bellek üzerinde zararlı kod çalıştıran yükler enjekte edebilirler. Bu tür donanım tabanlı saldırılara karşı aşağıdaki önlemler alınmalıdır.*

* **USB Cihaz Kontrolü:** Bilinmeyen VID/PID değerine sahip HID cihazlarının sisteme bağlanması GPO ve EDR üzerinden kısıtlanmalıdır.
* **Kısayol Kısıtlaması:** Standart kullanıcılar için `Win + R` (çalıştır) iletişim kutusu Grup ilkesi ile devre dışı bırakılabilir.
* **AMSI ve Loglama:** Antimalware Scan Interface (AMSI) her zaman aktif tutulmalı ve PowerShell Script Block Logging (Event ID 4104) açılarak -enc parametreli şüpheli işlemler SIEM üzerinden izlenmelidir.
* **Fiziksel Güvenlik:** Kurumsal sistemlerde kullanılmayan açık USB portları fiziksel olarak kapatılmalı ve bilgisayar başından ayrılırken ekran mutlaka kilitlenmelidir.

## Teknik Terimler Sözlüğü 
* **ATmega32U4:** Dahili USB haberleşme birimine sahip mikrodenetleyicidir. Harici bir dönüştürücüye ihtiyaç duymadan Arduino'nun bilgisayara doğrudan klavye veya fare (HID) olarak tanıtılmasını sağlar.
* **HID (Human Interface Device):** Klavye, fare ve oyun kolu gibi insan-bilgisayar etkileşimini sağlayan standart USB cihaz protokolüdür.
* **PoC (Proof of Concept):** Kavram kanıtı anlamına gelir. Bir güvenlik zafiyetinin veya saldırı mekanizmasının pratikte çalışabildiğini zarar vermeden göstermek için hazırlanan örnek çalışmadır.
* **SRAM (Static Random-Access Memory):** Mikrodenetleyicinin kod çalışırken değişkenleri ve anlık işlemleri tuttuğu hızlı ama kapasitesi kısıtlı (2.5KB) geçici çalışma belleğidir.
* **PROGMEM (Program Memory):** Verilerin kısıtlı çalışma belleği (SRAM) yerine mikrodenetleyicinin daha geniş olan kalıcı program belleğinde (Flash - 32 KB) saklanmasını sağlayan yapıdır.
* **UTF-16LE:** Her karakteri 2 bayt olarak kodlayan metin biçimidir. Windows PowerShell'in -EncodedCommand (-enc) parametresi komutları bu formatta Base64'e çevrilmiş olarak kabul eder.
* **VID / PID (Vendor ID / Product ID):** USB cihazların üreticisini (VID) ve modelini (PID) tanımlayan benzersiz kimlik numaralarıdır. Sistem yöneticileri bu numaralar üzerinden cihaz kısıtlaması yapabilir.
* **GPO (Group Policy Object):** Windows ağlarında yöneticilerin kullanıcı ve bilgisayar ayarlarını (örneğin `Win + R` kısayolunu kapatma veya USB portlarını kısıtlama) merkezi olarak yönetmesini sağlayan ilke aracıdır.
* **EDR (Endpoint Detection and Response):** Uç noktalardaki (bilgisayar ve sunucular) şüpheli davranışları gerçek zamanlı izleyen, tespit eden ve engelleyen gelişmiş güvenlik yazılımıdır.
* **Event ID 4104:** Windows Olay Görüntüleyicisi'nde PowerShell üzerinden çalıştırılan kod bloklarının kaydedildiği olay kimliğidir (Script Block Logging). Gizlenmiş (-enc) komutlarının analizinde kritik öneme sahiptir.
* **SIEM (Security Information and Event Management):** Ağdaki farklı cihaz ve yazılımlardan gelen güvenlik günlüklerini (log) tek merkezde toplayıp analiz eden ve alarm üreten sistemdir.
    














