# Práctica 2: Seguridad Básica, Contraseñas y Banners en Cisco IOS (Activity 11.2.2)

Esta práctica corresponde a la **Actividad 11.2.2** de Cisco Packet Tracer, enfocada en asegurar el acceso administrativo local y remoto en dispositivos de red (routers y switches) mediante contraseñas, cifrado de credenciales y mensajes de advertencia legal (banners).

## Objetivos de la Práctica

1. **Protección de niveles de acceso administrativo:** Restringir el ingreso al modo usuario (consola física), al modo privilegiado (`EXEC`) y a las terminales virtuales (`VTY`) en los routers **R1-ISP** y **R2-Central**, así como en el switch **S1-Central**.
2. **Configuración de mensajes de advertencia (Banner MOTD):** Establecer un aviso de sistema seguro que se despliegue automáticamente antes de solicitar credenciales de acceso.
3. **Cifrado de contraseñas en la configuración activa:** Activar el servicio global de encriptación para evitar que las contraseñas de línea (consola y VTY) queden expuestas en texto plano dentro del archivo de configuración.
4. **Verificación y persistencia:** Comprobar el correcto funcionamiento del bloqueo de acceso tras cerrar sesión y guardar los cambios en la memoria no volátil (`NVRAM`).

## Topología de Red

La topología consta de los siguientes equipos de infraestructura y terminales (en esta práctica no se configura direccionamiento IP ni enlaces físicos, ya que el enfoque es exclusivamente el aseguramiento lógico del acceso):

- **Routers:** `R1-ISP` y `R2-Central` (Cisco 1841)
- **Switch:** `S1-Central` (Cisco 2960-24TT)
- **Dispositivos finales:** `Eagle Server`, `PC 1A` y `PC 1B`

## Parámetros de Seguridad Aplicados

| Parámetro / Nivel de Acceso                 | Dispositivos Aplicados               | Valor / Política Configurada                                    |
| :------------------------------------------ | :----------------------------------- | :-------------------------------------------------------------- |
| **Contraseña Modo Privilegiado (Secreta)**  | `R1-ISP`, `R2-Central`, `S1-Central` | `class` (cifrada por defecto)                                   |
| **Contraseña Línea de Consola (`con 0`)**   | `R1-ISP`, `R2-Central`, `S1-Central` | `cisco` (con inicio de sesión habilitado)                       |
| **Contraseña Líneas Virtuales (`vty 0 4`)** | `R1-ISP`, `R2-Central`, `S1-Central` | `cisco` (con inicio de sesión habilitado)                       |
| **Servicio de Encriptación**                | `R1-ISP`, `R2-Central`, `S1-Central` | Activado globalmente para ocultar contraseñas de línea          |
| **Banner MOTD**                             | `R1-ISP`, `R2-Central`, `S1-Central` | `This is a secure system.` _(sensible a mayúsculas/minúsculas)_ |

## Verificación y Resultados

- **Despliegue de Banner:** Al iniciar conexión en cualquiera de los tres dispositivos desde la consola (`CLI`), se muestra el mensaje de advertencia antes de solicitar credenciales.
- **Autenticación por niveles:** Se validó la solicitud de contraseña tanto al ingresar al modo usuario como al escalar al modo privilegiado.
- **Auditoría de configuración activa:** Se verificó mediante la inspección de la configuración en ejecución que todas las contraseñas (secreta, consola y líneas virtuales) aparecen cifradas.
- **Evaluación de la actividad:** Se alcanzó el **100% de completado** (_Completion: 100%_) tras guardar la configuración en la `NVRAM` de todos los equipos.
