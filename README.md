# Laboratorio seguro con VirtualBox

Ejercicio del Módulo 2 del curso de Ciberseguridad (Coderhouse): construcción de un entorno de pruebas aislado mediante virtualización.

## Entorno

- **Hipervisor (Host):** Oracle VirtualBox sobre Windows 10 Pro
- **Sistema invitado (Guest):** Kali Linux 2026.3 (imagen prediseñada para VirtualBox, `kali-linux-2026.3-virtualbox-amd64`)
- **Modo de red elegido:** Red Interna (`intnet`)
- **Credenciales:** se cambió la contraseña por defecto de la imagen prediseñada antes de cualquier otra configuración.

## 1. Configuración de red

Captura de la sección **Red** de la VM, donde se ve el Adaptador 1 conectado en modo **Red interna**:

![Configuración de red de la VM en modo Red Interna](img/red.png)

## 2. Justificación técnica

Elegí el modo **Red Interna** porque, para esta prueba inicial, la máquina virtual no necesita salir a Internet ni comunicarse con mi computadora real. En este modo la VM solo puede comunicarse con otras máquinas virtuales configuradas en la misma red interna (`intnet`), sin acceso a Internet ni al equipo anfitrión (Host). Esto garantiza el máximo aislamiento: si en el futuro ejecuto un archivo sospechoso o una herramienta que pueda comprometer el sistema, el malware queda contenido dentro del entorno virtual y no puede propagarse a mi Host ni a otros dispositivos de mi red doméstica, ni comunicarse con un atacante a través de mi conexión a Internet (algo que sí sería posible en modo NAT).

No utilicé el modo **Puente (Bridged)** porque conecta la VM directamente al router de mi casa, como si fuera un dispositivo físico más. De ese modo la máquina virtual quedaría visible para todos los equipos de la red WiFi (computadoras, Smart TV, celulares de otras personas) y, si su configuración de seguridad fuera débil, podría ser encontrada y atacada, o usarse para atacar a esos dispositivos. Esto rompe el principio de aislamiento que busca un laboratorio de seguridad y es un error común en principiantes.

Tampoco elegí Solo-Anfitrión (Host-Only) porque no necesito, por ahora, intercambiar archivos entre mi PC y la VM; si en algún momento hiciera falta, ese modo permitiría una red privada Host–Guest sin salida a Internet.

## 3. Protección del estado inicial (Snapshot)

Una vez configurada la VM y con el sistema apagado, creé una instantánea llamada **"Instalación Base Limpia"**, que me permite restaurar el entorno a su estado original en segundos si una práctica lo daña:

![Administrador de instantáneas con el snapshot Instalación Base Limpia](img/instantaneas.png)

## Estructura del repositorio

```
.
├── README.md
└── img/
    ├── red.png
    └── instantaneas.png
```
