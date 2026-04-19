# Veri Yapıları Ödevi: Arama ve Sıralama Algoritmaları

Bu proje, veri yapıları ve algoritmalar dersi kapsamında temel arama ve sıralama algoritmalarının Python programlama dili ile gerçekleştirilmesini, çalışma mantıklarının analiz edilmesini ve zaman karmaşıklıklarının (Big-O) karşılaştırılmasını amaçlamaktadır.

## 📌 Proje Açıklaması
Bu çalışma, bilgisayar bilimlerinin temel taşlarından olan veri düzenleme ve veri bulma süreçlerini optimize eden algoritmaları ele alır. Proje kapsamında 2 farklı arama algoritması ve 5 farklı sıralama algoritması implemente edilmiştir.

## 🔍 Algoritmaların Çalışma Mantığı

### 1. Arama Algoritmaları
* **Linear Search (Doğrusal Arama):** Dizideki her elemanı baştan sona tek tek kontrol eder. Aranan eleman bulunana kadar devam eder. Veri kümesi sırasız olsa da çalışabilir.
* **Binary Search (İkili Arama):** Sadece **sıralı** dizilerde çalışır. "Böl ve Yönet" prensibiyle çalışır; diziyi sürekli ikiye bölerek aranan değerin hangi yarıda olduğunu belirler.

### 2. Sıralama Algoritmaları
* **Bubble Sort (Kabarcık):** Komşu iki elemanı karşılaştırıp yer değiştirerek en büyük elemanın her adımda dizinin sonuna "yükselmesini" sağlar.
* **Selection Sort (Seçmeli):** Dizideki en küçük elemanı bulup sırasız kısmın en başındaki elemanla yer değiştirir.
* **Insertion Sort (Araya Ekleme):** Her yeni elemanı, dizinin sıralanmış kısmındaki doğru konuma yerleştirerek ilerler (iskambil kağıdı dizmeye benzer).
* **Merge Sort (Birleştirme):** Diziyi tek eleman kalana kadar ikiye böler, ardından bu parçaları sıralı bir şekilde birleştirerek ana diziyi oluşturur.
* **Quick Sort (Hızlı):** Bir "pivot" eleman seçer; pivot'tan küçükleri sola, büyükleri sağa toplar. Bu işlemi alt diziler için özyinelemeli (recursive) olarak tekrarlar.

## ⏱️ Big-O (Zaman Karmaşıklıkları)

| Algoritma | En İyi (Best) | Ortalama (Average) | En Kötü (Worst) |
| :--- | :--- | :--- | :--- |
| **Linear Search** | $O(1)$ | $O(n)$ | $O(n)$ |
| **Binary Search** | $O(1)$ | $O(\log n)$ | $O(\log n)$ |
| **Bubble Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ |
| **Selection Sort**| $O(n^2)$ | $O(n^2)$ | $O(n^2)$ |
| **Insertion Sort**| $O(n)$ | $O(n^2)$ | $O(n^2)$ |
| **Merge Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ |
| **Quick Sort** | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ |

## 📊 Algoritmaların Karşılaştırılması
* **Küçük Veri Setleri:** Basit yapısı ve düşük overhead (ek maliyet) nedeniyle **Insertion Sort** genellikle küçük dizilerde hızlıdır.
* **Büyük Veri Setleri:** $O(n^2)$ karmaşıklığına sahip algoritmalar (Bubble, Selection) veri miktarı arttıkça çok yavaşlar. Bu durumda $O(n \log n)$ performans sunan **Merge Sort** veya **Quick Sort** tercih edilmelidir.
* **Arama Stratejisi:** Eğer veri seti sık sık aranacaksa, veriyi bir kez sıralayıp **Binary Search** kullanmak, her seferinde Linear Search yapmaktan çok daha verimlidir.

## 🚀 Kodların Nasıl Çalıştırılacağı
1. Bilgisayarınızda Python 3'ün yüklü olduğundan emin olun.
2. Bu repoyu bilgisayarınıza indirin:
   ```bash
   git clone [https://github.com/KULLANICI_ADINIZ/veri-yapilari-odev-arama-siralama.git](https://github.com/KULLANICI_ADINIZ/veri-yapilari-odev-arama-siralama.git)
