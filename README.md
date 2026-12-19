# Aprovisionamiento Zero-Touch Multi-Sucursal (Containerlab + Ansible + Jinja2)

Laboratorio de automatización de redes que modela una topología **Hub & Spoke (1 hub central y 3 sucursales)** sobre **FRRouting (FRR)** ejecutada en **Containerlab**.

El principio central del proyecto es **Source of Truth (SoT) + Infrastructure as Code**: toda la configuración de interfaces, direccionamiento IP, loopbacks, subredes LAN y rutas se define en un único archivo YAML (`inventory/network_sot.yml`). A partir de ahí, **Ansible** y **Jinja2** generan automáticamente los archivos `frr.conf` de cada router antes de levantar el laboratorio, evitando derivas de configuración entre sedes y permitiendo validar cambios en entornos efímeros.

---

## ¿Qué problema resuelve y qué demuestra?

En redes multi-sucursal operadas de forma manual, los cambios de direccionamiento, altas de sedes o ajustes de rutas suelen acumular diferencias silenciosas (*configuration drift*), errores tipográficos en CLI y poca visibilidad sobre quién modificó qué.

* **Elimina el *click-ops* / configuración manual por CLI:** no se entra router por router a teclear IPs, interfaces o rutas estáticas.
* **Reproducibilidad total:** destruir y volver a levantar toda la red produce el mismo estado de enrutamiento y conectividad.
* **Trazabilidad en Git:** los cambios de red se revisan como diffs en YAML y plantillas Jinja2, no como comandos perdidos en consola.
* **Separación de responsabilidades:** el modelo de datos (`inventory/network_sot.yml`), la lógica de renderizado (`templates/frr.conf.j2`), la ejecución (`playbooks/generate_configs.yml`) y la topología (`topology.clab.yml`) viven desacoplados.
* **Aplicación práctica en CV / entrevistas:** demuestra dominio de NetDevOps, automatización declarativa, control de versiones aplicado a infraestructura y pruebas rápidas en contenedores.

---

## Topología de red

```mermaid
flowchart LR
  hub["hub<br/>Router ID: 1.1.1.1<br/>LO: 10.255.0.1/32"]
  b1["branch1<br/>LAN: 192.168.10.0/24<br/>LO: 10.255.0.2/32"]
  b2["branch2<br/>LAN: 192.168.20.0/24<br/>LO: 10.255.0.3/32"]
  b3["branch3<br/>LAN: 192.168.30.0/24<br/>LO: 10.255.0.4/32"]

  hub ---|"eth1 · 172.16.1.0/30<br/>(.1 hub / .2 b1)"| b1
  hub ---|"eth2 · 172.16.2.0/30<br/>(.1 hub / .2 b2)"| b2
  hub ---|"eth3 · 172.16.3.0/30<br/>(.1 hub / .2 b3)"| b3
