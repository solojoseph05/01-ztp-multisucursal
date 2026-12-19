# Aprovisionamiento Zero-Touch Multi-Sucursal (Containerlab + Ansible + Jinja2)

Laboratorio de redes que modela un **hub central y 3 sucursales** sobre **FRRouting (FRR)** en **Containerlab**. Toda la configuración de interfaces, direccionamiento y rutas estáticas se genera automáticamente desde un único archivo YAML (*Source of Truth*) usando plantillas **Jinja2** y **Ansible**.

## Objetivo
Eliminar la configuración manual (*click-ops*) y garantizar reproducibilidad total: cualquier cambio en una sucursal o subred se edita en `inventory/network_sot.yml`, se regeneran los archivos `frr.conf` y se despliega en segundos.

## Topología

```mermaid
flowchart LR
  hub[hub<br/>172.16.1.1 / .2.1 / .3.1]
  b1[branch1<br/>192.168.10.0/24]
  b2[branch2<br/>192.168.20.0/24]
  b3[branch3<br/>192.168.30.0/24]
  hub ---|eth1| b1
  hub ---|eth2| b2
  hub ---|eth3| b3
