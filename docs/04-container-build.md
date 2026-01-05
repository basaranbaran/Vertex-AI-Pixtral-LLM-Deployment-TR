# Konteynerin İnşa Edilmesi

> **Çalıştırılacağı Yer:** Sanal Makine (VM) - Terminal

Bu bölüm, hazırlanan uygulamanın nasıl paketleneceğini ve Google Cloud Artifact Registry'ye nasıl dağıtılacağını anlatmaktadır.

## 1. Ortam Değişkenlerini Ayarlama

Aşağıdaki komutları daha okunaklı hale getirmek için proje bilgilerini değişkenlere atayın.

```bash
export PROJECT_ID="llm-development-XXXX"   # Proje ID'niz ile değiştirin
export REGION="europe-west4"               # Bölgeniz ile değiştirin
export REPO_NAME="pixtral-models-repo"     # Artifact Registry depo adı
export IMAGE_NAME="pixtral-run"            # Docker imaj adı
export IMAGE_URI="${REGION}-docker.pkg.dev/${PROJECT_ID}/${REPO_NAME}/${IMAGE_NAME}:v1"
```

## 2. Docker İmajını İnşa Etme ve Gönderme (Push)

Önceki adımda oluşturulan `Dockerfile` dosyasını kullanarak konteyner imajınızı oluşturun ve Artifact Registry'ye gönderin.

```bash
echo "🔨 Docker imajı inşa ediliyor ($IMAGE_NAME:v1)..."
docker build -t $IMAGE_URI .

echo "📤 İmaj Artifact Registry'ye gönderiliyor..."
docker push $IMAGE_URI
```

## Sıradaki Adım

[Modelin Yayınlanması ve Dağıtılması](05-deploy-model.md) adımına geçin.
