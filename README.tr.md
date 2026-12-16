# MyBB Türkçe Dil Paketi

[English](README.md) · **Türkçe**

[MyBB](https://mybb.com) forum yazılımı için topluluk tarafından geliştirilen Türkçe dil paketi.
[MyBB Türkiye](https://mybb.tr) tarafından yayımlanır.

| | |
|---|---|
| Uyumlu MyBB sürümü | 1.8.41 (bkz. [CHANGELOG.md](CHANGELOG.md)) |
| İndir | [Releases](../../releases) |
| Duyurular | [mybb.tr](https://mybb.tr) |

## Proje hakkında

MyBB yalnızca İngilizce dağıtılır, çeviriler topluluğa bırakılmıştır. Bu proje, her MyBB sürümüyle birlikte
güncellenen eksiksiz bir Türkçe çeviri sunar. Böylece Türkçe forumlar, dil paketini beklemeden ya da
farklı kaynaklardan birleştirmeden güncelleme yapabilir.

Paket, her zaman şu sırayla yayımlanan üç projeden biridir:

1. **turkish-language-pack** (bu repo): dil dosyaları.
2. **turkish-installer**: Türkçe kurulum sihirbazı ve Türkçe varsayılan ayarlarla resmi MyBB paketi.
3. **turkish-upgrade**: Mevcut bir Türkçe forumu yeni MyBB sürümüne güncellemek için gereken dosyalar.

## Yapılan çalışmalar

- **Tam kapsam.** MyBB 1.8.41'in bütün dil dosyaları çevrildi: ön yüz, Moderatör Kontrol Paneli,
  Yönetici Kontrol Paneli ve yardım belgeleri (104 dosya).
- **Türkçe ayarlar.** 300 forum ayarının başlık, açıklama ve seçenekleri (735 metin), kurulum paketinde değil
  dil paketinde yer alır. Bu sayede mevcut forumlar da paketi yükler yüklemez ayarlar sayfasını Türkçe görür.
- **Gözden geçirilmiş çeviri.** İlk taslak makine çevirisiyle hazırlandı, ardından gözden geçirildi: İngilizce
  kalan metinler, bozuk yer tutucular, tutarsız terimler ve dil bilgisi hataları düzeltildi. Terimler bir
  sözlükte ([GLOSSARY.md](GLOSSARY.md)) sabitlendi, yazımda TDK esas alındı.
- **Düzenleyiciyle uyumlu dosyalar.** Dosyalar, MyBB'nin dil düzenleyicisinin yazdığı biçimdedir. Bu yüzden
  Yönetici Kontrol Panelinden yapılan düzenlemeler ilgisiz değişikliklere yol açmaz.
- **Yayın süreci.** Her yeni MyBB sürümü bir öncekiyle karşılaştırılır, yalnızca yeni ve değişen metinler
  çevrilir. Her değişikliğin PHP sözdizimi otomatik olarak denetlenir, etiketlenen her sürüm zip dosyası
  olarak yayımlanır.

Planlanan: Yönetici Kontrol Paneli açıklamaları ile yardım belgelerindeki ifadelerin, topluluk geri bildirimiyle
elden geçirilmesi.

## Kurulum

1. [Releases](../../releases) sayfasından forumunuzun MyBB sürümüne uygun zip'i indirin.
2. `Upload/` klasörünün **içeriğini** forumunuzun kök dizinine yükleyin
   (`inc/languages/turkish.php` ve `inc/languages/turkish/` klasörü).
3. Yönetici KP → Yapılandırma → Ayarlar → Genel Yapılandırma → **Varsayılan Dil**: `Türkçe`.
4. Yönetici Kontrol Panelini Türkçe kullanmak için: Yönetici KP → Ana Sayfa → Tercihler →
   **Yönetici Kontrol Paneli Dili**.

Baştan Türkçe kurulacak yeni bir forum için [turkish-installer](../../../turkish-installer) reposuna bakın.

## Katkı

Hatalı ya da akıcı olmayan bir çeviri mi gördünüz? [Issue açın](../../issues/new/choose) ya da doğrudan PR
gönderin. Ayrıntılar: [CONTRIBUTING.md](CONTRIBUTING.md) · Terimler: [GLOSSARY.md](GLOSSARY.md)

## Repo düzeni

```
Upload/                       paketin kendisi; içeriği forumun kök dizinine gider
  inc/languages/turkish.php
  inc/languages/turkish/
```

## Lisans

MyBB gibi [LGPL-3.0](LICENSE) lisanslıdır.
