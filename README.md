# sis313-proyecto-final.
# INFORME DEL PROYECTO FINAL SIS313

## Plataforma de Streaming Educativo USFX

**Materia:** Infraestructura, Plataformas Tecnológicas y Redes (SIS313)

**Semestre:** 1/2026

**Integrantes:**

* Nicol Milena Fernández Menacho – Proxy y DNS
* Morejón Morales Luz – Servidor APP1
* Andrade Mallco Aaron – Servidor APP2
* Paola Álvarez Oliva – Base de Datos y Backups

---

# 1. Introducción

El presente proyecto tiene como finalidad implementar una plataforma de streaming educativo para la Universidad San Francisco Xavier (USFX), aplicando los conocimientos desarrollados durante la asignatura de Infraestructura, Plataformas Tecnológicas y Redes.

La solución integra servicios de red, servidores Linux, balanceo de carga, seguridad, monitoreo y automatización, permitiendo construir una infraestructura distribuida con alta disponibilidad y tolerancia a fallos.

---

# 2. Objetivo

Implementar una plataforma web de alta disponibilidad para la visualización de contenidos educativos, accesible mediante el dominio interno **streaming.usfx.local**, incorporando balanceo de carga entre servidores de aplicación, base de datos centralizada, monitoreo en tiempo real, respaldos automáticos y comunicaciones seguras mediante HTTPS.

---

# 3. Problema

Las plataformas implementadas sobre un único servidor representan un punto único de falla. Cuando dicho servidor deja de funcionar o recibe una elevada cantidad de solicitudes, el servicio queda completamente indisponible.

Asimismo, la ausencia de monitoreo, copias de seguridad automáticas y mecanismos de cifrado incrementa el riesgo de pérdida de información y vulnerabilidades de seguridad.

---

# 4. Solución Implementada

Para resolver este problema se diseñó una arquitectura distribuida basada en múltiples servidores Linux.

La infraestructura está compuesta por un servidor Proxy encargado de recibir las peticiones de los usuarios y distribuirlas mediante balanceo de carga hacia dos servidores de aplicación (APP1 y APP2), donde se ejecuta la plataforma desarrollada en Node.js.

La información es almacenada en una base de datos MariaDB, mientras que Prometheus y Grafana permiten supervisar continuamente el estado de la infraestructura.

Además, se implementaron mecanismos de respaldo automático mediante scripts Bash y tareas Cron, así como comunicaciones seguras utilizando certificados TLS sobre HTTPS.

---

# 5. Tecnologías Utilizadas

Durante el desarrollo del proyecto se emplearon las siguientes tecnologías:

* Ubuntu Server como sistema operativo.
* Node.js y Express para el desarrollo de la aplicación web.
* Nginx como Proxy Inverso y Balanceador de Carga.
* MariaDB como gestor de base de datos.
* PM2 para la administración de procesos Node.js.
* BIND9 para la resolución DNS interna.
* Prometheus para la recolección de métricas.
* Grafana para la visualización y monitoreo.
* Cron para la automatización de tareas.
* Bash para scripts administrativos.
* HTTPS con certificados TLS para proteger las comunicaciones.

---

# 6. Integración de los Laboratorios SIS313

El proyecto integra los conocimientos adquiridos durante los laboratorios de la asignatura.

### Laboratorio 4.1

Se implementó la infraestructura de alta disponibilidad utilizando Nginx como balanceador de carga entre los servidores APP1 y APP2, además del monitoreo mediante Prometheus y Grafana.

### Laboratorio 4.2

Se configuró el servidor DNS utilizando BIND9 para permitir el acceso mediante el dominio interno:

**streaming.usfx.local**

### Laboratorio 5.1

Se aplicaron técnicas de hardening y se configuró HTTPS utilizando certificados TLS para proteger las comunicaciones.

### Laboratorio 5.2

Se implementó Fail2ban para la detección y mitigación de intentos de acceso no autorizados mediante el análisis de registros del sistema.

### Laboratorio 6.1

Se desarrollaron scripts Bash destinados a automatizar tareas administrativas y facilitar la gestión del servidor.

### Laboratorio 6.2

Se configuró un sistema de respaldos automáticos utilizando Cron, además de procedimientos para la recuperación de la información.

---

# 7. Arquitectura de la Solución

La infraestructura está organizada en varias capas.

Los usuarios realizan las solicitudes hacia el dominio **streaming.usfx.local**, el cual es resuelto por el servidor DNS.

Posteriormente, el servidor Proxy Nginx recibe las peticiones HTTPS y distribuye el tráfico entre los servidores APP1 y APP2 mediante balanceo de carga.

Ambos servidores de aplicación utilizan una base de datos MariaDB centralizada, mientras que Prometheus recopila métricas del sistema y Grafana las presenta mediante paneles de monitoreo en tiempo real.

Adicionalmente, los respaldos son ejecutados automáticamente mediante tareas Cron.

---

# 8. Estrategia de Implementación

La implementación del proyecto se realizó de forma progresiva.

Inicialmente se configuró la red correspondiente a la VLAN 214 y la comunicación entre todos los servidores.

Posteriormente se instaló y configuró el servidor DNS utilizando BIND9, permitiendo la resolución del dominio interno.

Luego se desplegó el Proxy Inverso con Nginx y se configuró el balanceo de carga hacia APP1 y APP2.

A continuación se integró la base de datos MariaDB y se implementó el monitoreo mediante Prometheus y Grafana.

Finalmente se automatizaron las tareas de respaldo utilizando scripts Bash y Cron.

Para validar el balanceo de carga se ejecutó el siguiente comando desde el servidor Proxy:

```
curl -k https://streaming.usfx.local | grep app
```

Este comando permite comprobar que las solicitudes son atendidas alternadamente por los servidores APP1 y APP2.

---

# 9. Validación del Sistema

Con el propósito de verificar el correcto funcionamiento de la plataforma se realizaron diversas pruebas funcionales.

En primer lugar, se comprobó el acceso exitoso mediante el dominio **streaming.usfx.local**, validando la correcta resolución DNS y el funcionamiento del servicio HTTPS.

Posteriormente se verificó el balanceo de carga entre los servidores APP1 y APP2, confirmando que las solicitudes eran distribuidas correctamente por Nginx.

Para validar la tolerancia a fallos se ejecutó una prueba controlada deteniendo uno de los servidores de aplicación mediante el comando:

```
pm2 stop app1
```

A pesar de la interrupción del servicio en APP1, la plataforma continuó funcionando gracias a que el Proxy redireccionó automáticamente las solicitudes hacia APP2.

Finalmente, el estado de toda la infraestructura fue supervisado mediante Prometheus y Grafana, permitiendo verificar el consumo de recursos y la disponibilidad de los servicios en tiempo real.

---

# 10. Conclusiones

La implementación permitió desarrollar una plataforma web distribuida con alta disponibilidad, capaz de continuar prestando servicio incluso ante la caída de uno de los servidores de aplicación.

El uso de Nginx como balanceador de carga, Node.js para la aplicación, MariaDB como base de datos y PM2 para la administración de procesos permitió construir una solución estable y escalable.

Asimismo, la incorporación de HTTPS, monitoreo continuo y respaldos automáticos incrementó significativamente la seguridad, disponibilidad y confiabilidad de la infraestructura.

Finalmente, el proyecto permitió integrar de manera práctica los conocimientos adquiridos durante los laboratorios de la asignatura SIS313, demostrando la aplicación conjunta de tecnologías de redes, servidores Linux, seguridad informática y administración de infraestructura.
