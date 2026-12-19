
# Predictive Maintenance MLOps

Bu proje, AI4I 2020 Predictive Maintenance veri seti kullanılarak geliştirilen bir makine arızası tahmin sistemidir. Modelin yönetimi MLflow ile gerçekleştirilirken, tahmin servisi FastAPI ve kullanıcı arayüzü Streamlit ile oluşturulmuştur. Uygulamanın tüm servisleri Docker Compose aracılığıyla birlikte çalıştırılır.

## Kullanılan Teknolojiler

- Python 3.11
- Docker ve Docker Compose
- FastAPI
- Streamlit
- MLflow
- Uvicorn

## Sistem Mimarisi

Proje üç temel servisten oluşmaktadır:

| Servis   | Teknoloji | Görevi                               | Port |
| -------- | --------- | ------------------------------------- | ---- |
| Frontend | Streamlit | Kullanıcı arayüzü                 | 8501 |
| API      | FastAPI   | Verileri kontrol etme ve tahmin yapma | 8000 |
| MLflow   | MLflow    | Model ve deney yönetimi              | 5000 |

Servisler Docker Compose ağı üzerinden haberleşir.

## Tahmin Süreci

1. Kullanıcı `http://localhost:8501` adresinden arayüzü açar.
2. Makineye ait sensör değerlerini girer.
3. Streamlit, tahmin isteğini FastAPI servisine gönderir.
4. API, giriş verilerini kontrol eder ve gerekli özellikleri hesaplar.
5. MLflow Model Registry üzerinden `PredictiveMaintenanceModel` modelinin `champion` alias'ı ile belirlenen sürümü kullanılır.
6. Tahmin sonucu arayüzde arıza olasılığı olarak gösterilir.

## Kurulum ve Çalıştırma

Projeyi bilgisayarınıza indirin:

```bash
git clone https://github.com/berfindmr/predictive-maintenance-mlops.git
```

Proje klasörüne geçin:

```bash
cd predictive-maintenance-mlops
```

Docker Desktop'ın çalıştığından emin olun. Ardından servisleri oluşturup başlatın:

```bash
docker compose up -d --build
```

## Uygulamaya Erişim

Servisler başladıktan sonra aşağıdaki adreslerden erişilebilir:

- **Streamlit Arayüzü:** [http://localhost:8501](http://localhost:8501)
- **FastAPI:** [http://localhost:8000](http://localhost:8000)
- **MLflow:** [http://localhost:5000](http://localhost:5000)

API sağlık kontrolü:

```text
http://localhost:8000/health
```

## Model ve Veri Kalıcılığı

MLflow verileri aşağıdaki dosyalar aracılığıyla bilgisayarda saklanır:

- `mlflow.db`: Deney ve model kayıt bilgileri
- `mlartifacts/`: Model dosyaları ve diğer artifact'ler

Bu dosyalar Docker Compose yapılandırmasındaki bind mount bağlantılarıyla konteynerlere bağlanır. Böylece konteynerler durdurulup yeniden oluşturulduğunda veriler korunur.

## Docker Komutları

Servisleri başlatmak:

```bash
docker compose up -d
```

Servislerin durumunu görüntülemek:

```bash
docker compose ps
```

API günlüklerini görüntülemek:

```bash
docker compose logs api
```

Servisleri durdurmak:

```bash
docker compose down
```

## Proje Durumu

- [X] API için Docker yapılandırması
- [X] Streamlit arayüzü için Docker yapılandırması
- [X] Docker Compose ile servislerin birleştirilmesi
- [X] MLflow servisinin Docker Compose'a eklenmesi
- [X] Servisler arası iletişimin kontrol edilmesi
- [X] Normal çalışma senaryosunun test edilmesi
- [X] Yüksek arıza olasılığı senaryosunun test edilmesi
- [X] MLflow verilerinin kalıcılığının kontrol edilmesi

---

**GitHub:** [https://github.com/berfindmr/predictive-maintenance-mlops](https://github.com/berfindmr/predictive-maintenance-mlops)
