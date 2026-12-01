# No-Code Web Editörü

> **Kurs:** Bu editör, Udemy üzerindeki eğitim setinin bir parçasıdır. Kursa ve derslere
> [Okan Kaplan – Udemy profili](https://www.udemy.com/user/okan-kaplan-7/) üzerinden ulaşabilirsiniz.

Kurslarda kullanılması amaçlanan, tarayıcı tabanlı bir görsel sayfa editörü. Boş bir çalışma alanında bölümler ve zengin içerikler oluşturabilir, sonucu önizleyebilir ve HTML olarak indirebilirsiniz.

## Başlangıç

1. `index.html` dosyasını güncel bir masaüstü tarayıcısında açın.
2. Bir bölüm ekleyin ve **İçerik ekle** ile düzenleyiciyi açın.
3. Metni düzenleyin veya görsel seçip kırpın. Markdown içeriklerini yapıştırabilirsiniz.
4. **Önizle** ile sayfayı inceleyin, **HTML indir** ile çıktıyı indirin.

Quill, Cropper.js, Marked ve DOMPurify editör dosyasına gömülüdür. Editörün fontları ve üretilen HTML'deki Bootstrap, font, video ve harita gibi bazı kaynaklar internet gerektirebilir. Bu nedenle çıktı tamamen çevrimdışı çalışma garantisi vermez. Yerel dosya önizlemesi ve tarayıcı güvenlik izinleri bazı işlevleri kısıtlayabilir.

## Önemli: Kaydetme ve veri kaybı

Bu sürümde proje JSON'u içe/dışa aktarma, IndexedDB, otomatik kayıt ve sunucuya kaydetme yoktur. Düzenleme yalnızca mevcut tarayıcı oturumunda tutulur. **HTML indirmek, projeyi daha sonra bu editörde yeniden düzenlenebilir hale getirmez.** Sayfayı kapatmadan önce çıktınızı indirin; buna rağmen düzenleme verilerini daha sonra geri yükleyemezsiniz. Yeni proje açarken veya sayfadan ayrılırken tarayıcı uygun gördüğünde uyarı gösterir.

## Özellikler

- Bölümler, görünüm seçimleri, kart stilleri ve düzen ayarları.
- Quill 2 ile metin biçimlendirme; Cropper.js ile yerel görselleri kırpma, döndürme ve çevirme.
- Markdown yapıştırma: temel başlıklar, paragraflar, alıntılar, bağlantılar, kod, listeler ve GitHub tarzı basit tablolar.
- HTML önizleme ve HTML çıktısı.
- İçerik temizleme, bağlantı kısıtlamaları ve izole önizleme gibi savunma önlemleri.

Markdown desteği bütün uzantıları veya her yapıştırma biçimini kapsamaz. Quill tablolarında başlık hücreleri kalın normal hücrelere dönüştürülür; anlamsal `th` bilgisi korunmaz. Medya eklemek ve önizlemek tarayıcı ve sağlayıcı politikalarına bağlıdır.

## Güvenlik ve sınırlar

Bu proje erken aşama bir prototiptir; bağımsız bir güvenlik denetiminden geçmemiştir. Güvenilmeyen içeriklere karşı DOMPurify kullanılır, bazı URL şemaları ve video sağlayıcıları sınırlandırılır, önizleme sandbox içinde çalışır. Bu önlemler tam güvenlik garantisi değildir. HTML çıktısını yayımlamadan önce inceleyin.

Quill 2.0.3 için HTML dışa aktarımına ilişkin CVE-2025-15056 bildirilmiştir. Bu pakette ilgili video ve formül HTML üretimine yönelik yerel koruma, içerik temizleme ve testler eklenmiştir; bunlar resmi bir Quill sürüm düzeltmesi veya kapsamlı güvenlik denetimi değildir. Detay: https://github.com/advisories/GHSA-v3m3-f69x-jf25

## Proje kapsamı

Bu sürüm görsel içerik editörüdür. Genel amaçlı framework/kütüphane kataloğu, görsel node bağlantı motoru ve kurs video sistemi henüz uygulanmamıştır.

## GitHub Pages ile yayınlama

1. Depoya `index.html`, `README.md`, `LICENSE`, `THIRD_PARTY_NOTICES.md` ve `licenses/` dizinini yükleyin.
2. Depo **Settings → Pages** bölümünde kaynağı `Deploy from a branch`, dalı `main`, klasörü `/ (root)` seçin.
3. Yayın adresi `https://<kullanıcı>.github.io/<depo>/` biçiminde olur ve `index.html` doğrudan açılır.

## Erişim hakkında

Bu sürümde öğrenci doğrulaması yoktur. Sayfa herkese açık olduğu için bağlantıyı bilen herkes editörü açabilir; Udemy kursundan gelen ziyaretçi ayrımı yapılmaz. Bu, tek tıkla giriş kolaylığı karşılığında bilinçli olarak kabul edilen bir tercihtir. Yalnızca kayıtlı öğrencilere erişim gerekirse, sayfayı herkese açık yayımlamak yerine kimlik doğrulaması yapan bir sunucu arkasına almak gerekir.

## Dosyalar

- `index.html`: Editör ve içine gömülü istemci kütüphaneleri.
- `LICENSE`: Proje kodu için MIT lisansı.
- `THIRD_PARTY_NOTICES.md`: Üçüncü taraf yazılım ve lisans bilgileri.
- `licenses/`: Üçüncü taraf lisans metinleri.

## Lisans

Proje için, kaynak editörde belirtilen lisansla uyumlu olacak şekilde MIT lisansı hazırlanmıştır. Bu lisans üçüncü taraf kütüphanelerin kendi lisanslarını değiştirmez; bkz. `THIRD_PARTY_NOTICES.md`.
