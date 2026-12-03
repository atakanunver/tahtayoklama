# Akıllı Tahta Yoklama ve Yönetim Sistemi

Akıllı Tahtalar İçin Dokunmatik Yoklama, Zil Çizelgesi ve Merkezi Yönetim Panosu

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyQt6-Touch%20UI-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt6">
  <img src="https://img.shields.io/badge/FastAPI-Dashboard-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SQLite-WAL%20Mode-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/License-AGPL%20v3-blue?style=flat-square" alt="License: AGPL v3">
</p>

<p align="center">
  <img src="docs/img/tahta_yoklama_arayuz.png" width="750" alt="Akıllı Tahta Dokunmatik Yoklama Arayüzü" />
</p>

Bu proje; Şehit Murat Ustaoğlu Anadolu Lisesi akıllı tahtalarında (Pardus ETAP) çalışan dokunmatik sınıf yoklama istemcisini, dinamik ders/zil saatleri senkronizasyonunu (`zil.json`), merkezi web yönetim panosunu ve uzaktan tahta denetim mekanizmalarını içeren okul operasyon altyapısıdır.

<table>
  <tr>
    <td><img src="docs/ekranlar/tahta-yoklama.png" alt="Touch attendance screen on the smart board" /></td>
    <td><img src="docs/ekranlar/pano-ders-izgarasi.png" alt="Dashboard lesson grid" /></td>
  </tr>
  <tr>
    <td><img src="docs/ekranlar/pano-bugun.png" alt="Dashboard daily summary" /></td>
    <td><img src="docs/ekranlar/pano-rapor.png" alt="Dashboard absence report" /></td>
  </tr>
</table>

*Screenshots use fictitious demo data only: the touch attendance client (top left) and the web dashboard's lesson grid, daily summary and absence report.*

> **Smart Board Attendance & Management:** Interactive touch-screen attendance interface for Pardus ETAP interactive displays, automated bell schedule synchronization (`zil.json`), centralized administrative dashboard, and remote board management with emergency siren/announcement broadcasting.

---

## Öne Çıkan Özellikler

- ✋ **Dokunmatik Tahta Yoklama İstemcisi:** Akıllı tahtalarda çalışan hafif PyQt6 arayüzü. Öğretmenler ders başlangıcında sınıf listesi üzerinden tek dokunuşla gelmeyen öğrencileri işaretleyip yoklamayı doğrudan kaydeder.
- ⏰ **Dinamik Zil ve Ders Çizelgesi (`zil.json`):** Okulun günlük 8 derslik zaman çizelgesini yönetir. Teneffüslerde yoklama ekranını kilitler, ders saati dışında yetkisiz müdahaleyi önler ve dersin kalan dakikasını gösterir.
- 📊 **Merkezi Yönetim Panosu (`dashboard/`):** İdare ve nöbetçi öğretmenler için tüm sınıfların yoklama durumunu, eksik öğrenci listesini ve tahtaların anlık çevrim içi durumunu gösteren web paneli.
- 🖥️ **Uzaktan Tahta Yönetimi:** Panel üzerinden sınıfların ekran önizlemesini alma, uzaktan ekranı kilitleme/açma, tahtayı kapatma veya yeniden başlatma.
- 🚨 **Acil Durum Siren ve Tahliye Anonsu:** Olası acil durumlarda (deprem, yangın vb.) tek tuşla tüm tahtalarda yüksek sesli siren çaldırma ve ekranda tahliye yönlendirmesi gösterme.
- 📨 **Otomatik Veli SMS Bildirimi:** Sabah 1. ders yoklaması tamamlandığında, devamsız öğrencilerin velilerine SMS gönderimi için SMS sistemiyle salt-okunur SQLite eşitlemesi.

---

## Mimari ve Veri Akışı

```mermaid
flowchart TD
  subgraph TAHTALAR["Sınıf Akıllı Tahtaları (Pardus ETAP)"]
    YoklamaUI["Dokunmatik Arayüz<br/>(yoklama.py · PyQt6)"]
    TahtaIstemci["Nabız ve Eşitleme Servisi<br/>(tahta_istemci.py)"]
    ZilConfig["Yerel Ders Saati<br/>(data/zil.json)"]
    
    ZilConfig --> YoklamaUI
    YoklamaUI -->|Yerel Kayıt & Tetikleme| TahtaIstemci
  end

  subgraph SUNUCU["Merkezi Yoklama Sunucusu (Farabi :80)"]
    DashboardAPI["FastAPI / Dashboard<br/>(server.py)"]
    YoklamaDB[("SQLite WAL Veritabanı<br/>(yoklama_pano.db)")]
    DashboardAPI <--> YoklamaDB
  end

  subgraph IDARE_PANEL["İdare ve Nöbetçi Ekranları"]
    WebPano["Merkezi Web Panosu<br/>(Canlı Yoklama & Tahta Durumu)"]
    UzaktanKontrol["Uzaktan Tahta Yönetimi<br/>(Kapatma · Kilit · Ekran Önizleme)"]
    SirenModul["Acil Durum Siren / Anons"]
    
    WebPano --> DashboardAPI
    UzaktanKontrol --> DashboardAPI
    SirenModul --> DashboardAPI
  end

  subgraph SMS_SERVISI["İletişim Katmanı"]
    SMSApp["farabi-smssistemi (:8020)<br/>Veli Devamsızlık SMS Otomasyonu"]
  end

  TahtaIstemci -->|HTTP POST Token Doğrulamalı Nabız| DashboardAPI
  TahtaIstemci -->|HTTP POST Yoklama Verisi| DashboardAPI
  DashboardAPI -.->|SSH / Sinyal| TAHTALAR
  SMSApp -->|Salt-Okunur SQLite Sorgusu| YoklamaDB
```

---

## Ekran Görüntüleri Galerisi

| Dokunmatik Tahta Yoklama Arayüzü | Okul Yönetim Panosu & Veri Merkezi |
|:---:|:---:|
| <img src="docs/img/tahta_yoklama_arayuz.png" width="450" alt="Tahta Yoklama Ekranı" /> | <img src="docs/img/pano_okul_ana.png" width="450" alt="Yönetim Panosu" /> |
| **Canlı Uzaktan Tahta Yönetimi** | **Sistem & Donanım Durumu İzleme** |
| <img src="docs/img/pano_uzaktan_yonetim.png" width="450" alt="Uzaktan Yönetim" /> | <img src="docs/img/pano_sistem_durumu.png" width="450" alt="Sistem Durumu" /> |

---

## Ders Saati Çizelgesi Yapısı (`zil.json`)

Akıllı tahtalar ders saatlerini yerel `zil.json` dosyasından okur. Örnek çizelge yapısı:

```json
{
  "_aciklama": "Şehit Murat Ustaoğlu Anadolu Lisesi ders saatleri çizelgesi",
  "gunluk_ders_sayisi": 8,
  "dersler": [
    { "ders": 1, "baslangic": "08:30", "bitis": "09:10" },
    { "ders": 2, "baslangic": "09:25", "bitis": "10:05" },
    { "ders": 3, "baslangic": "10:15", "bitis": "10:55" },
    { "ders": 4, "baslangic": "11:05", "bitis": "11:45" },
    { "ders": 5, "baslangic": "11:55", "bitis": "12:35" },
    { "ders": 6, "baslangic": "13:20", "bitis": "14:00" },
    { "ders": 7, "baslangic": "14:10", "bitis": "14:50" },
    { "ders": 8, "baslangic": "15:00", "bitis": "15:40" }
  ]
}
```

> **Önemli Not:** `zil.json` dosyası tahtada eksik olduğunda veya bozulduğunda yoklama istemcisi *"DERS SAATİ DIŞI"* uyarısı vererek kilitlenir. Okul zil saatleri değiştiğinde güncel dosya tüm tahtalara (`/home/ogretmen/tahtayoklama/data/zil.json`) dağıtılmalıdır.

---

## Temel API Uç Noktaları

| Yöntem | Uç Nokta | Açıklama |
|---|---|---|
| `POST` | `/api/v1/tahta/nabiz` | Tahtanın çevrim içi durumunu ve aktif dersini bildirir |
| `POST` | `/api/v1/tahta/yoklama` | Dokunmatik ekrandan alınan ders yoklamasını sunucuya aktarır |
| `GET` | `/api/okul/yoklama-ozet` | Günlük sınıf bazlı devamsızlık ve mevcudiyet durumunu döndürür |
| `POST` | `/api/v1/tahta/komut` | Belirli bir tahtaya uzaktan kapatma/kilit komutu gönderir |
| `POST` | `/api/v1/acil-durum` | Okul geneli siren ve acil tahliye anonsunu tetikler |

---

## Kurulum ve Dağıtım

İstemci ve sunucu kodları monorepo içerisinde yer almaktadır:
- **Merkezi Pano Sunucusu:** [yenifarabi/tahtayoklama/dashboard](https://github.com/atakanunver/yenifarabi/tree/master/tahtayoklama/dashboard)
- **Tahta Dokunmatik Uygulaması:** [yenifarabi/tahtayoklama](https://github.com/atakanunver/yenifarabi/tree/master/tahtayoklama)

```bash
# Depoyu klonlayın
git clone https://github.com/atakanunver/tahtayoklama.git
cd tahtayoklama

# Tahtaya zil.json dağıtımı örneği
sudo cp zil.json /home/ogretmen/tahtayoklama/data/zil.json
sudo chown ogretmen:ogretmen /home/ogretmen/tahtayoklama/data/zil.json
```

---

## Lisans

Bu proje **GNU Affero General Public License v3.0 (AGPL-3.0)** ile lisanslanmıştır. Detaylar için [`LICENSE`](LICENSE) dosyasını inceleyebilirsiniz.

---

## Geliştirici ve Okul

**Şehit Murat Ustaoğlu Anadolu Lisesi** — Kurşunlu / Çankırı  
Bilişim Teknolojileri Öğretmenliği · Geliştirici: **Atakan Ünver**
