# 📚 Investigación de Conceptos de Arquitectura, Infraestructura y Alta Disponibilidad

---

## 📋 Índice
1. [Arquitectura de 3 Capas (3 Layer Architecture)](#1-arquitectura-de-3-capas-3-layer-architecture)
2. [Estrategias de Recuperación ante Desastres (DR Strategies)](#2-estrategias-de-recuperación-ante-desastres-dr-strategies)
3. [RTO (Recovery Time Objective) y RPO (Recovery Point Objective)](#3-rto-recovery-time-objective-y-rpo-recovery-point-objective)
4. [Algoritmos de Balanceo de Carga (Load Balancing Algorithms)](#4-algoritmos-de-balanceo-de-carga-load-balancing-algorithms)
5. [Nodos Trabajadores y Nodos Maestros (Worker Nodes / Master-Slave)](#5-nodos-trabajadores-y-nodos-maestros-worker-nodes--master-slave)
6. [Alta Disponibilidad (HA)](#6-alta-disponibilidad-ha)
7. [Replicación (Replication)](#7-replicación-replication)
8. [Keepalived](#8-keepalived)
9. [SLA (Service Level Agreement)](#9-sla-service-level-agreement)
10. [RAID (Redundant Array of Independent Disks)](#10-raid-redundant-array-of-independent-disks)
11. [Resiliencia (Resilience)](#11-resiliencia-resilience)
12. [Escalabilidad vs Elasticidad (Scalability vs Elasticity)](#12-escalabilidad-vs-elasticidad-scalability-vs-elasticity)

---

### 1. Arquitectura de 3 Capas (3 Layer Architecture)
Patrón de diseño de software que divide una aplicación en tres niveles lógicos e independientes:
- **Capa de Presentación:** La interfaz de usuario (UI) que recibe las entradas del cliente.
- **Capa de Lógica de Negocio:** El servidor de aplicaciones donde se procesan las reglas y operaciones del sistema.
- **Capa de Datos:** El sistema de almacenamiento o base de datos que persiste la información.

### 2. Estrategias de Recuperación ante Desastres (DR Strategies)
Plan estratégico que define cómo una organización recupera su infraestructura tecnológica y operaciones tras una falla crítica o desastre natural. Las estrategias principales incluyen:
- **Sitio Frío (Cold Site):** Infraestructura básica lista, pero sin datos ni equipos configurados (recuperación lenta).
- **Sitio Tibio (Warm Site):** Hardware configurado y sincronizaciones periódicas de datos (recuperación media).
- **Sitio Caliente (Hot Site):** Duplicado exacto del centro de datos funcionando en tiempo real con replicación activa (recuperación casi instantánea).

### 3. RTO (Recovery Time Objective) y RPO (Recovery Point Objective)
Métricas fundamentales para el diseño de planes de continuidad del negocio:
- **RTO (Objetivo de Tiempo de Recuperación):** El tiempo máximo aceptable que un sistema puede estar fuera de servicio después de una falla.
- **RPO (Objetivo de Punto de Recuperación):** La cantidad máxima de datos medidos en tiempo que la organización está dispuesta a perder (frecuencia de los respaldos).

### 4. Algoritmos de Balanceo de Carga (Load Balancing Algorithms)
Métodos que utiliza un balanceador para distribuir el tráfico entre varios servidores:
- **Round Robin:** Distribuye las peticiones en secuencia circular una por una a cada servidor.
- **Least Connections (Menos conexiones):** Envía la petición al servidor que tenga el menor número de conexiones activas en ese momento.
- **IP Hash:** Utiliza la dirección IP del cliente para determinar qué servidor atenderá la petición, garantizando persistencia de sesión.
- **Weighted (Ponderado):** Asigna un peso a cada servidor según sus capacidades de hardware (CPU/RAM).

### 5. Nodos Trabajadores y Nodos Maestros (Worker Nodes / Master-Slave)
Arquitectura distribuida para coordinación de tareas:
- **Master / Control Plane:** Nodo central encargado de administrar, coordinar, tomar decisiones y asignar tareas en el clúster.
- **Worker Nodes / Slaves:** Nodos subordinados ejecutores que procesan las tareas encomendadas por el nodo maestro y ejecutan las aplicaciones.

### 6. Alta Disponibilidad (HA - High Availability)
Diseño de sistemas informáticos garantizados para operar de forma continua sin interrupciones durante un periodo prolongado. Se logra eliminando **puntos únicos de falla (SPOF)** mediante redundancia de hardware, redes y componentes.

### 7. Replicación (Replication)
Proceso de copiar y mantener sincronizados datos en múltiples servidores o bases de datos. 
- **Sincrónica:** El servidor principal espera la confirmación de escritura de los nodos réplica antes de responder al cliente (mayor consistencia, menor velocidad).
- **Asincrónica:** El servidor principal escribe los datos y responde inmediatamente, enviando los cambios a las réplicas en segundo plano (mayor velocidad, riesgo menor de desfase).

### 8. Keepalived
Herramienta de software en Linux que proporciona servicios de alta disponibilidad y balanceo de carga mediante el protocolo **VRRP** (Virtual Router Redundancy Protocol). Permite compartir una **IP Virtual (VIP)** entre varios servidores; si el servidor primario falla, Keepalived transfiere automáticamente la IP Virtual al servidor de respaldo sin interrupción perceptible para el usuario.

### 9. SLA (Service Level Agreement / Acuerdo de Nivel de Servicio)
Compromiso formal o contrato entre un proveedor de servicios de TI y sus clientes que define los niveles de calidad, disponibilidad y rendimiento esperados (ejemplo: "Garantía de disponibilidad del 99.9% anual").

### 10. RAID (Redundant Array of Independent Disks)
Tecnología de almacenamiento que combina varios discos duros físicos en una sola unidad lógica para lograr mayor velocidad, redundancia o ambas:
- **RAID 0 (Striping):** Divide datos entre discos. Alta velocidad, sin redundancia (si falla un disco, se pierden los datos).
- **RAID 1 (Mirroring):** Duplica los datos exactamente en dos discos. Alta redundancia.
- **RAID 5:** Distribución de datos con paridad. Soporta la falla de 1 disco.
- **RAID 10 (1+0):** Combinación de mirroring y striping. Alta velocidad y alta redundancia.

### 11. Resiliencia (Resilience)
Capacidad de un sistema informático para resistir, adaptarse y recuperarse automáticamente ante fallas, errores de hardware, ataques o picos inesperados de tráfico sin interrumpir la operación del servicio para el usuario final.

### 12. Escalabilidad vs Elasticidad (Scalability vs Elasticity)
- **Escalabilidad:** Capacidad planificada de un sistema para manejar una mayor carga de trabajo aumentando recursos (Escalabilidad Vertical: más RAM/CPU; Escalabilidad Horizontal: más servidores).
- **Elasticidad:** Capacidad dinámica de un sistema para **aprovisionar y liberar recursos automáticamente en tiempo real** según la demanda fluctuante (ejemplo: autoescala en la nube durante un evento de ventas y reduce servidores cuando la demanda baja).