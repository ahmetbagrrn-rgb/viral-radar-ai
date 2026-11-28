# Proje durumu — 28.11.2026

> **PROJE İPTAL EDİLDİ — 28.11.2026.** Kullanıcı kararıyla Viral Radar projesi durduruldu. Zamanlanmış araştırma işi devre dışı bırakıldı (GitHub Actions → "Araştırma işi" → Enable workflow ile geri açılabilir). Aşama 2 başlamadı. Gerçek ürün verisi yok.

## Aşama 1: Çalışan çekirdek — TAMAMLANDI (yerel)
| Bileşen | Durum |
|---|---|
| Veritabanı (SQLite, tekrar engelleme, yedek/geri yükleme, bütünlük kontrolü) | Çalışıyor, test edildi |
| Kriter profilleri (zorunlu/tercih/kapalı, doğrulanmamış zorunlu kısıtı) | Çalışıyor, test edildi |
| Puan motorları + öncelik + karar sınıfları | Çalışıyor, test edildi |
| Dinamik takvim + kritik yol | Çalışıyor; 2027+ bayram tarihleri TAHMİNİ (Diyanet'ten doğrulanmalı) |
| Yorum analizi + bot şüphesi | Kural tabanlı çalışıyor; gerçek doğruluk ölçülmedi (altın veri seti yok) |
| Kârlılık (komisyon/dropshipping/stoklu) | Çalışıyor, test edildi |
| Risk ve reklam denetimi | Çalışıyor (hukuki görüş değildir) |
| Bağlantı kuyruğu, CSV/JSON aktarımı, gelen kutusu | Çalışıyor, test edildi |
| Panel (menü 1-4, 8, 10, 11) | Yerelde tüm sayfalar test edildi |
| GitHub Actions (tests, research) | GitHub'da çalıştı: Testler başarılı, araştırma işi elle tetiklendi ve commit etti (28.11.2026) |
| Depo | ahmetbagrrn-rgb/viral-radar-ai — herkese açık (kullanıcı kararı) |
| Streamlit paneli | Yayınlanmadı (kullanıcı girişi gerekli) |

## Gerçek veri
Gerçek ürün sayısı: **0**. Kaynak adaptörleri Aşama 2'de. Demo veri yalnızca test içindir.

## Engeller
- Streamlit yayını kullanıcının GitHub ile girişini gerektirir.
