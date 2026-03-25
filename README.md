# Práctica 05: Pendrive Multiboot

**Módulo:** 0371 - Fundamentos de Hardware  
**Ciclo:** Grado Superior ASIX · La Salle Gràcia (25-26)  
**Autor:** Joan Peña Neira  
**Profesor:** Guillem Arias  

---

## Descripción

Práctica sobre la creación y configuración de un pendrive **Multiboot** mediante la herramienta **Ventoy**, que permite arrancar múltiples ISOs de sistemas operativos y herramientas de mantenimiento desde un único dispositivo USB.

---

## Comparativa de herramientas Multiboot

### Ventoy
- Gestión sencilla de ISOs: añadir o eliminar sin necesidad de formatear el dispositivo
- Arranque flexible y compatible con múltiples distribuciones Linux e instaladores de Windows
- Enfoque en velocidad y simplicidad de uso
- Soporte BIOS Legacy y UEFI

### SARDU
- Entorno visual avanzado y bien estructurado
- Verificación de integridad de las ISOs integrada
- Gestión mejorada de pendrives de arranque UEFI
- Versión Pro con funciones profesionales (DVDs Multiboot, herramientas de backup personalizadas, etc.)

> **Herramienta escogida: Ventoy** — por su simplicidad, uso intuitivo y rapidez a la hora de añadir ISOs, ideal para un primer contacto con el Multiboot.

---

## Herramientas incluidas en el pendrive (sin sistemas operativos)

| Herramienta | Función |
|---|---|
| **Parted Magic** | Gestión y particionado de discos |
| **MemTest86+** | Diagnóstico y comprobación de la memoria RAM |
| **Network Tools / Kali Linux** | Networking y pentesting (Red Team) |
| **Clonezilla** | Clonado y copias de seguridad de discos |
| **Ultimate Boot CD** | Diagnóstico de hardware (CPU, BIOS, discos) |

---

## ISOs incluidas en el pendrive

- `archlinux-2025.11.01-x86_64.iso`
- `clonezilla-live-3.1.0-22-amd64.iso`
- `debian-12.2.0-amd64-netinst.iso`
- `HBCD_PE_x64.iso`
- `kali-linux-2025.1-live-amd64.iso`
- `ubuntu-24.04.1-desktop-amd64.iso`

---

## Capturas del proceso

1. **Menú BIOS** del portátil para seleccionar el dispositivo de arranque
<img width="884" height="399" alt="image" src="https://github.com/user-attachments/assets/3122774b-12e1-4b76-a9dd-5e9f054d5526" />

2. **Menú Ventoy** con la lista de ISOs disponibles
<img width="884" height="399" alt="image" src="https://github.com/user-attachments/assets/fa033f94-f4da-4ea6-8ab9-1b61c348e99e" />

3. **Arranque de Ubuntu** desde el pendrive
<img width="884" height="399" alt="image" src="https://github.com/user-attachments/assets/7f83b27f-4c36-4b6a-9ce7-f098b39f0823" />

4. **Arranque de Arch Linux** como verificación de funcionamiento
<img width="884" height="399" alt="image" src="https://github.com/user-attachments/assets/753be71e-2cd4-44eb-9a82-d0050d561e7b" />

---

## Proceso de instalación resumido

1. Descargar e instalar **Ventoy** en el pendrive USB
2. Copiar las ISOs deseadas en la partición de datos del pendrive
3. Reiniciar el equipo y acceder al menú de arranque (BIOS/UEFI)
4. Seleccionar el pendrive como dispositivo de arranque
5. Elegir la ISO deseada desde el menú de Ventoy
