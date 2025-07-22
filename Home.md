# 🚀 Guía de Instalación Lubuntu + Apps Esenciales

---

## 📥 Instalación de Lubuntu 22.04 LTS

✅ Descargar ISO oficial:  
[https://cdimage.ubuntu.com/lubuntu/releases/jammy/release/lubuntu-22.04.5-desktop-amd64.iso](https://cdimage.ubuntu.com/lubuntu/releases/jammy/release/lubuntu-22.04.5-desktop-amd64.iso)

✅ Crear USB booteable usando Rufus o Balena Etcher.

✅ Configurar BIOS para arrancar desde USB.

✅ Seleccionar **"Try Lubuntu without installing"** para probar.

✅ Iniciar **"Install Lubuntu"** para comenzar la instalación.

🔧 **Particionado sugerido:**  
- `/` (root): ext4, resto del disco  
- `swap`: 2 GB  

📌 Finalizar instalación y reiniciar.

---

## 🔄 Post-instalación (Mejorar rendimiento)

```bash
sudo apt update && sudo apt upgrade -y

sudo apt install zram-config

