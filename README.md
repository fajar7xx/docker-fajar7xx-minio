# MinIO Docker Setup

MinIO adalah high-performance object storage server yang kompatibel dengan Amazon S3 API. Setup ini dioptimalkan untuk local development.

## Arsitektur

```
┌─────────────────────────────────────┐
│         Host Machine                 │
│                                      │
│  ┌────────────────────────────┐    │
│  │   Docker Container          │    │
│  │                             │    │
│  │   MinIO Server              │    │
│  │   - API: :9000              │◄───┼─── Port 9000 (S3 API)
│  │   - Console: :9001          │◄───┼─── Port 9001 (Web UI)
│  │                             │    │
│  │   Volume Mount:             │    │
│  │   /data ──► ./data/         │◄───┼─── Local Data Folder
│  │                             │    │
│  └────────────────────────────┘    │
│                                      │
│  Custom Bridge Network               │
│  (minio_network)                     │
└─────────────────────────────────────┘
```

### Komponen:

- **MinIO Server**: Object storage service (S3-compatible)
- **API Port (9000)**: Endpoint untuk S3 API calls
- **Console Port (9001)**: Web-based management interface
- **Data Volume**: Persistent storage di `./data/` folder
- **Custom Network**: Isolated network untuk security

### Resource Allocation:

- **CPU**: Max 1 core, reserved 0.5 core
- **Memory**: Max 1GB, reserved 512MB
- **Storage**: Unlimited (tergantung disk space)
- **Logs**: Max 30MB (10MB x 3 files)

## Prerequisites

- Docker Engine 20.10+
- Docker Compose V2+
- Minimal 2GB RAM tersedia
- Port 9000 dan 9001 tidak digunakan

## Cara Penggunaan

### 1. Setup Awal

```bash
# Clone atau masuk ke direktori
cd /path/to/minio

# Pastikan folder data sudah ada
mkdir -p data

# Copy dan edit environment variables (opsional)
cp .env.example .env
nano .env
```

### 2. Konfigurasi

Edit file `.env` untuk mengubah credentials:

```bash
MINIO_ROOT_USER=your_username
MINIO_ROOT_PASSWORD=your_secure_password
```

**Catatan**: Password minimal 8 karakter.

### 3. Menjalankan MinIO

```bash
# Start MinIO
docker-compose up -d

# Cek status
docker-compose ps

# Lihat logs
docker-compose logs -f minio
```

### 4. Akses MinIO

**Web Console:**
- URL: http://localhost:9001
- Username: sesuai `MINIO_ROOT_USER`
- Password: sesuai `MINIO_ROOT_PASSWORD`

**S3 API Endpoint:**
- URL: http://localhost:9000
- Gunakan dengan AWS CLI, SDK, atau MinIO Client

### 5. Menggunakan MinIO Client (mc)

```bash
# Install MinIO Client
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
sudo mv mc /usr/local/bin/

# Configure alias
mc alias set local http://localhost:9000 fajarsiagian tekanenter8x

# Test connection
mc admin info local

# Buat bucket
mc mb local/my-bucket

# Upload file
mc cp myfile.txt local/my-bucket/

# List objects
mc ls local/my-bucket/
```

### 6. Menggunakan AWS CLI

```bash
# Install AWS CLI
pip install awscli

# Configure
aws configure set aws_access_key_id fajarsiagian
aws configure set aws_secret_access_key tekanenter8x

# List buckets
aws --endpoint-url http://localhost:9000 s3 ls

# Upload file
aws --endpoint-url http://localhost:9000 s3 cp file.txt s3://my-bucket/
```

## Maintenance

### Monitoring

```bash
# Cek status container
docker-compose ps

# Cek resource usage
docker stats minio

# Cek logs
docker-compose logs -f minio

# Cek health status
docker inspect minio | grep -A 10 "Health"
```

### Backup Data

```bash
# Backup seluruh data folder
tar -czf minio-backup-$(date +%Y%m%d).tar.gz data/

# Atau copy folder
cp -r data/ data-backup/

# Backup configuration
cp .env .env.backup
```

### Restore Data

```bash
# Stop MinIO
docker-compose down

# Restore data
tar -xzf minio-backup-20240101.tar.gz

# Start MinIO
docker-compose up -d
```

### Membersihkan Logs

```bash
# Logs sudah auto-rotate (max 30MB)
# Untuk manual cleanup:
docker-compose logs --tail=0 -f  # Clear old logs

# Atau restart container
docker-compose restart minio
```

### Health Check Manual

```bash
# Cek health endpoint
curl http://localhost:9000/minio/health/live

# Cek server info
curl -I http://localhost:9000

# Cek console
curl http://localhost:9001
```

## Upgrade

### Upgrade MinIO Image

```bash
# Stop container
docker-compose down

# Pull latest image
docker pull minio/minio:latest

# Start dengan image baru
docker-compose up -d

# Verify version
docker-compose exec minio minio --version
```

### Rollback ke Versi Sebelumnya

```bash
# Stop container
docker-compose down

# Edit compose.yaml, ganti image ke versi spesifik
# image: minio/minio:RELEASE.2024-10-02T17-50-41Z

# Start dengan image lama
docker-compose up -d
```

### Upgrade Docker Compose File

Jika ada perubahan pada `compose.yaml`:

```bash
# Stop services
docker-compose down

# Edit compose.yaml sesuai kebutuhan
nano compose.yaml

# Validate syntax
docker-compose config

# Start dengan config baru
docker-compose up -d
```

## Hapus/Uninstall

### Hapus Container (Keep Data)

```bash
# Stop dan hapus container
docker-compose down

# Data tetap ada di folder ./data/
```

### Hapus Semua (Include Data)

```bash
# Stop dan hapus container
docker-compose down

# Hapus data folder
rm -rf data/

# Hapus network (opsional)
docker network rm minio_network
```

### Hapus Image

```bash
# Hapus MinIO image
docker rmi minio/minio:latest

# Atau paksa hapus
docker rmi -f minio/minio:latest
```

### Complete Cleanup

```bash
# Stop everything
docker-compose down -v

# Hapus semua file
cd ..
rm -rf minio/

# Hapus unused docker resources
docker system prune -a
```

## Troubleshooting

### Container Tidak Start

```bash
# Cek logs untuk error
docker-compose logs minio

# Cek port conflicts
netstat -tulpn | grep -E '9000|9001'

# Cek file permissions
ls -la data/
```

### Port Already in Use

```bash
# Cari process yang menggunakan port
sudo lsof -i :9000
sudo lsof -i :9001

# Kill process atau edit compose.yaml untuk ganti port
```

### Permission Denied di Data Folder

```bash
# Fix permissions
sudo chown -R $(id -u):$(id -g) data/
chmod -R 755 data/
```

### Container Keep Restarting

```bash
# Cek logs
docker-compose logs --tail=50 minio

# Cek health status
docker inspect minio

# Restart dengan recreate
docker-compose up -d --force-recreate
```

### Memory/CPU Issues

Edit `compose.yaml` dan adjust resource limits:

```yaml
deploy:
  resources:
    limits:
      cpus: '2'        # Increase CPU
      memory: 2G       # Increase Memory
```

## Tips & Best Practices

1. **Backup Reguler**: Backup folder `data/` secara berkala
2. **Monitor Resources**: Gunakan `docker stats` untuk monitoring
3. **Log Rotation**: Sudah auto-configured, tidak perlu manual cleanup
4. **Security**: Gunakan strong password untuk production-like environment
5. **Network**: Container sudah isolated di custom network
6. **Updates**: Upgrade MinIO secara berkala untuk security patches

## Referensi

- [MinIO Documentation](https://min.io/docs/minio/linux/index.html)
- [MinIO Docker Hub](https://hub.docker.com/r/minio/minio)
- [MinIO Client Guide](https://min.io/docs/minio/linux/reference/minio-mc.html)
- [AWS CLI with MinIO](https://min.io/docs/minio/linux/integrations/aws-cli-with-minio.html)

## Support

Untuk issue atau pertanyaan:
- GitHub Issues: https://github.com/minio/minio/issues
- MinIO Slack: https://slack.min.io
- Documentation: https://min.io/docs
