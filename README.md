# TESI 1111 · Gestión de Usuarios y Permisos

Presentación web interactiva (Unidad 3, inciso B) con tema de terminal hacker y un laboratorio
con dos terminales simuladas: Linux (bash) y Windows (PowerShell).

- Sitio estático, sin build ni dependencias. Cada presentación es un solo archivo:
  - `index.html`: Unidad 3, inciso B · Gestión de Usuarios y Permisos.
  - `unidad3C.html`: Unidad 3, inciso C · Seguridad en Sistemas Operativos, con el Laboratorio 3C
    (Seguridad de Windows, PowerShell y una terminal de práctica de ufw).
  - `unidad4A.html`: Unidad 4, inciso A · Sistemas Operativos Móviles, con la asignación del
    Proyecto final y su Fase 1.
  - `unidad2C.html`: Unidad 2, inciso C · Instalación de Sistemas Operativos, con tres emuladores
  - `unidad2C-v2.html`: rediseño piloto de la Unidad 2C (pendiente de aprobación): 24 láminas, 27 misiones en Windows 11, Ubuntu y macOS, progreso guardado e informe en PDF. Con `?lab=w`, `?lab=u` o `?lab=m` abre directo en una máquina.
    (Windows 11, Ubuntu 24.04 y macOS 27) para practicar la instalación y la configuración inicial.
- Navegación del inciso B: `←` `→`, `T` abre el laboratorio, `I` info extra, `F` pantalla completa.
- Navegación de los incisos 2C, 3C y 4A: `←` `→`, `I` índice, `F` pantalla completa.

## Ejecutar

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
python -m http.server 8080
```

## Publicar

Es un sitio estático: publica la raíz del repositorio, sin comando de build y con `index.html` como entrada.
