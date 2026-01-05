# VM Kurulumu ve Klasör Yapısı

Tüm komutlar, gcloud ve Docker yüklü olan ve proje için yetkilendirilmiş bir Linux geliştirme ortamında (VM) çalıştırılmalıdır.

## Sanal Makine (VM) Özellikleri

> **Çalıştırılacağı Yer:** Google Cloud Konsolu / Web Tarayıcısı

Aşağıdaki özelliklere sahip bir VM oluşturun:

*   **Region (Bölge)**: A100 GPU'yu destekleyen bir bölge seçin (örneğin, "europe-west4").
*   **Machine Type (Makine Tipi)**: General Purpose (Genel Amaçlı) altında E2 serisinden bir VM seçin.
*   **Disk Size (Disk Boyutu)**: 200 GB.
*   **Image (İmaj)**: Debian GNU/Linux 12 (bookworm).

## Sanal Makine Komutları

> **Çalıştırılacağı Yer:** Sanal Makine (VM) - Terminal

VM'inize SSH ile bağlanın ve aşağıdaki komutları çalıştırın:

```bash
# Sistem güncellemesi
sudo apt-get update && sudo apt-get upgrade -y

# Temel araçların kurulumu
sudo apt-get install -y git git-lfs curl wget gnupg apt-transport-https ca-certificates software-properties-common

# Git LFS'in etkinleştirilmesi
git lfs install

# Docker Kurulumu
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Sudo olmadan Docker kullanımı için izin
sudo usermod -aG docker $USER

# Python ve pip kurulumu
sudo apt-get install -y python3 python3-pip python3-venv

# Google Cloud SDK Konfigürasyonu
gcloud auth login
gcloud config set project llm-development-XXXX # "Project ID"niz ile değiştirin
gcloud config set compute/region europe-west4 # Seçtiğiniz bölge ile değiştirin

# Artifact Registry için Docker kimlik doğrulaması
gcloud auth configure-docker europe-west4-docker.pkg.dev # Seçtiğiniz bölge ile değiştirin

# Artifact Registry deposu oluşturma (sadece ilk seferde)
gcloud artifacts repositories create pixtral-models-repo \
  --repository-format=docker \
  --location=europe-west4 \
  --description="Pixtral model containers"

echo "✅ VM kurulumu tamamlandı!"
echo "❗ Docker grup değişikliklerinin uygulanması için lütfen 'exit' yazarak SSH bağlantısını kapatın ve tekrar bağlanın."
```

Docker kurulduktan sonra, SSH terminalinizi kapatın ve yeniden bağlanın. Ardından proje dizininizi oluşturun:

```bash
mkdir -p pixtral-run
cd pixtral-run
```

## Sıradaki Adım

[Uygulama Dosyalarının Oluşturulması](03-application-setup.md) adımına geçin.
