# netflix-data-analysis
Netflix Veri Analizi (EDA)

Bu proje, Kaggle üzerinde yer alan Netflix Movies and TV Shows veri setini kullanarak platformun içerik yapısını, yıllara göre büyüme trendlerini ve en popüler içerik türlerini inceleyen bir Keşifçi Veri Analizi çalışmasıdır.

 Projenin Amacı

Veri bilimi ve veri görselleştirme tekniklerini kullanarak Netflix kütüphanesindeki içeriklerin dağılımını anlamak ve şu temel sorulara yanıt aramak:

Platformda filmler mi yoksa diziler mi daha baskın?

İçerik üretiminde ve platforma eklenmesinde hangi yıllar zirve yapmıştır?

İzleyicilere sunulan içeriklerde hangi türler (kategoriler) öne çıkmaktadır?

Kullanılan Teknolojiler ve Kütüphaneler

Python 3

JupyterLab / Jupyter Notebook

Pandas: Veri manipülasyonu, eksik veri kontrolü ve metin parçalama işlemleri için.

Matplotlib: Veri görselleştirme (çubuk ve pasta grafikleri) için.

 Temel Bulgular ve Çıkarımlar

İçerik Türü Dağılımı (Film vs. Dizi):
Netflix arşivinin yaklaşık %69.6'sı Filmlerden (Movie), %30.4'ü ise Dizilerden (TV Show) oluşmaktadır.

Yıllara Göre İçerik Artışı:
Son 15 yıllık veriler incelendiğinde içerik sayısının düzenli olarak arttığı ve 2018 yılının yayınlanan içerik sayısı bakımından zirve noktası olduğu görülmüştür.

En Popüler Kategoriler:
İçerik türleri analiz edildiğinde en çok yer verilen kategorilerin sırasıyla International Movies (2752), Dramas (2427) ve Comedies (1674) olduğu tespit edilmiştir.

Veri Kalitesi:
Başlık, tür ve yayın yılı gibi temel sütunlarda hiç eksik veri bulunmazken; yönetmen (director) ve ülke (country) sütunlarında eksik veriler olduğu gözlemlenmiştir.

 Nasıl Çalıştırılır?

Bu repoyu bilgisayarınıza klonlayın veya .ipynb dosyasını indirin.

Kaggle'dan netflix_titles.csv veri setini indirip notebook ile aynı dizine koyun.

Jupyter Notebook üzerinden hücreleri sırasıyla çalıştırın.
