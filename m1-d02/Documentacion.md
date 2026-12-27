## Documentation Lab mad1-02-linus-para-administradores-lab
4
# Tarea 1
# Anota en tu documentación, con tus palabras , para que sirven  /etc, /var/log, /var/liby /opt, con un ejemplo de lo que hay en cada una.
En la imagen Tarea1. Reconocer el sistema se puede comprobar todos estos ejercicios 

# /etc:
Es la configuración  y los servicios, en este caso y gracias a la imagen aportada es : Ubuntu que es con que manejamos el sistema version 24.04.5 LTS 

# /var/log:
son los archivos para cambiar de carpeta y me enseña, las carpetas, el rol que tiene cada una de ellas -rw-r--r-- cuantos usuarios que funcion si root (propietario ) o admin (administrador)  la fecha y el tipo.

# df -h
Cuanto espacio tienen ocupado y libre los sistemas de archivo , para cada porción y es aqui donde veremos si la carpeta raiz o madre esta llena pudiendo asi evitar errores por falta de espacio. 

size -> tamaño de volumen,la capacidad total asignada, los temporales por ejemplo tmpfs 451 M,  2,2G,  5,0 G  y 451M
Used -> tamaño usado 1.1M, 2.2G etc.. 
Avail -> el espacio disponible para escribir  449M, 11G etc..
Used % -> pues el € usado en cada archivo.. 
Mounted on -> carpeta raiz, donde esta enganchada el árbol de linux, es decir carpeta madre.

# Tarea 2 · Grupos y usuarios de Nexo, (crear grupos y usuarios de nexo )
En la imagen Tarea2.... se puede obsevar como creo los grupos y usuarios 
ç
Creo tres grupos de etiquetas de permisos (sudo addgroup ) y 3 usuarios (sudo adduser) y luego asocio cada usuario a su grupo (sudo usermod -aG nombregrupo nombreusuario)

 For example:   Lucia esta en admin, (tecnica de sistemas ) en grupo nexo-admin
                Dani esta en dev desarrollador en grupo nexo-dev
                Auditoria es un grupo creado como nexo-lectura para personas externas  solo pueden leer, suele ser para personas externas 
                nexo-admin:x:1001:lucia, IP 1001
                nexo-dev:x:1002:dani, IP 1002
                nexo-lectura:x:1003:auditoria, IP 1003

# Tarea 3 · Carpetas de Nexo con permisos
En la imagen Tarea3.Carpetas nexo con perimiso ,se observa como añado a estas carpetas los permisos que quiero aplicar y como se lo asigno a cada grupo 

Aplico los permisos de cada grupo .

creo una carpetas de verificacion:
              sudo mkdir -p /opt/nexo/scripts /opt/nexo/addons
Verificación: ls -ld /opt/nexo /opt/nexo/scripts /opt/nexo/addons

añado un archivo en cada grupo para verificar que esta bien 
            sudo -u (user) dani touch /opt/nexo/addons/prueba-dani.txt
verificacion ls -l /opt/nexo/addons

# Tarea 4 . sudo limitado para los técnicos
En la imagen Tarea4 se observa como dentro de cada carpeta limito en cada grupo los derechos tecnicos y como se le puede asignar a cada grupo para futuros users

 Primero con gentent group nexo-admin, nexo-dev y nexo-lectura comprobamos que tenemos en estos grupos a los user lucia , dani y auditoria.
 pegamos sudo visudo -f /etc/sudoers.d/nexo-admin

gracias a :
%nexo-admin ALL=(root) /usr/bin/systemctl, /usr/bin/journalctl, /usr/bin/apt

En nano puedo dar a lucia los permisos que necesita que los he metido dento de una carpeta llamadas sudoers.d que esta dentro de nexo-admin y en la que dice los permisos que hace lucia , le he ordenado que todos los que estan dentro de nexo-admin tengan esos permisos de tal forma que si mañana hay otro user de nexo-admin pueda adquirir directamente  todos los permisos iguales a los de Lucia

# Tarea 5 · Paquetes, servicios, registros y hora
En la imagen Tarea5 se observa como he actualizado y descargado los paquetes 

 En esta tarea vamos a actualizar e instalar algunas mejoras para saber servicios , registros y horas. 

 Aunque en mi caso voy haciendo una instanea por tarea , para que en caso de error fatal pueda solucionar el error desde un punto y no estropear todo lo anterior , es si hablaramos en java un checkpoint o savepoint

sudo apt update ->es una actualizacion 
sudo apt install -y htop git curl tree-> instala actualizacion directa con github 
apt show git 2>/dev/null | head -5
systemctl status cron --no-pager-> muestra el estado acual del dominio 
journalctl -u ssh -n 20 --no-pager -> da permisos a los usuarios
sudo timedatectl set-timezone Europe/Madrid -> isntala la actualizacion de hora en tipo europea
timedatectl