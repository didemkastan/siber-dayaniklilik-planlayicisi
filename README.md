# Siber Dayanıklılık Yatırım ve İyileştirme Planlayıcısı

[English](README.en.md)

Bir kurumda güvenlikle ilgili eksikler belirlendiğinde yönetimin önünde üç soru vardır:

- Hangi işi önce yapmalıyız?
- Elimizdeki bütçe neye yeter?
- Ekibimiz bu işleri ne kadar sürede tamamlayabilir?

Bu sorulara tek ekrandan cevap verebilmek için bir karar destek prototipi geliştirdim.

## Nasıl çalışıyor?

Kurum türünü seçiyoruz: telekom, özel hastane veya e-ticaret. Her biri için altı örnek iyileştirme işi var.

Her işin olası zararını ve gerçekleşme ihtimalini 1 ile 5 arasında değerlendiriyoruz. Bu iki puanı çarparak hangi işlerin daha öncelikli olduğunu belirliyoruz. Ardından bütçeyi ve ekiplerin ayırabileceği süreyi giriyoruz.

Araç üç farklı planı karşılaştırıyor:

| Seçenek | Ne gösterir? |
| --- | --- |
| Önce en önemli işler | Yüksek riskli işlerin gerektirdiği bütçe ve süre |
| Bu bütçeyle yapılabilen işler | Mevcut bütçeye göre öncelikli işler |
| Tüm işler | Açık işlerin tamamını yapabilmek için gereken kaynak |

Bir iş yüksek risk taşıyorsa ve plan dışında bırakılmak istenirse bunun nedeni kaydediliyor. Harcaması olan veya tamamlanan işler yanlışlıkla listeden çıkarılamıyor.

## Bir örnek

Her kurumun 850.000 TL bütçesi olduğunu düşünelim. Örnek verilerle yaptığım testin sonuçları:

| Kurum | Planlanan iş | Planlanan tutar | İş günü |
| --- | ---: | ---: | ---: |
| Telekom | 4 / 6 | 825.000 TL | 72 |
| Özel hastane | 5 / 6 | 820.000 TL | 82 |
| E-ticaret | 5 / 6 | 780.000 TL | 70 |

Yönetici, hangi işlerin yapılabileceğini, hangilerinin beklediğini ve ne kadar ek bütçe veya ekip süresi gerektiğini görebiliyor. Harcanan para, ödenmesi beklenen para ve gelecekte ayrılacak para ayrı ayrı gösteriliyor.

## Ne kazandırır?

- Güvenlik ihtiyaçlarını anlaşılır bir yatırım planına dönüştürür.
- Bütçe görüşmelerinde farklı seçenekleri karşılaştırmayı kolaylaştırır.
- Kararların nedenlerini ve işlerin ilerleyişini görünür kılar.
- Yönetim için iki sayfalık bir rapor, ayrıntılı inceleme için tablo çıktısı hazırlar.

## Örnek yönetim raporu

Uygulamanın oluşturduğu iki sayfalık rapor (kurgusal telekom örneği):

![Yönetim raporu, bütçe ve üç seçenek](rapor-1.jpg)

[İş listesi ve takvimi görüntüle](rapor-2.jpg).

## Projenin kapsamı

Bu, bağımsız bir iş geliştirme çalışmasıdır. Örnek veriler kurgusaldır. Gerçek bir kurumun güvenliğini ölçmez, resmî belge veya güvenlik garantisi sunmaz. Yönetmelik atıfları, görüşe açılan taslak metne dayanır.

Çalışan prototip özel erişimdedir; bu sayfada yalnızca proje tanıtımı paylaşılmaktadır. Kaynak kodu açık kaynak olarak yayımlanmamıştır.

**Didem Kaştan** · İş geliştirme, iş analizi, veri analitiği ve yazılım testleri
