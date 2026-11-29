## Fase 1: Origen del equipo
 
Compré este portátil en **noviembre de 2025** con un presupuesto de **400 €**. Al final costó **389,49 €**, por lo que quedó por debajo del presupuesto.
 
Solo buscaba un portátil que pudiera llevar a clase, así que me fijé en que tuviera unas prestaciones decentes:
 
- **Almacenamiento:** SSD de 512 GB, capacidad suficiente para estudiar.
- **Memoria:** 16 GB de RAM, para poder hacer procesos diversos y que aguantase máquinas virtuales.
- **Procesador:** tampoco miré demasiado, pero quería uno decente. Elegí un **AMD Ryzen 5 7520H** con 4 núcleos y 8 hilos, que para estudiar va bien.
No sé de qué marca es exactamente. Solo sé que el modelo es un **X13** y que el fabricante aparece como **"Standard"**.
 
---
 
## Fase 2: Hardware
 
Datos obtenidos con PowerShell (`Get-CimInstance`, `Get-PhysicalDisk`, `dxdiag`) y con el Administrador de tareas.
 
| Componente | Características |
|---|---|
| **CPU** | AMD Ryzen 5 7520H with Radeon Graphics · 4 núcleos / 8 procesadores lógicos · velocidad máxima 3301 MHz (base 3,30 GHz) |
| **RAM** | 16 GB (17 179 869 184 bytes) en un módulo (DIMM 0) a 3200 MHz, tipo DDR4 · 2 ranuras en total · 15,4 GB utilizables según Windows |
| **Almacenamiento** | SSD KUU-512GB · 512 GB (512 110 190 592 bytes) · bus SATA · tabla de particiones GPT |
| **GPU** | AMD Radeon(TM) Graphics (integrada) · controlador 31.0.21924.61 · 495 MB de memoria dedicada y 7897 MB compartida |
| **Virtualización** | Habilitada en el firmware (`VirtualizationFirmwareEnabled = True`) |
 

---
 
## Fase 3: Rendimiento
 
Hice dos capturas del Administrador de tareas (pestaña *Rendimiento*), ambas con el portátil **sin enchufar**:
 
1. **En reposo.**
2. **Con carga:** Chrome con 9 pestañas, IntelliJ, SQLite, Visual Studio y un par de carpetas abiertas.

 
### Comparativa
 
| Recurso | En reposo | Con carga |
|---|---|---|
| **CPU** | 5 % a 3,18 GHz | 32 % a 2,33 GHz |
| **RAM** | 5,4 / 15,4 GB (35 %) | 10,0 / 15,4 GB (65 %) |
| **Disco (SSD SATA)** | 1 % | 0 % |
| **GPU** | 1 % (35 °C) | 6 % (40 °C) |
| **Procesos** | 190 | 240 |
 
### Análisis
 
- **CPU:** al abrir los programas hubo picos altos de uso, pero después se estabilizó en una media de alrededor del 30 %. Además, la frecuencia bajó de 3,18 GHz a 2,33 GHz al ir sin enchufar.
- **RAM:** pasó de unos 5 GB a unos 10 GB. Fue el recurso que más se consumió (10 de 16 GB). Si además usara una máquina virtual, habría que comprobar si me quedo sin RAM.
- **Disco:** se mantuvo estable, entre el 0 % y el 1 %.
- **GPU:** subió del 1 % a una media de alrededor del 6-7 %, con un ligero aumento de temperatura.
### ¿Fue una compra acertada?
 
**Sí.** Buscaba un portátil económico para clase que aguantara máquinas virtuales, y con la carga de prueba (IntelliJ, Visual Studio, SQLite y Chrome) la CPU se estabilizó en torno al 30 % y el disco no sufrió. La RAM de 16 GB es lo que más se usa (65 %), pero deja margen. Además, el precio final (389,49 €) quedó por debajo del presupuesto de 400 €.
 
Un punto débil es que el SSD es **SATA y no NVMe**, y con la batería la CPU baja de frecuencia, lo que limita el rendimiento fuera de casa.