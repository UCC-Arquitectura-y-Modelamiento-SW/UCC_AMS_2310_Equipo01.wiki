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

## Paso 3: Crear container con Docker y administrarlo

Utilizar el comando docker run, en este caso crearemos un container con Ubuntu 18.04 y ejecutaremos dentro el comando /bin/bash, el cual es una consola o terminal, nótese que al terminar la ejecución del /bin/bash con exit, el comando con el que fue creado el container termina su ejecución y el container es finalizado con el estado exit(0), finalizado más no eliminado

**`docker run -it ubuntu:18.04 /bin/bash`**

![image](https://user-images.githubusercontent.com/127350584/227656541-04588270-167e-4279-9875-34b9c29d0c3c.png)

Al ser creado el container creara un id único, el cual puedes obtener cuando se coloca el nuevo prompt, al terminar de ejecutar el comando anterior, verás algo como:

**`root@e6b272bfcbc2:/#`**

![image](https://user-images.githubusercontent.com/127350584/227656716-07b39732-fcad-4992-b8d1-5ce15eea4175.png)


Continuando, luego ejecuta dentro del container el comando ls para mostrar los archivos actuales en la carpeta que te encuentres

**`ls`**

![image](https://user-images.githubusercontent.com/127350584/227656751-8af0ae30-fa0c-4030-8008-19ef962c9034.png)

En otra terminal ingresa y ejecuta el comando docker ps -a podrás ver que dicho container se encuentra en estado activo: verás una salida como la siguiente:

**`docker ps -a`**

![image](https://user-images.githubusercontent.com/127350584/227656803-63595f20-84a1-42d5-bd16-6fb6dd132bd0.png)

Ahora para volver a iniciar el container ejecuta:

**`docker start id_container`**

![image](https://user-images.githubusercontent.com/127350584/227656852-22e4cee3-ecde-483a-bb64-f22c07599b8c.png)


Esto reinicia la ejecución de container con el id que hallas colocado ahora para volver a ingresar, puedes ejecutar:

**`docker exec -it id_container /bin/bash`**

![image](https://user-images.githubusercontent.com/127350584/227656926-7c7ec600-c0d9-418e-aadd-1d158e08f42f.png)

## Paso 4: Detener y borrar el container

Para detener el container puedes ejecutar el comando:

**`docker stop id_container`**

![image](https://user-images.githubusercontent.com/127350584/227656993-3a0a639d-20d0-4c94-8f75-ed9a5bc0cffd.png)


Esto solo detendrá su ejecución, pero no lo eliminará, para poder eliminar y borrar el container debes de ejecutar el siguiente comando:

**`docker rm id_container`**

![image](https://user-images.githubusercontent.com/127350584/227657051-13d8fc74-3ec5-487d-8596-1b3d7e037e19.png)

Para poder eliminarlo debes detener primero el container. En algunos casos debes usar la opción -f para forzar que se borre, según las dependencias con 
otras imágenes o containers. Puedes comprabar que ya no exista con el comando:

**`docker ps -a`**

![image](https://user-images.githubusercontent.com/127350584/227657121-470ce698-ee16-4dde-9ac3-c7e57bec304c.png)

# Taller 2: Acceso público de containers



