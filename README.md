# tahtayoklama - zil.json

Akıllı tahtalardaki `tahtayoklama` (`/home/ogretmen/tahtayoklama/`) yoklama uygulamasının
ders saati çizelgesi. Uygulama bu dosyayı `data/zil.json` yolunda arıyor; dosya
eksikse veya bozuksa uygulama sürekli "DERS SAATİ DIŞI" durumuna düşer ve
yoklama kaydedilemez.

2026-09-14: 11-A tahtasında (192.168.23.228) bu dosya eksikti — 1. ve 2. ders
için yoklama alınamadı. Diğer tahtalardan (233 vb.) alınan çalışan kopya
buraya yedeklendi, aynı zamanda 11-A'ya da kopyalandı.

Okulun zil çizelgesi değişirse bu dosyayı güncelleyip tüm tahtalara
(`/home/ogretmen/tahtayoklama/data/zil.json`, sahip `ogretmen:ogretmen`, izin `644`)
dağıtın — ve Farabi'deki `client/config/zil.json`'u da (bu dosya ondan
bağımsız bir kopya, bkz. dosyanın içindeki `_aciklama`).
