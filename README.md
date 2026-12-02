# MÜDEK Değerlendirme Ajanı

Türkiye'deki mühendislik lisans programlarının MÜDEK ölçütlerine göre değerlendirilmesi için çalışma deposu.

## Klasör yapısı

```
bilgi-bankasi/
  olcutler/
    v3.0/            MÜDEK Değerlendirme Ölçütleri, sürüm 3.0 belgeleri
    v3.1/            MÜDEK Değerlendirme Ölçütleri, sürüm 3.1 belgeleri
degerlendirmeler/
  _sablon/           Yeni değerlendirme için kopyalanacak şablon
  <yil>-<universite>-<program>/
    degerlendirme.md     Künye, ölçüt bazında bulgular, durum
    kaynaklar.md         Dosyalar, web sayfaları, veri odası
    onceki-bulgular.md   Yalnızca ara değerlendirmelerde
    dosyalar/            Programa ait kanıt dosyaları
```

## Yeni değerlendirme başlatma

1. `degerlendirmeler/_sablon/` klasörünü `degerlendirmeler/<yil>-<universite>-<program>/` adıyla kopyalayın.
2. `degerlendirme.md` dosyasındaki künyeyi doldurun: program, yıl, ölçüt sürümü, değerlendirme türü.
3. `kaynaklar.md` dosyasına dosyaları, web adreslerini ve veri odası bağlantısını ekleyin.
4. Ara değerlendirmeyse önceki bulguları `onceki-bulgular.md` dosyasına girin.

## Güvenlik

Veri odası şifreleri, erişim anahtarları ve kişisel veriler bu depoya **yazılmaz**. `kaynaklar.md` yalnızca bağlantıyı içerir.
