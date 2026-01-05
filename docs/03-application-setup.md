# Uygulama Dosyalarının Oluşturulması

> **Çalıştırılacağı Yer:** Sanal Makine (VM) - Terminal

Temel uygulama mantığını oluşturmamız ve bağımlılıkları tanımlamamız gerekiyor.

## 1. Tahmin Sunucusunu Oluşturma (predictor.py)

Bu Python dosyası, uygulamanın "beyni" olarak görev yapar. Gelen istekleri yönetir, modeli Hugging Face'den yükler ve tahminleri işler.

VM terminalinizde aşağıdaki komutu çalıştırın:

```bash
cat > predictor.py << 'PRED_EOF'
# predictor.py (V9 - Max 10 Resim & Kesin Format Çözümü)
import os
import base64
import io
from flask import Flask, request, jsonify
from transformers import LlavaForConditionalGeneration, AutoProcessor
from PIL import Image
import torch

app = Flask(__name__)

# --- Model Yükleme ---
MODEL_ID = "mistral-community/pixtral-12b"
print(f"🚀 Sunucu başlatılıyor... Model: {MODEL_ID}")
processor = AutoProcessor.from_pretrained(MODEL_ID)
model = LlavaForConditionalGeneration.from_pretrained(
    MODEL_ID, torch_dtype=torch.bfloat16, device_map="auto"
)
print("✅ Sunucu hazır!")

@app.route('/health', methods=['GET'])
def health():
    return '', 200

@app.route('/predict', methods=['POST'])
def predict():
    try:
        data = request.get_json()
        instances = data.get("instances", [])
        predictions = []

        for inst in instances:
            # 1. Prompt ve Parametreleri Al
            prompt = inst.get("prompt", "Describe this image.")
            params = inst.get("parameters", {})
            temperature = float(params.get("temperature", 0.2))
            max_new_tokens = int(params.get("maxOutputTokens", 512))
            do_sample = temperature > 0.0

            # 2. Resimleri Topla
            image_b64_list = []
            if 'images' in inst and isinstance(inst['images'], list):
                image_b64_list = inst['images']
            elif 'image' in inst:
                image_b64_list.append(inst['image'])

            # --- GÜVENLİK KONTROLÜ: Maksimum 10 Resim ---
            if len(image_b64_list) > 10:
                return jsonify({"error": f"Too many images. Max allowed is 10, you sent {len(image_b64_list)}."}), 400
            
            if not image_b64_list:
                predictions.append({"error": "At least one image is required"})
                continue

            # 3. Resimleri PIL Formatına Çevir
            pil_images = []
            try:
                for img_data in image_b64_list:
                    pil_images.append(Image.open(io.BytesIO(base64.b64decode(img_data))).convert('RGB'))
            except Exception as img_err:
                return jsonify({"error": f"Invalid image data: {str(img_err)}"}), 400
            
            # --- KESİN ÇÖZÜM: Structured Content ---
            # String birleştirme yapmıyoruz. Modele "Al bu resim, al bu da yazı" diyoruz.
            # Token yerleştirmeyi kütüphane kendisi hallediyor.
            
            content_list = []
            # Her bir resim için type: image ekle
            for _ in pil_images:
                content_list.append({"type": "image"})
            
            # Son olarak metni ekle.
            # İstemciden gelen prompt içinde <image> varsa temizle ki çakışma olmasın.
            clean_prompt = prompt.replace("<image>", "").strip()
            content_list.append({"type": "text", "text": clean_prompt})

            # Mesaj yapısını kur
            messages = [{"role": "user", "content": content_list}]
            
            # Processor ile girdileri hazırla
            prompt_text = processor.apply_chat_template(messages, add_generation_prompt=True)
            inputs = processor(text=prompt_text, images=pil_images, return_tensors="pt").to(model.device, torch.bfloat16)
            
            # 4. Modeli Çalıştır
            with torch.no_grad():
                outputs = model.generate(
                    **inputs, 
                    max_new_tokens=max_new_tokens, 
                    temperature=temperature, 
                    do_sample=do_sample
                )
            
            result = processor.decode(outputs[0], skip_special_tokens=True)
            
            # 5. Cevabı Temizle (Prompt tekrarını sil)
            if "ASSISTANT:" in result:
                final_response = result.split("ASSISTANT:")[-1].strip()
            else:
                final_response = result

            predictions.append({"generated_text": final_response})
        
        return jsonify({"predictions": predictions})
    except Exception as e:
        print(f"CRITICAL ERROR: {str(e)}") # Loglara yaz
        return jsonify({"error": str(e)}), 500

if __name__ == '__main__':
    port = int(os.environ.get('AIP_HTTP_PORT', 8080))
    app.run(host='0.0.0.0', port=port)
PRED_EOF
echo "✅ predictor.py dosyası başarıyla oluşturuldu."
```

## 2. Python Bağımlılıklarını Tanımlama (requirements.txt)

Gerekli kütüphaneleri belirtmek için `requirements.txt` dosyasını oluşturun:

```bash
cat > requirements.txt << 'REQ_EOF'
flask
transformers
accelerate
Pillow
sentencepiece
protobuf
REQ_EOF
echo "✅ requirements.txt dosyası başarıyla oluşturuldu."
```

## 3. Dockerfile Oluşturma

Konteyner imajını inşa etmek için `Dockerfile` dosyasını oluşturun:

```bash
cat > Dockerfile << 'EOF'
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY predictor.py .

EXPOSE 8080

CMD ["python3", "predictor.py"]
EOF
echo "✅ Dockerfile başarıyla oluşturuldu."
```

## Sıradaki Adım

[Konteynerin İnşa Edilmesi](04-container-build.md) adımına geçin.
