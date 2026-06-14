# Implementación y Auditoría de un Entorno Seguro Virtualizado 

Este repositorio contiene el diseño arquitectónico, la documentación técnica y los resultados de auditoría de una infraestructura de ciberseguridad avanzada orientada a Pequeñas y Medianas Empresas (PYMEs). 

El proyecto demuestra cómo desplegar un sistema de **Defensa en Profundidad** y centralización de eventos (SIEM/XDR) utilizando exclusivamente herramientas de Software Libre (Open Source), reduciendo el coste de licencias a 0€ y optimizando la gestión mediante automatización.

---

## Objetivos del Proyecto
*   Diseñar una arquitectura de red segmentada segura.
*   Desplegar sistemas de protección, detección y engaño.
*   Centralizar la monitorización y respuesta ante incidentes (SIEM/XDR).
*   Validar la resiliencia del sistema mediante pruebas de estrés y simulaciones de ataque.

---

## Arquitectura del Sistema (Defensa en Profundidad)

La infraestructura se diseñó bajo un modelo progresivo de tres anillos de seguridad, garantizando el aislamiento de los servicios críticos.

![Diagrama de Topología de Red](imagenes/diagrama-de-red.png)

### Tecnologías Integradas
1.  **Seguridad Perimetral (pfSense):** Configurado como Gateway principal. Gestiona la segmentación estricta entre la red corporativa (LAN) y la zona desmilitarizada aislada (DMZ).
2.  **Detección de Intrusos IDS/IPS (Suricata):** Motor de inspección profunda de paquetes multihilo. Analiza el tráfico interno en busca de firmas maliciosas.
3.  **Defensa Proactiva y Señuelo (Cowrie):** Honeypot de interacción media desplegado en la DMZ. Emula un sistema de archivos UNIX para capturar tácticas de ataque (fuerza bruta SSH) sin poner en riesgo la red real.
4.  **Cerebro Central SIEM/XDR (Wazuh):** Panel de control unificado. Recolecta, correlaciona y analiza en tiempo real los logs generados por pfSense, Suricata y Cowrie.

---

## Auditoría y Resultados Reales

El entorno fue sometido a pruebas de penetración controladas (Pentesting) para validar su eficacia. El sistema demostró un **Tiempo Medio de Detección (MTTD) inferior a 5 minutos**.

### 1. Detección de Reconocimiento (Escaneo Nmap)
Al simular un escaneo de puertos agresivo, Suricata identificó inmediatamente los patrones de reconocimiento y generó alertas críticas hacia el panel central.

![Alerta Suricata en Wazuh](imagenes/Fase6/5.png)

### 2. Captura de Fuerza Bruta (SSH)
Los intentos automatizados de intrusión fueron dirigidos hacia el Honeypot. Cowrie registró las credenciales utilizadas y las técnicas del atacante, mientras Wazuh orquestaba el bloqueo y la visualización del ataque.

![Alerta Honeypot en Wazuh](imagenes/Fase6/3.png)

---

## Documentación Completa del Proyecto

Toda la justificación técnica, el despliegue paso a paso, la resolución de incidencias (como la gestión de inodos por saturación de logs) y el estudio de viabilidad económica (presupuesto de 1.300€ de CAPEX y 0€ en licencias) se encuentran detallados en la memoria oficial del proyecto.

👉 **[Ver Memoria Técnica del Proyecto (PDF)](/Proyecto-final-Sergio-de-Prado-Lourido.pdf)**

---

## Autor
**Sergio de Prado Lourido**
*Técnico Superior en Administración de Sistemas Informáticos en Red (ASIR)*

> *Nota: Este repositorio documenta la arquitectura y los resultados del proyecto (Proof of Concept). El despliegue físico original se realizó en un entorno local virtualizado, cuyas máquinas han sido desmanteladas tras la exitosa auditoría y presentación.*