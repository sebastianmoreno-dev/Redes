# Redes de Computadoras - Prácticas de Laboratorio

Este repositorio recopila las prácticas, topologías y configuraciones desarrolladas durante el semestre utilizando **Cisco Packet Tracer**. El enfoque principal de este portafolio es el dominio de la configuración mediante línea de comandos (**CLI**), resolución de problemas (*troubleshooting*) y simulación de entornos estrictos tipo examen sin asistencia gráfica.

## 📋 Índice de Prácticas

| # | Nombre de la Práctica | Topología / Actividad | Temas Principales | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [Configuración Básica de Interfaces y Direccionamiento IP](./Practica-01) | ESCOM - UPIICSA | Direccionamiento IPv4, gateways, interfaces FastEthernet/Serial, sincronización DCE y pruebas ICMP. | ✅ Completada |
| **02** | [Seguridad Básica, Contraseñas y Banners en Cisco IOS](./Practica-02) | Activity 11.2.2 (`R1-ISP`, `R2-Central`, `S1-Central`) | Protección de modos de acceso (`EXEC`, consola, `VTY`), cifrado de contraseñas y mensajes `Banner MOTD`. | ✅ Completada |
| **03** | *Próximamente* | — | — | ⏳ Pendiente |

## 📂 Estructura del Repositorio

Cada carpeta dentro de este repositorio contiene los siguientes recursos para su fácil consulta y replicación:

```text
├── README.md                 # Índice general del repositorio (este archivo)
├── Practica-01/
│   ├── practica01.pkt        # Archivo de topología resuelto en Cisco Packet Tracer
│   └── README.md             # Documentación técnica, tabla de direccionamiento y pruebas
├── Practica-02/
│   ├── activity-11.2.2.pka   # Actividad resuelta al 100% en Cisco Packet Tracer
│   └── README.md             # Documentación de políticas de seguridad, banners y verificación
└── ...
```

## 🛠️ Metodología de Trabajo

* **Configuración 100% por CLI:** Todas las configuraciones en routers y switches se realizan directamente en la interfaz de línea de comandos de Cisco IOS, prescindiendo de la pestaña gráfica *Config*.
* **Verificación por Capas:** Validación sistemática de conectividad (capa física/enlace mediante indicadores de estado, y capa de red mediante `ping`, PDUs y tablas de enrutamiento) y auditoría de archivos de configuración (`running-config` / `startup-config`).
* **Persistencia:** Respaldo obligatorio de configuraciones activas en la memoria no volátil (`NVRAM`) en todos los dispositivos administrables al finalizar cada práctica.