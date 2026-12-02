# komisyon_analiz

Banka komisyon ücretlerini günlük olarak takip eden ve Excel'e yazan otomasyon aracı.

## Kullanım

```bash
pip install -r requirements.txt
playwright install --with-deps chromium
python main.py
```

Ana akış şu bankaları günceller:

- Garanti BBVA
- Yapı Kredi
- İş Bankası
- Akbank
- QNB
- Denizbank
- VakıfBank
- TEB
- Ziraat

Halkbank geçici olarak ana pipeline dışında tutulmuştur. Bunun için `scraper_halkbank.py` verileri çalıştırılmayacak, `HALKBANK` satırı oluşturulmayacak ve mevcut Excel dosyası yeniden oluşturulurken banka satırları kaldırılacaktır.

## Otomatik çalışma

`.github/workflows/daily-scrape.yml` dosyası Türkiye saatiyle her gün 10:00 civarında GitHub Actions üzerinde çalışır ve `komisyonlar_guncel.xlsx` dosyasını günceller.

Halkbank scraper'ı olmadan herhangi bir banka verisi çekilemez veya güvenlik kontrolünden geçemezse ana Excel mevcut haliyle korunur.
