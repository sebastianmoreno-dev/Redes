# Práctica 1: Configuración Básica de Interfaces y Direccionamiento IP (ESCOM - UPIICSA)

Este repositorio contiene el archivo de simulación de **Cisco Packet Tracer** correspondiente a la primera práctica de redes de computadoras. El objetivo principal es construir y levantar la conectividad física y lógica de dos redes de área local (LAN) conectadas mediante un enlace serial punto a punto (WAN).

---

## Objetivos de la Práctica

1. **Identificación de dispositivos:** Asignar los nombres de host correspondientes (`ESCOM` y `UPIICSA`) a los enrutadores de la topología mediante consola (CLI).
2. **Direccionamiento de hosts:** Configurar manualmente las direcciones IPv4, máscaras de subred y puertas de enlace predeterminadas (_Default Gateway_) en los dispositivos finales.
3. **Configuración de redes LAN:** Asignar direcciones IPv4 y habilitar las interfaces `FastEthernet` de ambos routers para funcionar como puerta de enlace de sus respectivas subredes.
4. **Configuración de enlace WAN serial:** Establecer el direccionamiento de la red punto a punto entre ambos enrutadores, configurando la sincronización de reloj en el extremo DCE (`ESCOM`) y levantando ambas interfaces seriales.
5. **Verificación de conectividad:** Comprobar el estado activo de los enlaces en capa física y validar la comunicación local de cada red hacia su respectivo router mediante pruebas ICMP (`ping`).
6. **Persistencia:** Guardar la configuración activa en la memoria no volátil (NVRAM) de ambos routers.

---

## Topología de Red

La topología está dividida en tres segmentos de red independientes:

- **Red LAN 1 (ESCOM):** `192.168.10.0 /24`
- **Red LAN 2 (UPIICSA):** `192.168.20.0 /24`
- **Enlace WAN Serial:** `10.10.10.0 /24`

### Tabla de Direccionamiento

| Dispositivo               | Interfaz        | Dirección IP    | Máscara de Subred | Default Gateway | Notas               |
| :------------------------ | :-------------- | :-------------- | :---------------- | :-------------- | :------------------ |
| **ESCOM** (Router 1841)   | `Fa0/0`         | `192.168.10.1`  | `255.255.255.0`   | N/A             | Gateway LAN ESCOM   |
| **ESCOM** (Router 1841)   | `Se0/0/0`       | `10.10.10.1`    | `255.255.255.0`   | N/A             | Extremo DCE (reloj) |
| **UPIICSA** (Router 1841) | `Fa0/0`         | `192.168.20.1`  | `255.255.255.0`   | N/A             | Gateway LAN UPIICSA |
| **UPIICSA** (Router 1841) | `Se0/0/1`       | `10.10.10.2`    | `255.255.255.0`   | N/A             | Extremo DTE         |
| **PC0**                   | `FastEthernet0` | `192.168.10.10` | `255.255.255.0`   | `192.168.10.1`  | Host LAN 1          |
| **Laptop0**               | `FastEthernet0` | `192.168.10.11` | `255.255.255.0`   | `192.168.10.1`  | Host LAN 1          |
| **PC1**                   | `FastEthernet0` | `192.168.20.10` | `255.255.255.0`   | `192.168.20.1`  | Host LAN 2          |
| **Server0**               | `FastEthernet0` | `192.168.20.11` | `255.255.255.0`   | `192.168.20.1`  | Servidor LAN 2      |

---

## Pruebas Realizadas

- **Verificación de capa física:** Todos los enlaces entre dispositivos finales, switches (`2960-24TT`) y routers (`1841`) presentan estado activo (`up/up`).
- **Conectividad en Red ESCOM:** Pruebas ICMP exitosas desde `PC0` hacia `192.168.10.1` (Gateway) y `10.10.10.1` (Serial local) con `0%` de pérdida de paquetes.
- **Conectividad en Red UPIICSA:** Pruebas ICMP exitosas desde `PC1` hacia `192.168.20.1` (Gateway) y `10.10.10.2` (Serial local) con `0%` de pérdida de paquetes.

> **Nota:** Al tratarse de una práctica introductoria de direccionamiento e interfaces directamente conectadas, no se implementa enrutamiento estático ni dinámico entre las redes LAN remotas.

---

## 🛠️ Herramientas Utilizadas

- **Simulador:** Cisco Packet Tracer
- **Equipamiento simulado:** Routers Cisco 1841, Switches Cisco 2960-24TT, Equipos finales (PC, Laptop, Servidor).
