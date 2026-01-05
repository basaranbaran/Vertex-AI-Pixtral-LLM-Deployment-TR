# Ön Koşullar

> **Çalıştırılacağı Yer:** Google Cloud Konsolu / Web Tarayıcısı

Gerekli API'lerin (Vertex AI, Artifact Registry, Compute Engine) etkinleştirilmiş olması ve en az bir A100 GPU kotasının onaylanmış olması gerekmektedir.

## API'lerin Etkinleştirilmesi

1.  Google Cloud arama çubuğuna gidin ve "APIs & Services" (API'ler ve Hizmetler) yazın.
2.  Sol panelde "Library" (Kitaplık) seçeneğine tıklayın, ardından aşağıdaki API'leri tek tek arayın:
    *   **Vertex AI API**
    *   **Artifact Registry API**
    *   **Compute Engine API**
3.  Her bir sonucu açın ve "Enable" (Etkinleştir) butonuna tıklayın.

## A100 GPU Kotası

1.  Google Cloud konsolunda "IAM & Admin" araması yapın.
2.  Sol panelden "Quotas & System Limits" (Kotalar ve Sistem Limitleri) seçeneğine tıklayın.
3.  Sayfaya geldiğinizde aşağıdaki filtreleri uygulayın:
    *   **Service (Hizmet)**: "Vertex AI API" — çünkü dağıtımı Vertex AI üzerinden yapacağız.
    *   **Metric (Metrik)**: "A100" — A100 GPU kullanacağımız için (başka bir GPU kullanıyorsanız ona göre filtreleyin).
    *   **Region (Bölge)**: "europe-west4" — dağıtımı yapacağınız bölgeyi seçin (farklı bir bölge kullanıyorsanız ayarlayın).

![A100 GPU Kota Örneği](../photos/image-1.png)

Vertex AI üzerinde kullanım için en az bir A100 GPU'nun onaylandığından emin olun.

## Sıradaki Adım

Ön koşullar sağlandıktan sonra, [VM Kurulumu ve Klasör Yapısı](02-vm-setup.md) adımına geçin.
