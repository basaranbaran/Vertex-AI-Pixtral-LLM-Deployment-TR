# İzleme

> **Çalıştırılacağı Yer:** Google Cloud Konsolu / Web Tarayıcısı

![Pixtral Model İzleme Gösterge Tablosu](../photos/image-2.png)

Bu gösterge tablosu, Vertex AI üzerinde çalışan Pixtral-12B-2409 modelinin operasyonel sürecini izlemek için oluşturulmuştur. Modelin bağlı olduğu endpoint'teki kaynak kullanımını, sistem performansını ve ağ trafiğini gerçek zamanlı olarak izlemenizi sağlar.

## 1. İzlenen Metrikler

| Metrik Adı | Kaynak | Açıklama | Önem |
| :--- | :--- | :--- | :--- |
| **CPU Utilization (CPU Kullanımı)** | Vertex Endpoint | Kullanılan CPU kaynaklarının yüzdesini gösterir. | Yüksek CPU kullanımı, işlem darboğazlarını veya yetersiz işlem gücünü işaret edebilir. |
| **Accelerator Memory Usage (Hızlandırıcı Bellek Kullanımı)** | GPU | GPU bellek kullanım yüzdesini ölçer. | GPU bellek sınırlarına yaklaşmak, Bellek Yetersizliği (OOM) hatalarına yol açabilir. |
| **Memory Usage (Bellek Kullanımı)** | Vertex Endpoint | Genel RAM kullanımını izler. | Bellek sızıntılarını veya verimsiz kaynak tahsisini tespit etmeye yardımcı olur. |
| **Network Bytes Sent / Received (Gönderilen / Alınan Ağ Baytları)** | Vertex Endpoint | Modelden gönderilen ve modele alınan veri miktarını takip eder. | Yüksek veya dengesiz trafik, performans veya ölçeklendirme sorunlarını gösterebilir. |
| **Prediction Latency (p95) (Tahmin Gecikmesi)** | Vertex Endpoint | Model tahminleri için yanıt süresini ölçer (95. yüzdelik dilim). | Artan gecikme, sistemin aşırı yüklendiğini veya çıkarım performansının yavaşladığını gösterebilir. |
| **Prediction Count (Tahmin Sayısı)** | Vertex Endpoint | Zaman içindeki tahmin isteklerinin sayısını sayar. | Kullanım modellerini ve otomatik ölçeklendirme davranışını analiz etmek için faydalıdır. |

## 2. Gösterge Tablosu Detayları

*   **Dashboard Name (Gösterge Tablosu Adı)**: Pixtral-Model-Monitoring
*   **Project ID**: llm-development-XXXX
*   **Created on (Oluşturulma Tarihi)**: 3 Kasım 2025
*   **Update Interval (Güncelleme Aralığı)**: Her 1 dakikada bir (varsayılan izleme yenileme hızı)
*   **Data Retention (Veri Saklama)**: 6 hafta (varsayılan Google Cloud Monitoring ayarı)

## 3. Gösterge Tablosuna Erişim

Google Cloud üzerinde Pixtral model gösterge tablosunu açmak ve izlemek için aşağıdaki adımları izleyin:

### Adım 1 — Google Cloud Konsolunda Oturum Açın
1.  [https://console.cloud.google.com](https://console.cloud.google.com) adresine gidin.
2.  Google Cloud hesabı kimlik bilgilerinizle oturum açın.
3.  Doğru projeyi kullandığınızdan emin olun: **llm-development-XXXX**

### Adım 2 — İzleme Bölümünü Açın
Sol gezinme menüsünde şu yola gidin:
**"Monitoring" → "Dashboards"**
Proje içindeki mevcut gösterge tablolarının bir listesini göreceksiniz.

### Adım 3 — Pixtral İzleme Gösterge Tablosunu Bulun
Aşağıdaki isme sahip gösterge tablosunu arayın:
**Pixtral-Model-Monitoring**
Açmak için gösterge tablosu adına tıklayın.

### Adım 4 — Metrikleri Görüntüleyin ve Analiz Edin
Gösterge tablosu açıldığında şunları yapabilirsiniz:
*   Gerçek zamanlı sistem performans metriklerini (CPU, GPU, bellek) gözlemleyin.
*   Zaman içindeki ağ aktivitesini ve gecikme trendlerini analiz edin.
*   Üst kısımdaki zaman aralığı filtrelerini kullanarak görünümü ayarlayın (örneğin, "Last 1 hour" (Son 1 saat), "Last 24 hours" (Son 24 saat)).
*   Belirli bir zaman damgası için kesin metrik değerlerini görmek üzere herhangi bir grafiğin üzerine gelin.
