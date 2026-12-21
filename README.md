[minigo_teknik_dok_mantasyon_ve_mimari_zeti_readme.md](https://github.com/user-attachments/files/36640206/minigo_teknik_dok_mantasyon_ve_mimari_zeti_readme.md)
# miniGo: Ekransız Modüler Fiziksel Kodlama Kiti

> **Not:** Bu depo, **miniGo** projesinin yüksek seviyeli sistem mimarisini, donanım blok diyagramını ve yazılım akış şemasını jüri/değerlendirme komitesi için özetlemek amacıyla oluşturulmuştur. Proje ticari bir ürün olarak konumlandırıldığından ve fikrî mülkiyet/patent potansiyeli taşıdığından kaynak kodlar ve PCB şemaları bu depoda açık olarak paylaşılmamaktadır.

---

## 1. Sistem Mimarisi (Blok Diyagram)

miniGo, ana kontrol ünitesi (**Start Hub**) ve birbirine manyetik pogo-pin konnektörlerle eklenen modüler komut bloklarından oluşur. Bloklar arasındaki veri iletişimi, ana ünite üzerinde ekstra GPIO pini gerektirmeden **74HC165** paralel-giriş/seri-çıkış kaydırma kaydedici (shift register) zinciri ile sağlanır.

```mermaid
graph LR
    subgraph HUB["Ana Kontrol Ünitesi (Start Hub)"]
        MCU["ESP32-S3<br/>Mikrodenetleyici"]
        BTN["Çalıştır / Durdur<br/>Butonu"]
        OUT["LED / Buzzer /<br/>Eylem Çıktısı"]
        PWR["Güç Yönetimi<br/>(Batarya / USB-C)"]
    end

    subgraph B1["Komut Bloğu 1"]
        SR1["74HC165<br/>(Blok ID: İleri)"]
    end

    subgraph B2["Komut Bloğu 2"]
        SR2["74HC165<br/>(Blok ID: Sağa Dön)"]
    end

    subgraph BN["Komut Bloğu N"]
        SRN["74HC165<br/>(Blok ID: Döngü/Eylem)"]
    end

    PWR --> MCU
    BTN --> MCU
    MCU --> OUT
    MCU -- "Manyetik Pogo-Pin<br/>(CLK, LOAD, MISO, 3.3V, GND)" --> SR1
    SR1 -- "Seri Veri Zinciri" --> SR2
    SR2 -- "Seri Veri Zinciri" --> SRN
```

---

## 2. Yazılım Akış Şeması (Flowchart)

Kullanıcının fiziksel blokları dizip çalıştır butonuna basmasından itibaren gerçekleşen girdi–işlem–çıktı akışı aşağıdadır:

```mermaid
flowchart TD
    A(["Başla / Bekleme Modu"]) --> B{"Çalıştır Butonuna<br/>Basıldı mı?"}
    B -- Hayır --> A
    B -- Evet --> C["74HC165 Zincirine<br/>Paralel Yükleme (LOAD) Sinyali Gönder"]
    C --> D["Saat (CLK) Darbeleriyle<br/>Tüm Blok ID'lerini Seri Olarak Oku"]
    D --> E["Debouncing & Sözdizimi<br/>Doğrulaması Yap"]
    E --> F{"Dizi Geçerli mi?"}
    F -- Hayır --> G["Hata LED'i ve<br/>Sesli Uyarı Ver"]
    G --> A
    F -- Evet --> H["Komutları Sırayla Yürüt<br/>(Adım Adım LED Geri Bildirim)"]
    H --> I{"Son Blok<br/>Tamamlandı mı?"}
    I -- Hayır --> H
    I -- Evet --> J["Tamamlandı Bildirimi Ver"]
    J --> A
```

---

## 3. Teknik Özellik Özeti (Spec Sheet)

| Bileşen / Özellik | Değer / Açıklama |
| :--- | :--- |
| **Ana Kontrolcü** | ESP32-S3 (Çift çekirdek, düşük güç tüketimi) |
| **Blok Okuma Mimarisi** | 74HC165 Paralel-Giriş / Seri-Çıkış Kaydırma Kaydedici Zinciri |
| **Bağlantı Arayüzü** | Manyetik Pogo-Pin Konnektör (Ters takılmaya dayanıklı, tak-çalıştır) |
| **Gömülü Yazılım** | C / C++ |
| **Veri Güvenliği & KVKK** | %100 Çevrimdışı (Offline) çalışma; kişisel veri, ses veya görüntü toplanmaz |
| **Mevcut Durum** | Breadboard doğrulaması tamamlandı (PCB üretim/teslimat aşamasında) |

---

## 4. İletişim ve Demo
* **Proje Yürütücüsü:** Abdullah TEMEL
* **Prototip Demo Videosu:** *[Breadboard çalışma videosunun YouTube Liste Dışı veya Google Drive bağlantısı buraya eklenecektir]*
