# Vertex AI Üzerinde Pixtral 12B Dağıtımı

Bu belge, **mistral-community/pixtral-12b** modelinin `europe-west4` bölgesinde, `pixtral-run` isimlendirme kuralı kullanılarak sıfırdan nasıl dağıtılacağına dair ayrıntılı ve adım adım bir açıklama sunar. Proje, Google Cloud Vertex AI kullanılarak hayata geçirilmiştir.

Bu kılavuz, "Kubernetes The Hard Way" (Zor Yoldan Kubernetes) yaklaşımına benzer şekilde sırayla takip edilecek şekilde tasarlanmıştır ve dağıtım sürecinin her adımını anlamanızı sağlar.

## Hedef Kitle

Bu eğitim için hedef kitle, Özel Konteynerler ve GPU'lar kullanarak Büyük Dil Modellerini (LLM'ler) Vertex AI üzerinde dağıtmanın temellerini anlamak isteyen mühendisler ve geliştiricilerdir.

## Bölümler

Bu eğitim aşağıdaki bölümlere ayrılmıştır:

1.  [Ön Koşullar](docs/01-prerequisites.md)
2.  [VM Kurulumu ve Klasör Yapısı](docs/02-vm-setup.md)
3.  [Uygulama Dosyalarının Oluşturulması](docs/03-application-setup.md)
4.  [Konteynerin İnşa Edilmesi](docs/04-container-build.md)
5.  [Modelin Yayınlanması ve Dağıtılması](docs/05-deploy-model.md)
6.  [Test ve Doğrulama](docs/06-verification.md)
7.  [İzleme](docs/07-monitoring.md)

## Dağıtım Genel Bakış

`mistral-community/pixtral-12b` modelini dağıtacağız.
Dağıtım süreci şunları içerir:
*   Geliştirme için GPU özellikli bir VM kurmak.
*   Modeli sunmak için bir Python Flask uygulaması (`predictor.py`) oluşturmak.
*   Uygulamayı Docker ile konteyner haline getirmek.
*   Konteyneri Google Artifact Registry'ye göndermek (push).
*   Konteyneri A100 GPU hızlandırma ile bir Vertex AI Endpoint'ine dağıtmak.
*   Dağıtımı özel bir test senaryosu ile doğrulamak.
*   Google Cloud Monitoring aracılığıyla dağıtımı izlemek.

---
*Pixtral 12B Dağıtım Projesi için oluşturulmuştur.*
