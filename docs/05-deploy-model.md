# Modelin Yayınlanması ve Dağıtılması

> **Çalıştırılacağı Yer:** Sanal Makine (VM) - Terminal

Bu bölüm, yüklenen konteynerin bir GPU üzerinde çalıştırılmasını ve bir API olarak erişilebilir hale getirilmesini kapsar.

## 1. Modeli Vertex AI'a Kaydetme

Yüklenen konteyner imajını Vertex AI'da bir Model kaynağı olarak kaydedin.

```bash
echo "🔄 Model Vertex AI'a yükleniyor..."
gcloud ai models upload \
  --region=$REGION \
  --display-name="pixtral-run-v1" \
  --container-image-uri=$IMAGE_URI \
  --container-health-route="/health" \
  --container-predict-route="/predict" \
  --container-ports="8080"
```

## 2. Bir Uç Nokta (Endpoint) Oluşturma

Modelin erişilebileceği kalıcı bir URL (endpoint/uç nokta) oluşturun.

```bash
echo "🌐 Endpoint oluşturuluyor..."
gcloud ai endpoints create \
  --region=$REGION \
  --display-name="pixtral-run-endpoint"
```

## 3. Modeli Endpoint'e Dağıtma

Vertex AI'a bir NVIDIA A100 GPU ile donatılmış bir sunucu sağlamasını, konteynerimizi çalıştırmasını ve bunu oluşturduğumuz endpoint'e bağlamasını söyleyin.

>
> Bu işlem genellikle 10-25 dakika sürmektedir.

```bash
# Model ve Endpoint ID'lerini al
export MODEL_ID=$(gcloud ai models list --region=$REGION --filter="displayName=pixtral-run-v1" --format="value(name)" | head -1)
export ENDPOINT_ID=$(gcloud ai endpoints list --region=$REGION --filter="displayName=pixtral-run-endpoint" --format="value(name)" | head -1)

echo "🚀 Model endpoint'e dağıtılıyor... (Lütfen 10–25 dakika bekleyin)"
gcloud ai endpoints deploy-model $ENDPOINT_ID \
  --region=$REGION \
  --model=$MODEL_ID \
  --display-name="pixtral-run-deployment" \
  --machine-type="a2-highgpu-1g" \
  --accelerator="type=nvidia-tesla-a100,count=1" \
  --min-replica-count=1 \
  --max-replica-count=2 
```
*Not: Ölçeklendirme için `max-replica-count` değerini 2 olarak ayarladık, ancak isterseniz 1 olarak ayarlayabilirsiniz.*

## Sıradaki Adım

[Test ve Doğrulama](06-verification.md) adımına geçin.
