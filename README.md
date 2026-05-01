# Recuperacion-de-Datos
Recuperar fotos y videos de discos duros de laptops antiguas, asegurar la integridad de los datos y desplegar una arquitectura de almacenamiento híbrido (SSD+HDD) para servir el contenido mediante Samba y PhotoPrism en un servidor Fedora Linux.
## 🛠️ Tecnologías Utilizadas
* **OS:** Fedora Linux Server
* **Hardware:** Placa Gigabyte G41M, CPU Core 2 Duo, SSD 500GB (OS), SSD 300GB (Caché/DB), HDD 500GB (Storage).
* **Servicios:** Docker, PhotoPrism, Samba, Wireguard VPN (Acceso Remoto).
* **Herramientas Linux:** `rsync`, `fdisk`, `parted`, `smartctl`, `lsblk`.

## 🧠 Arquitectura del Sistema
Se optó por desplegar una arquitectura híbrida entre SSD + HDD para la transmisión y lectura/escritura de los datos recuperados.

## 📂 Fases del Proyecto (Enlaces a la documentación detallada)

1. **[Fase 1: Diagnóstico y Montaje Seguros](docs/01-Recuperacion_Discos.md)**
   * Análisis de salud de discos antiguos (`smartctl`).
   * Resolución de conflictos de montaje (LBA 32-bit vs 64-bit, NTFS vs ext4).
2. **[Fase 2: Limpieza y Transferencia Segura](docs/02-Arquitectura_Almacenamiento.md)**
   * Estrategia de transferencia de datos segura usando `rsync`.
   * Implementación de la arquitectura de almacenamiento por capas.
3. **[Fase 3: Despliegue de Servicios (PhotoPrism y Samba)](docs/03-Configuracion_Samba.md)**
   * Configuración de Docker Compose para PhotoPrism.
   * Gestión de permisos de SELinux para compartición de red.
