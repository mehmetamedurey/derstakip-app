# DersTakip

DersTakip, YKS ve LGS’ye hazırlanan öğrencilerin ne çalıştıklarını kaydetmesine, haftayı planlamasına ve yanlış yaptıkları sorulara geri dönmesine yardımcı olan bir Android uygulamasıdır.

[Türkçe](README.md) · [English](README.en.md)

[Geliştirme blogu](https://derstakipp.hashnode.dev/) · [Geliştiricinin bağlantıları](https://linktr.ee/mehmetamedurey)

## Hangi ihtiyacı karşılıyor?

Bir soru bankasında kaldığınız yeri hatırlamak, bu hafta hangi derse zaman ayırdığınızı görmek ve geçen denemedeki bir yanlışı tekrar çözmek için ayrı ayrı not tutmak zor olabilir. DersTakip bu işleri aynı çalışma kaydı etrafında toplar. Örneğin, “Bugün fizikte hareket konusundan 20 soru çözdüm, 35 dakika sürdü” diye yazdığınızda ders, konu, soru sayısı ve süre kayda dönüşür.

## Çalışırken neler yapabilirsiniz?

Aşağıdaki özellikler [geliştiricinin yazılarında](docs/kaynaklar.md) anlatılır. Bu depo uygulamanın tanıtımını ve belgelerini içerir. Özellikler burada bağımsız olarak test edilmemiştir.

| İhtiyaç | DersTakip’te nasıl karşılanıyor? |
| --- | --- |
| Çalışmayı kaydetmek | Çalışmanızı bir cümleyle anlatabilir, haftalık görevleri düzenleyebilir ve bitirdiğiniz konuları işaretleyebilirsiniz. |
| Kitapta kaldığınız yeri bulmak | Çalışma süresi ve soru sayısının yanında, çözdüğünüz testlere göre her kaynak kitabın ne kadarını bitirdiğinizi görebilirsiniz. |
| Haftayı planlamak | Tamamladığınız konular ve soru çözme temponuz, haftalık ders dağılımını belirlemeye yardımcı olur. Aksayan bir görevi telafi listesine alabilirsiniz. |
| Bir soruyu anlamak | Soru fotoğrafından çözüm adımlarını ve yanıltıcı noktaları inceleyebilirsiniz. Yalnızca ikinci öncülde takıldıysanız odak notuna bunu yazabilirsiniz. |
| Aynı yanlışa geri dönmek | Hata arşivi, yanlışları ilgili alt konuyla birlikte saklar. Aralıklı tekrar, bu soruları ilerleyen günlerde yeniden önünüze getirir. |
| Kaynak kitabı bulmak | Kitap adını eksik ya da farklı yazsanız da cihazdaki katalog eşleşme önerebilir. Kitap aramak için internet bağlantısı gerekmez. |
| Tekrar notu hazırlamak | Kısa özet veya ayrıntılı anlatım seçerek çalışma biçiminize uygun PDF notları oluşturabilirsiniz. |
| Haftaları karşılaştırmak | Grafikler, çalışmanızın derslere nasıl dağıldığını ve bu dağılımın önceki haftalara göre nasıl değiştiğini gösterir. |
| Çalışma serisini izlemek | Seri sayacı çalışma kaydıyla ilerler. Planda dinlenme günü olarak işaretlediğiniz gün seriyi kesmez. |
| Bir oturuma odaklanmak | Pomodoro sayacıyla süre tutabilirsiniz. Sayaç çalışırken uygulamadan ayrıldığınızda odak hatırlatıcısı oturuma dönmenize yardımcı olur. |

## Nasıl geliştirildi?

Android arayüzü Kotlin ve Jetpack Compose ile geliştirildi. Çalışma kayıtları için Cloud Firestore, yönetim ve analiz paneli için Python kullanılıyor. [Mimari belgesi](docs/mimari.md), kayıtlardaki değişikliklerin ekrana nasıl yansıdığını, kitap eşleştirmesinin neden çevrimdışı çalışabildiğini ve PDF notlarının nasıl oluşturulduğunu açıklar.

## Sırada ne var?

[Yol haritası](docs/yol-haritasi.md), geliştiricinin konuya ayrılan çalışmayı deneme sonuçlarıyla ilişkilendirme, mola ihtiyacını tahmin etme ve cihaz üzerinde dil modeli çalıştırma hedeflerini ayrı ayrı açıklar.

## Geri bildirim ve katkı

Bir hata bildirmek veya özellik önermek için deponun **Issues** sekmesindeki ilgili formu kullanabilirsiniz. Belgede eksik ya da hatalı bir bilgi gördüyseniz [katkı rehberindeki](CONTRIBUTING.md) adımları izleyebilirsiniz.

**Geliştirici** · [Mehmet Amed Ürey](https://github.com/mehmetamedurey) · [Kaynak yazılar ve güncelleme tarihleri](docs/kaynaklar.md)

DersTakip’i faydalı buluyorsanız ⭐ vererek destek olabilir, önerilerinizi Issues bölümünde paylaşabilirsiniz.
