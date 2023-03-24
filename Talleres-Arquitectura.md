# Taller 1: Introducción a Docker


## Paso 1: Instalar e Iniciar Docker

Ejecuta como root o con permisos de root el siguiente comando, para actualizar los repositorios en la máquina virtual recién creada:

**`apt-get update`**

![image](https://user-images.githubusercontent.com/127350584/227655229-a8619666-7376-4a13-95d6-466ddbe6a4d8.png)

Luego ejecuta el siguiente comando para instalar Docker:

**`apt-get install docker.io`**

![image](https://user-images.githubusercontent.com/127350584/227655579-54a100f7-db44-480b-bb9e-d941e87d15dc.png)

Luego iniciar el servicio si esta apagado con:

**`/etc/init.d/docker start`**

![image](https://user-images.githubusercontent.com/127350584/227655774-8e1cfde5-950c-427b-9ceb-d05743131f5e.png)

## Paso 2: Bajar imágenes del repositorio de Docker en específico la de Ubuntu 18.04

Para bajar una imagen utilizamos el comando docker pull, en este caso bajaremos la imagen de Ubuntu 18.04 para esto ejecutamos el comando:

**`docker pull ubuntu:18.04`**

![image](https://user-images.githubusercontent.com/127350584/227656083-9cb8d011-9f4f-4949-94a0-5241c1da4dc5.png)



