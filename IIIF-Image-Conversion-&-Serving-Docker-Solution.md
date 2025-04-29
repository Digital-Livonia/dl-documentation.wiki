## 🖼️ Overview

This project delivers a **self-contained Docker-based image processing and serving stack**, designed to be CMS-agnostic and deployable in Kubernetes environments. It handles:

- Image **conversion** to Pyramid TIFF format
- **Caching** for performance
- **Image serving** via IIPImage
- Flexible storage configuration for **S3 or local volumes**

---

## 🚀 Features

- 📦 **Single Docker Image** or Compose-based setup
- 🛠️ **Image conversion** (e.g., JPEG/WebP/TIFF ➝ Pyramid TIFF)
- ⚡ **IIPImage server** for IIIF-compatible delivery
- 🔁 **Cache layer** for local storage performance boost
- ☁️ Supports both **S3** and **local Docker volumes**
- 🧩 **CMS-agnostic**, no hard dependencies
- 🔐 Environment-based configuration for credentials, S3 buckets, and storage mode
- 📚 Includes **documentation**, **testing**, and **integration support**

---

## 🧱 Architecture

```plaintext
                ┌────────────────────────────────────────────┐
                │                    CMS                     │
                │      (e.g., Directus, WordPress, etc.)     │
                └──────────────┬─────────────┬───────────────┘
                               │             │
                     Shares storage    Optional webhook
                         (S3 or volume)     trigger
                               │
               ┌──────────────▼────────────────────────────┐
               │               Docker Container            │
               │ ┌────────────┐  ┌────────────┐ ┌────────┐ │
               │ │  IIPImage  │  │ Converter  │ │ Cache  │ │
               │ └────────────┘  └────────────┘ └────────┘ │
               │      Serves IIIF / pyramid TIFFs          │
               └───────────────────────────────────────────┘
```
## Initial idea of file creation logic
![Screenshot 2025-04-11 at 10 29 03](https://github.com/user-attachments/assets/ee6094a3-4249-4e17-8b58-81bb0d606a65)

---

## ⚙️ Configuration

Environment variables to support flexibility:

| Variable               | Description                        |
|------------------------|------------------------------------|
| `STORAGE_MODE`         | `s3` or `volume`                   |
| `VOLUME_PATH`          | requred if `STORAGE_MODE = volume` |
| `S3_BUCKET`            | S3 bucket name (if using S3)       |
| `S3_REGION`            | AWS region                         |
| `S3_ACCESS_KEY_ID`     | AWS credentials                    |
| `S3_SECRET_ACCESS_KEY` | AWS credentials                    |
| `CACHE_PATH`           | Local path for caching             |
| `TIFF_COMPRESSION`     | e.g., `webp`, `jpeg`, `none`       |

---

## 🖼️ Image Specs

- **Typical input sizes**: 10MB–300MB
- **Max image**: 300MB (original TIFFs)
- **Conversion time goal**: ~3s for small images (~10MB)
- **Pyramid TIFF** used for IIIF
- **WebP** can be used to reduce size (e.g., 300MB ➝ 30MB)

---

## ♻️ Image handling usecases

### Use case 1 (any CMS)

- CMS uses S3 for file storage
- User uploads images bulk using CMS upload functionality
- Pyramid tif is generated (by our new solution)
- Original images will be kept and indexed by CMS

### Use case 2 (WP + WP-image-server plugin)

- CMS uses local file storage
- User uploads images bulk using CMS upload functionality
- Pyramid tif is generated (eiter by WP plugin or by our new solution)
- Original files and WP-generated files are deleted by the WP plugin


---

## 🧪 Included in Delivery

- ✅ Docker image & scripts
- ✅ Setup/config documentation
- ✅ S3 & volume-based config support
- ✅ Example Kubernetes deployment file (optional)
- ✅ Instructions to trigger conversion from external systems
- ✅ Maintenance & support
