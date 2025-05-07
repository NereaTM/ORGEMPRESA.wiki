# EC2
**Creamos una maquina ubuntu en AWS**
1. Ip publica
2. Security group que permita 8080 (aplicación) y el 22 (ssh)

## INSTANCIA CREADA
![image](https://github.com/user-attachments/assets/aa6264d7-face-4030-871d-92dd4a848176)

# CONEXION A LA EC2
Nos conectamos a linux `ssh -i "claveUbuntu.pem" ubuntu@ec2-{IP VARIABLE}.compute-1.amazonaws.com`

## Instalación de docker en una maquina ubuntu**
1. https://docs.d1.docker.com/engine/install/ubuntu/
1. https://docs.docker.com/engine/install/linux-postinstall/

## Clonamos el repositorio** 
`https://github.com/NereaTM/ORGEMPRESA.git`

#### Lanzamos el contenedor `docker compose -f docker/docker-compose.yaml up -d --build`
#### Copiando la dirección {IPv4 pública}:8080 en el buscador aparecerá la web
![image](https://github.com/user-attachments/assets/20115589-a0c5-432d-a524-45899f85f1eb)

#### Paramos el contenedor `docker compose -f docker/docker-compose.yaml down`

