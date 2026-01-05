# Test ve Doğrulama

Bu bölüm, yeni kullanıcıların yetkilendirilmesini ve dağıtılan modelin özel bir test senaryosu ile doğrulanmasını içerir.

## 1. Kullanıcıları Yetkilendirme (Yönetici Adımı)

> **Çalıştırılacağı Yer:** Google Cloud Shell veya Yönetici Erişimine Sahip Yerel Terminal

Erişime ihtiyacı olan hesaplara Vertex AI User rolünü atayın.

**Yeni Bir Geliştirici Ekleme:**

```bash
gcloud projects add-iam-policy-binding llm-development-XXXX \
    --member="user:[DEVELOPER_EMAIL_ADDRESS]" \
    --role="roles/aiplatform.user"
```

**Yeni Bir Hizmet Hesabı (Service Account) Ekleme:**

```bash
gcloud projects add-iam-policy-binding llm-development-XXXX \
    --member="serviceAccount:[SERVICE_ACCOUNT_EMAIL]" \
    --role="roles/aiplatform.user"
```

## 2. Modeli Test Etme (Geliştirici Adımı)

> **Çalıştırılacağı Yer:** Yerel Makine (Geliştirici)

Bu adım kendi yerel makinenizde gerçekleştirilir.

### Ön Koşullar
*   Python 3 yüklü olmalı.
*   Vertex AI SDK'sını yükleyin: `pip install google-cloud-aiplatform`
*   `gcloud auth application-default login` ile kimlik doğrulama yapın.
*   Test görselleri (`cat.jpg`, `dog.jpg`, `car.jpg`) aynı dizinde bulunmalı.

### Test Komut Dosyasını Oluşturma (test.py)

Aşağıdaki komut dosyasında `PROJECT_ID`, `REGION` ve `ENDPOINT_ID` alanlarını güncelleyin:

```python
# test.py (NİHAİ - v9 Structured Model Testi)
import base64
import os
from google.cloud import aiplatform

PROJECT_ID = "llm-development-XXXX"
REGION = "europe-west4"
ENDPOINT_ID = "[YOUR_ENDPOINT_ID]"  # Başarıyla deploy edilen ID

TEST_SCENARIO_TO_RUN = 1

PROMPT_1 = "Bu görselde ne var? Detaylıca tarif et."
IMAGE_FILES_1 = ["cat.jpg"]
PARAMETERS_1 = {"temperature": 0.2, "maxOutputTokens": 1024}

PROMPT_2 = "Bu iki görseli karşılaştır."
IMAGE_FILES_2 = ["cat.jpg", "dog.jpg"]
PARAMETERS_2 = {"temperature": 0.5, "maxOutputTokens": 1024}


def run_test(prompt: str, image_paths: list, parameters: dict):
    print(f"--- {len(image_paths)} resim ile test yapılıyor... ---")

    aiplatform.init(project=PROJECT_ID, location=REGION)
    endpoint = aiplatform.Endpoint(endpoint_name=ENDPOINT_ID)

    encoded_images = []
    for path in image_paths:
        if not os.path.exists(path):
            print(f"❌ HATA: '{path}' bulunamadı.")
            return
        with open(path, "rb") as image_file:
            encoded_images.append(base64.b64encode(image_file.read()).decode("utf-8"))


    instance = {
        "prompt": prompt,
        "parameters": parameters
    }

    if len(encoded_images) == 1:
        instance["image"] = encoded_images[0]
    else:
        instance["images"] = encoded_images

    try:
        print("İstek gönderiliyor...")
        response = endpoint.predict(instances=[instance])

        full_text = response.predictions[0].get('generated_text', '')
        print("\n🎉 MODEL CEVABI:")
        print(full_text)

    except Exception as e:
        print(f"\n❌ HATA: {e}")


if __name__ == "__main__":
    if TEST_SCENARIO_TO_RUN == 1:
        run_test(PROMPT_1, IMAGE_FILES_1, PARAMETERS_1)
    elif TEST_SCENARIO_TO_RUN == 2:
        run_test(PROMPT_2, IMAGE_FILES_2, PARAMETERS_2)
```

### Testi Çalıştırın

```bash
python test.py
```

## Sıradaki Adım

[İzleme](07-monitoring.md) adımına geçin.
