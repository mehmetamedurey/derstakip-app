# DersTakip’in teknik mimarisi

[Tanıtım](../README.md) · [Yol haritası](yol-haritasi.md) · [Kaynak yazılar](kaynaklar.md)

Bir öğrencinin çalışma notu ekranda nasıl kayda dönüşür? Bu belge, geliştiricinin Eylül ve Aralık yazılarında anlattığı akışı izler. Uygulamanın kaynak kodu bu depoya dâhil değildir.

## Çalışma kaydından ekrana

1. **Öğrenci çalışmasını yazar.** Metin, öğrencinin yapmak istediği işleme göre ayrıştırılır. Bir çalışma kaydında ders, konu, süre, soru sayısı ve belirtilmişse kaynak kitap ayrı alanlara dönüşebilir. Haftalık görev oluşturmak ve konuyu tamamlandı olarak işaretlemek de yazılarda verilen işlem örnekleridir.
2. **Kayıtlar Cloud Firestore’da tutulur.** Teknik yazı, çalışma kayıtları, denemeler ve hata analizleri için ayrı alt koleksiyonlar tarif eder. Örneğin bir çalışma kaydı `study_logs`, bir hata analizi `error_analyses` altında yer alır.
3. **Değişiklik arayüze yansır.** Android istemcisinde arka plan işleri Kotlin Coroutines ile yürütülür. Firestore dinleyicisi (`addSnapshotListener`) verideki değişikliği alır. StateFlow, arayüzün izleyebileceği güncel durumu taşır. Ekranlar Kotlin, Jetpack Compose ve Material Design 3 ile oluşturulur.

## Cihazda kitap eşleştirme

Bir kitap adının katalogdaki yazımı, öğrencinin yazdığı biçimden farklı olabilir. Aralık günlüğünde anlatılan eşleştirme işlemi şu adımlardan oluşur.

- **Türkçe metin normalizasyonu** başlığı ve arama metnini karşılaştırılabilir biçime getirir.
- **Levenshtein uzaklığı** iki yazımı birbirine dönüştürmek için gereken karakter ekleme, silme ve değiştirme sayısını ölçer. **Jaccard benzerliği** iki kümenin ortak öğelerinin birleşimlerine oranını ölçer. Günlük, bu iki ölçünün birlikte kullanıldığını belirtir.
- **Yerel katalog** kitap, ders ve yayınevi eşleşmelerini cihazda önerebilir. Burada anlatılan çevrimdışı işlev kitap aramasıdır. Soru fotoğraflarının analizi ve serbest metnin yorumlanması için aynı çevrimdışı çalışma koşulu doğrulanmış değildir.

## PDF notları

Öğrenci kısa özet veya ayrıntılı anlatım gibi bir biçim seçer. Notun metni HTML, çizimleri SVG olarak hazırlanır. Son adımda cihazın yerel yazdırma mekanizması bu içeriği A4 PDF’e dönüştürür. Günlük yerel PDF dönüşümünü açıklar, not içeriğinin çevrimdışı üretildiğini söylemez.

## Yönetim ve analiz paneli

Geliştirici, Android uygulamasının yanında Python ile hazırlanmış bir yönetim paneli tanımlar. Streamlit panel arayüzünü sunar, Pandas verileri düzenlemek ve incelemek, Plotly ise sonuçları grafikle göstermek için kullanılır. Teknik yazıdaki panel örneği, öğrenci gruplarının verilerini birlikte incelemektir. Öğrencinin uygulamada gördüğü haftalık ders grafikleri Aralık günlüğünde ayrıca anlatılır.

**İlgili okumalar** · [16 Eylül teknik mimari yazısı](kaynaklar.md#teknik-mimari) · [2 Aralık geliştirme günlüğü](kaynaklar.md#gelistirme-gunlugu)
