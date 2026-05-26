---
layout: writeup
title: Startup - TryHackMe
excerpt: "Para resolver Startup se realizó un reconocimiento inicial identificando servicios FTP, SSH y HTTP. Durante la enumeración se aprovechó acceso anónimo en FTP para descubrir una posible vía de subida de archivos. Mediante la carga de una reverse shell se obtuvo acceso inicial al sistema. Posteriormente, analizando tráfico capturado en un archivo PCAP se obtuvieron credenciales válidas que permitieron acceso por SSH. Finalmente, se escalaron privilegios hasta root explotando la ejecución de scripts con permisos elevados."
date: 2026-04-12
classes: wide
header:
  teaser: /assets/images/thm-writeup-startup/startup_logo.png
  teaser_home_page: true
  icon: /assets/images/tryhackme.png
categories:
  - TryHackMe
tags:
  - Linux
  - FTP
  - SSH
  - RCE
  - Reverse Shell
  - Wireshark
  - Packet Analysis
---

![Logo Máquina Startup](/assets/images/thm-writeup-startup/startup_logo.png)

Para resolver Startup se realizó un reconocimiento inicial identificando servicios FTP, SSH y HTTP. Durante la enumeración se aprovechó acceso anónimo en FTP para descubrir una posible vía de subida de archivos. Mediante la carga de una reverse shell se obtuvo acceso inicial al sistema. Posteriormente, analizando tráfico capturado en un archivo `PCAP` se obtuvieron credenciales válidas que permitieron acceso por SSH. Finalmente, se escalaron privilegios hasta `root` explotando la ejecución de scripts con permisos elevados.

## Reconocimiento

Primero, realizamos un escaneo con Nmap para descubrir los puertos y servicios que están expuestos en la máquina.

```bash
nmap -p- --open -sVC --min-rate 5000 -n -Pn <IP victima>
```

![Escaneo puertos Nmap](/assets/images/thm-writeup-startup/scanPorts.png)

Como podemos ver, nos ha reportado varios puertos abiertos; el puerto 21 ***FTP***, el puerto 22 ***SSH*** y el puerto 80 servidor ***Apache***.

## Enumeración

Una vez hemos comprobado qué puertos están abiertos y que se está ejecutando en ellos, vamos a indagar más.

Primero, el puerto 21 FTP es un protocolo que permite la transferencia de archivos entre un cliente y un servidor. Como hemos visto en el escaneo, el servicio FTP permite acceso `anonymous`, lo que nos permite enumerar su contenido sin credenciales. 

Al acceder podemos ver dos archivos: `important.jpg` y `notice.txt`, y un directorio llamado `ftp` al que tenemos todos los permisos.

```bash
ftp anonymous@<IP victima>

dir

get important.jpg

get notice.txt
```

![Anonymous FTP](/assets/images/thm-writeup-startup/anonymousFTP.png)

Hemos obtenido tanto una imagen (sin ninguna información) como un archivo llamado `notice.txt`, donde podemos ver una persona enfadada ya que alguien está subiendo memes de Among Us en el servidor FTP.

```bash
cat notice.txt
```

![Archivo Notice](/assets/images/thm-writeup-startup/archivoNotice.png)

Luego, el puerto 22 SSH es un protocolo que nos permite entablar una conexión remota con la máquina víctima proporcionándonos una shell, pero no podemos acceder ya que necesitamos credenciales válidas.

Después, el puerto 80 HTTP está sirviendo un servidor Apache. Si accedemos mediante el navegador a dicho servicio, podemos ver una página que está en mantenimiento.

```
http://<IP victima>/
```

![Acceso servidor Apache](/assets/images/thm-writeup-startup/accesoServidorApache.png)

Para descubrir más sobre el sitio web, vamos a hacer descubrimientos de directorios/archivos en el servidor. Para ello, utilizaremos la herramienta Gobuster que nos reportará que directorios y archivos válidos podemos acceder.

```bash
gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP victima>/ -x txt,php,html -t 100 -r
```

![Gobuster servidor Apache](/assets/images/thm-writeup-startup/gobusterApache.png)

Nos ha reportado varios directorios/archivos, los más destacables son: `index.html` y `/files`.

Este directorio `/files` contiene los archivos/directorio a los que hemos accedido mediante el servicio FTP. Esto puede ser una vía de ataque, ya que podemos tanto subir archivos (directorio `ftp` con todos los permisos) como ejecutarlos en el servidor web.

```
http://<IP victima>/files
```

![Directorio Files servidor Apache](/assets/images/thm-writeup-startup/directorioFiles.png)

## Explotación

Teniendo todos los datos que hemos enumerado en la fase anterior, vamos a intentar acceder por el servidor web.

Primero, creamos el archivo `shell.php` que contendrá una reverse shell hacia nuestra máquina atacante.

```bash
nano shell.php
```

![Crear Archivo Shell](/assets/images/thm-writeup-startup/crearArchivoShell.png)

Luego, subimos el archivo `shell.php` a través del servicio FTP, en el directorio llamado `/ftp`.

```bash
ftp anonymous@<IP victima>

cd ftp

put shell.php
```

![Subir Archivo Shell](/assets/images/thm-writeup-startup/subirArchivoShell.png)

Antes de todo, nos ponemos en escucha en el puerto 4444 con la herramienta `netcat` para recibir dicha reverse shell.

```bash
rlwrap nc -lvnp 4444
```

![Netcat Escuchando](/assets/images/thm-writeup-startup/netcatEscuchando.png)

Accedemos al archivo PHP desde el servidor web. Esto ejecutará dicho archivo y nos entablará la reverse shell de la máquina víctima.

```
http://<IP victima>/files/ftp/shell.php
```

![Ejecutar Archivo Shell](/assets/images/thm-writeup-startup/ejecutarArchivoShell.png)

Como podemos ver, hemos entablado la reverse shell correctamente. Ahora tenemos acceso a la máquina víctima con el usuario `www-data`.

![www-data Shell](/assets/images/thm-writeup-startup/www-dataShell.png)

## Post-explotación

Ahora que tenemos acceso a la máquina víctima, solo debemos de elevar privilegios hacia el usuario `root`. Analizando la máquina, encontramos un archivo llamado `recipes.txt`, en el que encontramos la respuesta a una de las preguntas.

```bash
cat recipe.txt
```

![Archivo Recipe](/assets/images/thm-writeup-startup/archivoRecipe.png)

Investigando un poco más, podemos encontrar un archivo llamado `suspicious.pcapng` en el directorio `/incidents`. Este archivo se puede abrir con la herramienta ***Wireshark*** y en él, podría almacenar paquetes de red que nos permitirían obtener información.

```bash
ls
```

![Archivo Suspicious](/assets/images/thm-writeup-startup/archivoSuspicious.png)

Para ello, vamos a copiar dicho archivo hacia el directorio `/var/www/html/files/ftp`, al que podemos acceder desde el navegador para poder descargarlo y comprobar dichos paquetes de red.

```bash
cp suspicious.pcapng /var/www/html/files/ftp/
```

![Copiar Archivo Suspicious](/assets/images/thm-writeup-startup/copiarArchivoSuspicious.png)

Ahora, accedemos desde el navegador y nos descargamos el archivo `suspicious.pcapng`.

```
http://<IP victima>/files/ftp/
```

![Descargar Archivo Suspicious](/assets/images/thm-writeup-startup/descargarArchivoSuspicious.png)

Abrimos dicho archivo con la herramienta ***Wireshark***.

```bash
sudo wireshark suspicious.pcapng
```

![Abrir Archivo Suspicious](/assets/images/thm-writeup-startup/abrirArchivoSuspicious.png)

Analizando los paquetes de red del archivo, podemos ver que varios paquetes se dirigen hacia el puerto 4444 de una IP externa. Podemos seguir la ruta de dichos paquetes TCP y sus contenidos. En dicho contenido, podemos ver unas credenciales válidas (`lennie:c4ntg3t3n0ughsp1c3`).

![Paquetes Sospechosos](/assets/images/thm-writeup-startup/paquetesSospechosos.png)

Teniendo dichas credenciales, vamos a intentar conectarnos a través del servicio SSH.

```bash
ssh lennie@<IP victima>
```

![Lennie Shell](/assets/images/thm-writeup-startup/lennieShell.png)

Una vez hemos accedido, podemos obtener la flag del usuario (`THM{03ce3d619b80ccbfb3b7fc81e46c0e79}`) del archivo `user.txt`, en el directorio personal.

```bash
cat user.txt
```

![Flag User](/assets/images/thm-writeup-startup/flagUser.png)

Por último, vamos a obtener una shell del usurio `root`. Analizando en detalle la máquina, en el directorio `scripts` se almacenan varios archivos: `planner.sh` y `startup_list.txt`.

```bash
cd scripts

ls
```

![Archivos Directorio Scripts](/assets/images/thm-writeup-startup/archivosDirectorioScripts.png)

El archivo `planner.sh` es un script en bash que ejecuta otro script llamado `print.sh` que se encuentra en el directorio `/etc/`.

```bash
cat planner.sh
```

![Archivo Planner](/assets/images/thm-writeup-startup/archivoPlanner.png)

Comprobamos los permisos del script `print.sh`.

```bash
ls -la /etc/print.sh
```

![Permisos Print](/assets/images/thm-writeup-startup/permisosPrint.png)

Como podemos ver, el propietario del script es nuestro usuario `lennie` con todos los permisos. Vamos a aprovechar dicho script para modificar su contenido e introducir una reverse shell en bash hacia nuestra máquina atacante.

```bash
nano /etc/print.sh
```

![Modificar Print](/assets/images/thm-writeup-startup/modificarPrint.png)

Dicho script se ejecuta automaticamente, asi que mediante la herramienta `netcat`, vamos a ponernos en escucha por el puerto 4444. Solo tenemos que esperar hasta que el script se ejecute y nos entable dicha reverse shell.

```bash
rlwrap nc -lvnp 4444
```

![Netcat Escucha](/assets/images/thm-writeup-startup/netcatEscucha.png)

Como podemos ver, nos ha entablado la reverse shell con el usuario `root`. 

Por último, podemos obtener la flag de root (`THM{f963aaa6a430f210222158ae15c3d76d}`) del archivo `root.txt` en su directorio personal.

```bash
cat /root/root.txt
```

![Flag Root](/assets/images/thm-writeup-startup/flagRoot.png)

## Conclusión

En esta máquina se combinaron varias técnicas de ataque, comenzando por la explotación de un servicio FTP con acceso anónimo que permitió la subida de archivos. Esto derivó en ejecución remota de código a través de un archivo PHP expuesto por el servidor web.

Posteriormente, el análisis de tráfico de red mediante un archivo `PCAP` permitió recuperar credenciales en texto claro, facilitando el acceso mediante SSH a un nuevo usuario.

Finalmente, la escalada de privilegios se logró mediante la manipulación de un script ejecutado con permisos elevados, obteniendo acceso completo como `root`.