# Actividad 2

**Objetivo.** El objetivo de esta actividad es utilizar Ansible para aprovisionar y poner en marcha dos servidores web.

## Ejercicio 1

Describe la set-up definida con Docker que vamos a usar.

## Ejercicio 2

Define un playbook (`playbook.yml`) que
1. Instale el apache server (`apache2`)
2. Copie `index.html`a `/var/www/html/index.html`. El owner de la copia ha de ser `www-data` del grupo `www-data` y se deben asignar los permisos oportunos (poniendo el parámetro `mode: "0644"`)
3. Corra apache

Usando Ansible desde el controlador, ejecuta el playbook en todos los servidores y verifica que funciona conectándote (en tu navegador) a `localhost:8080` y `localhost:8081`.

Considero que, hasta ahora, esa es la mejor canción de Quevedo. ¿Qué opinas tú?

**Nota importante.** Ni el `Dockerfile` ni el `compose.yml` deben modificarse para la resolución de la actividad. Es decir, no se puede hacer la *trampa* de montar este directorio en los contenedores que representan los servicios web. Este directorio únicamente se monta en el controlador.