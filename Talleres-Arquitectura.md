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

## Paso 1: Crear container y exponer los puertos

Luego de haber ingresado a tu máquina virtual con Docker instalado, ejecutar el siguiente comando para crear una máquina virtual con Ubuntu:18.04

**`docker run -it -d -p 8001:80 --name=apache ubuntu:18.04 /bin/bash`**

![image](https://user-images.githubusercontent.com/127350584/227659092-1eeca1eb-9a20-4449-9bfe-509d2285c380.png)

## Paso 2: Acceder al container que está en segundo plano

Para acceder al container debes de ejecutar el comando:

**`docker exec -it apache /bin/bash`**

![image](https://user-images.githubusercontent.com/127350584/227659132-00bae247-90c2-4e5d-b0d4-9e68646f764a.png)

Luego de ingresar al container actualiza el repositorio de ubuntu:

**`apt-get update`**

![image](https://user-images.githubusercontent.com/127350584/227659166-0e49d59d-e343-48af-a818-1c6cb8adbf74.png)

Luego instala Apache con el siguiente comando:

**`apt-get install apache2`**

![image](https://user-images.githubusercontent.com/127350584/227659220-06c91fb8-075f-4abb-9f8b-8651b06205ac.png)

Luego inicia apache con el comando

**`/etc/init.d/apache2 start`**

![image](https://user-images.githubusercontent.com/127350584/227659254-98af4c33-ed87-4e5e-9ddb-7ce5351ce1d8.png)

Luego ejecuta exit para salir del container

**`exit`**

![image](https://user-images.githubusercontent.com/127350584/227659279-6d48e307-d337-4c6e-a95b-3c49216d70e0.png)

## Paso 3: Accede al sitio localizado enlazado al container

Para esto debes de obtener el ip de tu máquina virtual, en este caso el IP público, dependiendo del proveedor puedes verlo con el comando, podría ser la interfaz eth0 en algunos casos:

**`ifconfig -a`**

![image](https://user-images.githubusercontent.com/127350584/227659329-10c84d88-c784-4724-9775-e2eb57ddb16f.png)

buscar el IP público o bien con el IP público asignado por tu proveedor de la nube, solo debes acceder desde el navegador como

**`http://IP:PORT`**

![image](https://user-images.githubusercontent.com/127350584/227659379-c167a7b9-39f7-4793-ba7b-1754f6b78f33.png)

## Paso 4: Ver IP del container

En algunos casos, como prueba local podrás acceder al IP del container, ya sea desde adentro del mismo con ifconfig o bien con el comando docker en otra consola ejecutando:

**`docker inspect apache | grep IPAddres`**

![image](https://user-images.githubusercontent.com/127350584/227659437-35d93511-d25d-42a5-8b9b-ceed8b5ad530.png)

# Taller 3: Creación de imágenes de containers con Dockerfiles

## Paso 1: Crear el archivo Dockerfile e index.html

Primero debes crear el archivo llamado "Dockerfile" con el siguiente contenido:

![image](https://user-images.githubusercontent.com/127350584/227659771-71358e21-4a24-4877-a703-e4ce7fe1a9df.png)

Seguidamente debes crear el archivo "index.html" con una línea de texto

![image](https://user-images.githubusercontent.com/127350584/227659801-30102395-48ff-40ea-8e12-adcefef97005.png)

## Paso 2: Construir imagen y subirla a DockerHub para que sea pública

Primero nos logueamos con docker login, ingresando nuestro usuario y contraseña creados en el DockerHub:

**`docker login`**

![image](https://user-images.githubusercontent.com/127350584/227659847-0f85b30d-a01f-4da1-acc8-c101608025eb.png)

Luego ejecutamos como root el comando docker build para construir la imagen, en esta caso si utilizamos docker images nos mostrará que se acaba de 
crear una imagen llamada apache, si deseamos borrarla y no esta en uso podemos utilizar el comando docker rmi, si esta en uso debemos borrar los containers asociados a esa imagen:

**`docker build -t apache .`**

![image](https://user-images.githubusercontent.com/127350584/227659918-70cdbe96-ba41-4373-b094-f3a6c6b7a608.png)

Luego tagueamos la imagen local apache con nuestro usuario y el repositorio llamado apache(usuarioDockerHub/apache):

**`docker tag apache usuarioDockerHub/apache`**

![image](https://user-images.githubusercontent.com/127350584/227659969-5aa59a30-fbe1-40e9-8e05-610175be25ea.png)

Ahora subimos la imagen al repositorio

**`docker push usuarioDockerHub/apache`**

![image](https://user-images.githubusercontent.com/127350584/227660018-9f879b4b-1446-4c90-a5e9-a7f9cbee2718.png)

Si deseas puedes usar el script build.sh dandole permisos de ejecución al mismo, ejecutandoló y mandando de parámetro el nombre del usuario del DockerHub(Debes estar en la carpeta del Dockerfile)

![image](https://user-images.githubusercontent.com/127350584/227660086-c044c006-4764-4d7d-acfd-6e846e698c9c.png)

## Paso 3: Utiliza la imagen creada

En dado caso la imagen sea privada debes de logearte con el usuario correspondiente para poder descargarla. Para poder usarla ejecutarás el siguiente comando:

**`docker run -it -d -p 8888:80 --name=apacheNuevousuarioDockerHub/apache`**

![image](https://user-images.githubusercontent.com/127350584/227660200-abf37e93-cc95-4d33-a881-fa4512fa0fef.png)

## Paso 4: Monitoreo

Para monitorear tu container puedes ejecutar el siguiente comando:

**`docker stats apacheNuevo`**

![image](https://user-images.githubusercontent.com/127350584/227660243-c49d9ef2-8b5d-45d3-b66e-5db2c397fdf4.png)

# Taller 4: Uso de Docker Compose

## Paso 1: Descargar Docker Compose e instalarlo

**`apt install Docker-compose`**

![image](https://user-images.githubusercontent.com/127350584/227660534-c2aa3892-dd48-4080-9a28-d09ae61ad17e.png)

Ahora para probar que podemos accederlo ejecutamos:

**`docker-compose –version`**

![image](https://user-images.githubusercontent.com/127350584/227660561-d8a386d2-c984-4b02-aa49-6196444e6b21.png)

## Paso 2: Crear el archivo docker-compose.yml para agrupar microservicios

Puedes crear un archivo llamado docker-compose.yml en tu ruta actual con el siguiente contenido:

![image](https://user-images.githubusercontent.com/127350584/227660599-2e8f4794-a3ff-439d-8d75-fb779ed8cae4.png)

Este archivo crea 2 containers, uno con el servidor web nginx y otro con una base de datos nosql clave valor redis, nginx se expone en el puerto local 8000 redireccionandolo al puerto 80 del container.

## Paso 3: Administrar los microservicios con Docker Compose

Dentro de la carpeta que contiene le archivo docker-compose.yml ejecutamos:

**`docker-compose up -d`**

![image](https://user-images.githubusercontent.com/127350584/227660654-e61f14f9-2b9a-4da8-95a1-49b966277678.png)

Este comando creara estos 2 containers en modo detach es decir en segundo plano, para poder ejecutar otros comandos para verificar si fueron creados exitosamente, para esto ejecuta:

**`docker-compose ps`**

![image](https://user-images.githubusercontent.com/127350584/227660683-99417153-0864-41c4-9d7b-64ad8a193aea.png)

Ahora bien si deseas detener estos containers, debes de ejecutar el siguiente comando:

**`docker-compose stop`**

![image](https://user-images.githubusercontent.com/127350584/227660733-a35fbfad-ed47-4203-a7a3-be9cdc59a6e4.png)

Si deseas detener y borrar todo ejecuta:

**`docker-compose down`**

![image](https://user-images.githubusercontent.com/127350584/227660777-de3d1950-587c-4bad-a65a-66b12efd5c39.png)

