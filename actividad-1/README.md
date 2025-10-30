# Actividad 1

**Objetivo.** Repasar Docker y entender 1) la arquitectura de Ansible y 2) cómo funciona Ansible.

En esta actividad se simulará (usando Docker) el escenario en el que tenemos un nodo controlador (ejecutando Ansible) y varios nodos controlados.

## Ejercicio 1

Lee el fichero `compose.yml` así como el `Dockerfile` y haz lo siguiente:
1. Describe qué se hace en cada uno de los ficheros
2. Identifica el nodo controlador
3. Identifica qué tiene que instalarse en cada nodo controlado para que el nodo controlador pueda conectarse con Ansible


## Ejercicio 2

Lee los ficheros relacionados con Ansible (`hosts.ini`, `playbook.yml` y `ansible.cfg`) y describe qué hacen.

## Ejercicio 3

1. Levanta la red con docker compose
```
docker compose up -d --build
```

2. Conéctate al nodo controlador
```
docker compose exec -it <nombre_contenedor_controlador> /bin/bash
```

3. Usando un comando ad-hoc de Ansible, manda un ping a todas la bases de datos

4. Ídem, pero a todas las apps

5. Chrony es un servicio que mantiene el reloj del sistema sincronizado con servidores de tiempo NTP para asegurar una hora precisa en todo momento. El playbook instala y activa el servicio de sincronización horaria. 
Ejecuta el playbook en todos los nodos. ¿Por qué `changed`>0?

6. Ejecuta otra vez el mismo comando que el paso anterior. ¿Por qué `changed`=0?

7. Para y destruye los contenedores con 
```bash
docker compose down -v --rmi all
```