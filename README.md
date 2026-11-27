# Homelab Autoalojado y Automatización Bajo Demanda

Este repositorio documenta la arquitectura, el diseño de red y las configuraciones sanitizadas de mi entorno personal autoalojado (*homelab*). 

El proyecto nació con dos objetivos claros: **aprovechar hardware dedicado de forma eficiente** y **resolver restricciones reales de red residencial (CG-NAT) sin comprometer la seguridad ni el consumo eléctrico**. Para lograrlo, la infraestructura divide sus cargas entre un nodo ARM de ultra bajo consumo disponible 24/7 (plano de control, red y servicios esenciales) y una estación principal `x86_64` de mayor potencia que permanece apagada la mayor parte del tiempo y solo despierta bajo demanda.

---

## 1. Automatización de Servidor Bajo Demanda (`minecraft-on-demand`)

```mermaid
flowchart LR
    subgraph Externo["1. Usuarios y Discord"]
        Jugadores["Jugadores<br/>(Cliente Minecraft)"]
        Dashboard["Discord: Panel Dashboard<br/>(Iniciar · Actualizar · Guía)"]
        CanalNotif["Discord: Canal de Logs<br/>(Estado backup final)"]
    end

    subgraph Acceso["2. Control y Red Privada"]
        ZeroTier["Red ZeroTier (Network ID)<br/>Flow Rules: solo puertos<br/>del server (TCP/UDP + mods)"]
        Webhook["Webhook de Discord<br/>(Aviso backup final)"]
        Bot["Bot de Discord<br/>(Interacciones y control)"]

        ZeroTier ~~~ Webhook ~~~ Bot
    end

    subgraph Principal["3. Nodo Principal x86_64 (Bajo Demanda)"]
        WOL["WOL → Ping →<br/>Docker activo"]
        MCServer["Contenedor Docker:<br/>Servidor Minecraft"]
        Cron15["Cron cada 15 min:<br/>Copia local + rsync/SSH<br/>(Aviso in-game)"]
        Idle5["5 min sin actividad<br/>(Config. imagen Docker)"]
        Wait5["Servidor apagado:<br/>Espera 5 min por reinicio"]
        FinalBackup["Backup Final Seguridad:<br/>Copia local + rsync/SSH"]
        ShutdownPC["Apagar Nodo Principal"]

        Cron15 ~~~ ShutdownPC
    end

    subgraph Auxiliar["4. Nodo Auxiliar ARM (24/7)"]
        BackupRemoto["Almacenamiento Remoto<br/>(Copias vía rsync / SSH)"]
    end

    Jugadores <-->|"Túnel VPN"| ZeroTier
    ZeroTier <-->|"Puertos filtrados"| MCServer

    Dashboard -->|"Botón Iniciar"| Bot
    Bot -->|"Paquete mágico"| WOL
    WOL --> MCServer
    MCServer -.->|"Estado"| Dashboard

    MCServer --> Cron15
    Cron15 -->|"rsync / SSH"| BackupRemoto

    MCServer --> Idle5
    Idle5 --> Wait5
    Wait5 -->|"Se reactiva"| MCServer
    Wait5 -->|"No se reactiva"| FinalBackup
    FinalBackup -->|"rsync / SSH"| BackupRemoto
    FinalBackup -->|"Éxito / Fallo"| Webhook
    Webhook --> CanalNotif
    FinalBackup --> ShutdownPC
```

### Contexto y Problema

Alojar un servidor de Minecraft con modpacks pesados (`NeoForge`) requiere una cantidad considerable de RAM y rendimiento por hilo que un nodo ARM no puede ofrecer, pero mantener encendido un equipo `x86_64` dedicado las 24 horas del día para sesiones de juego esporádicas supone un gasto energético innecesario y desgaste de hardware.

### Cómo Funciona el Ciclo de Vida

En lugar de encender o apagar el servidor manualmente, implementé un flujo autónomo coordinado entre el nodo siempre activo y la estación principal:

1. **Disparador de Arranque (Discord Bot + Wake-on-LAN):** Desde el nodo ARM (24/7), un bot de Discord escucha las solicitudes de inicio de los jugadores. Al recibir la orden, valida el estado del host y envía un paquete mágico **Wake-on-LAN (WoL)** a través de la red local para despertar el servidor principal (**Dell OptiPlex XE2** corriendo Debian).
2. **Inicialización del Stack:** Al completar el arranque del sistema operativo anfitrión y el inicio automático del servicio de Docker, el bot levanta el entorno aislado del servidor de Minecraft (`NeoForge`), dejándolo listo para recibir conexiones en pocos minutos.
3. **Acceso de Jugadores (Red Privada Segmentada):** Una vez operativo el servicio, los jugadores invitados se conectan al puerto del servidor a través de una **red virtual privada (ZeroTier) dedicada exclusivamente al juego**, aislada de la red principal del homelab. Esto evita exponer el puerto `25565` directamente a Internet, sortea las limitaciones del CG-NAT residencial y mantiene los servicios internos fuera del alcance de los invitados.
4. **Detección de Inactividad y Apagado Escalonado:** El ciclo de cierre se gestiona en dos fases independientes para evitar pérdidas de datos y apagados prematuros:
   - **Auto-apagado del contenedor (5 minutos):** La imagen del servidor de Minecraft monitorea la actividad interna; tras 5 minutos sin jugadores conectados, guarda el mundo y detiene el contenedor de forma limpia.
   - **Vigilancia de host y gracia (5 minutos):** Un script programado en el host verifica periódicamente si el contenedor sigue activo. Al detectar que se ha detenido, inicia un periodo de gracia de 5 minutos en caso de que vuelva a iniciarse; si transcurrido ese tiempo el servicio no vuelve a levantarse, ejecuta el apagado seguro del sistema operativo (`shutdown`), reduciendo el gasto energético de la estación al mínimo de reposo (manteniendo únicamente la interfaz de red en escucha para WoL).

---

## 2. Infraestructura Base y Red (`personal-lab`)

```mermaid
flowchart LR
    subgraph Cliente["1. Acceso y Conectividad"]
        Dispositivos["Dispositivos / Cliente<br/>(Navegador · App)"]
        ZeroTier["ZeroTier<br/>(Red privada)"]
    end

    subgraph AlwaysOn["2. Nodo ARM (24/7)"]
        AdGuard["AdGuard Home<br/>(Bloqueo + DNS rewrite)"]
        Caddy["Caddy<br/>(Proxy inverso / HTTPS)"]
        Apps["Servicios Personales<br/>(Vaultwarden · Vikunja · Homarr)"]
        EdgeAgent["Portainer Edge Agent"]
        ProxyARM["Docker Socket Proxy"]
    end

    subgraph MainWorkstation["3. Estación Principal (Laptop) x86_64"]
        Portainer["Portainer<br/>(Gestión centralizada)"]
        WireGuard["WireGuard<br/>(Túnel legacy nube)"]
        ProxyPC["Docker Socket Proxy"]
        LabWorkloads["Laboratorio Efímero<br/>(Pruebas locales)"]
    end

    subgraph Cloud["4. Puente en Nube"]
        CloudVM["VM en Nube<br/>(Certificados / Contingencia)"]
    end

    Dispositivos <--> ZeroTier
    Dispositivos -->|"Consultas DNS"| AdGuard
    ZeroTier <--> AdGuard
    AdGuard -->|"Resuelve destino"| Caddy
    Caddy -->|"Enruta tráfico"| Apps

    Dispositivos -.->|"HTTPS 80/443 (Contingencia)"| CloudVM
    WireGuard <-->|"Túnel cifrado"| CloudVM
    WireGuard -.->|"Certificados / Acceso"| Caddy

    Apps -.->|"Estado contenedores"| ProxyARM
    LabWorkloads -.->|"Estado contenedores"| ProxyPC

    Portainer -->|"Gestión y stacks"| EdgeAgent
    EdgeAgent --> ProxyARM
    Portainer --> ProxyPC
    ProxyPC -->|"Gestión local"| LabWorkloads
```

Este entorno reúne mi aprendizaje autodidacta en Linux, redes y contenedores junto con las bases de mi carrera, aplicado a un escenario doméstico real: operar servicios privados detrás del CG-NAT de un proveedor residencial sin abrir puertos en el router. En la etapa actual, los servicios esenciales y de red corren en un nodo ARM de bajo consumo con Armbian, mientras la base del homelab sigue madurando y las pruebas quedan separadas en mi estación principal para no afectar la estabilidad de lo que ya está en marcha.

### Topología de Hardware
- **Nodo de Control 24/7 (ARM TV Box con Armbian/Debian):** Equipo de bajo consumo encargado de la resolución DNS, proxy inverso, malla VPN, bot de automatización y servicios ligeros de uso diario.
- **Estación Principal `x86_64` (Laptop HP):** Equipo principal desde donde se administra el entorno mediante la instancia central de **Portainer** y se ejecutan contenedores de prueba sin sobrecargar el nodo ARM.
- **Nodo Puente en la Nube (VM en Azure):** Instancia auxiliar que expone únicamente los puertos `80` y `443` hacia **Caddy** para proveer alcance público puntual en la renovación de certificados HTTPS y actuar como vía de acceso *legacy* de contingencia cuando no se dispone de cliente ZeroTier.

### Decisiones Técnicas y Seguridad
- **Conectividad Privada Segmentada y Contingencia (ZeroTier + WireGuard):** **ZeroTier** es la solución actual para tener acceso privado detrás del CG-NAT sin IP pública dedicada, usando redes virtuales separadas para aislar la red de administración del homelab de la red del servidor de juegos. Como complemento, un túnel **WireGuard** hacia la **VM en Azure** (limitado a los puertos `80` y `443` dirigidos a **Caddy**) da la salida pública necesaria para renovar los certificados TLS/HTTPS y sirve como acceso alternativo de respaldo.
- **DNS Interno y Proxy Inverso (AdGuard Home + Caddy):** **AdGuard Home** filtra rastreadores en toda la red y aplica *DNS rewrites* locales. Con esto, los dispositivos dentro de casa o conectados por VPN entran a servicios como **Vaultwarden**, **Vikunja** o **Homarr** usando subdominios limpios con HTTPS gestionado por **Caddy**, sin exponer los contenedores a Internet.
- **Gestión Centralizada con Mínimo Privilegio (Portainer + Docker Socket Proxy):** La instancia principal de **Portainer** en la laptop HP administra sus propios contenedores y los del nodo ARM mediante **Portainer Edge Agent**, permitiendo también revisar el nodo de juegos cuando está encendido bajo demanda. Para no montar `/var/run/docker.sock` directamente con permisos de root, ambos nodos usan **Docker Socket Proxy** (Tecnativa) para filtrar solo los endpoints necesarios de la API.

---

## Estructura del Repositorio

```text
.
├── docs/
│   ├── DiagramaMinecraftServerDark.svg      # Flujo de arranque y apagado on-demand
│   ├── DiagramaHomelab.svg                  # Topología general de red, VPN y servicios
│   └── Diagramas homelab.excalidraw         # Archivo fuente editable en Excalidraw
├── minecraft-on-demand/                     # Compose del servidor de juegos y scripts de control
└── personal-lab/                            # Stacks base, configuración de Caddy y plantillas .env
```