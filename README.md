# Network-Scanning-Scripts

# Network-Scanning-Scripts (Hacking Ético - Reconocimiento)

# Descripción General

Colección de scripts de automatización y comandos de línea de comandos utilizados para la fase de reconocimiento (Footprinting) y escaneo de vulnerabilidades en pruebas de penetración (Pentesting).

# Herramientas Clave

- **Nmap:** Escaneo de puertos y detección de sistemas operativos (OS Fingerprinting).
- **Kali Linux:** Distribución principal utilizada.
- **theHarvester / dmitry:** Recolección de información de fuentes abiertas (OSINT).
- **Google Dorks:** Técnicas avanzadas de búsqueda para descubrir información sensible expuesta públicamente.



# Nota sobre la Confidencialidad y Evidencia
Este informe es un Ejercicio Académico Cibernético, realizado exclusivamente con fines educativos y utilizando IP's mexicanas solo con finalidad de practica. La información y las direcciones IP son indicadores de compromiso analizados en un entorno controlado, bajo supervisión profesional y etica.


## Ejemplos de Comandos (Extracto del Laboratorio)

```bash
# Escaneo SYN Stealth y Detección de OS
nmap -v -sS -O <target_ip>

# Escaneo exhaustivo para identificar subdominios y metadatos (OSINT)
sudo theHarvester -d target.mx -b all

# Escaneo de puertos abiertos y servicios (Caso Scanme)
# Puertos identificados: 22/tcp (ssh), 80/tcp (http), 443/tcp (https)
nmap -p 22,80,443 <target_ip>
