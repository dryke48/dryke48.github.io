---
layout: writeup
title: LazyAdmin - TryHackMe
excerpt: "Para resolver LazyAdmin se realizó un reconocimiento inicial identificando servicios SSH y HTTP. Durante la enumeración se descubrió un backup accesible del CMS SweetRice que contenía credenciales hasheadas, las cuales fueron crackeadas para obtener acceso al panel administrativo. Finalmente, se explotó una vulnerabilidad de subida de archivos para obtener una reverse shell y se escalaron privilegios mediante un script ejecutado con sudo."
date: 2026-04-17
classes: wide
header:
  teaser: /assets/images/thm-writeup-lazyadmin/lazyadmin_logo.png
  teaser_home_page: true
  icon: /assets/images/tryhackme.png
categories:
  - TryHackMe
tags:
  - Linux
  - CMS
  - SweetRice
  - Information Disclosure
  - Password Cracking
  - File Upload
  - RCE
  - Reverse Shell
  - Sudo
---

![Logo Máquina LazyAdmin](/assets/images/thm-writeup-lazyadmin/lazyadmin_logo.png)

Para resolver LazyAdmin se realizó un reconocimiento inicial identificando servicios SSH y HTTP. Durante la enumeración se descubrió un backup accesible del CMS ***SweetRice*** que contenía credenciales hasheadas, las cuales fueron crackeadas para obtener acceso al panel administrativo. Finalmente, se explotó una vulnerabilidad de subida de archivos para obtener una reverse shell y se escalaron privilegios mediante un script ejecutado con `sudo`.

## Reconocimiento

Primero, realizamos un escaneo con Nmap para descubrir los puertos y servicios que están expuestos en la máquina.

```bash
nmap -p- --open -sVC --min-rate 5000 -n -Pn <IP victima>
```

![Escaneo puertos Nmap](/assets/images/thm-writeup-lazyadmin/scanPorts.png)

Como podemos ver, nos ha reportado varios puertos abiertos: el puerto 22 ***SSH*** y el puerto 80 servidor ***Apache***.

## Enumeración

Una vez hemos comprobado qué puertos están abiertos y que se está ejecutando en ellos, vamos a indagar más.

Primero, el puerto 22 SSH es un protocolo que nos permite entablar una conexión remota con la máquina víctima proporcionándonos una shell, pero no podemos acceder ya que necesitamos credenciales válidas.

Después, está el puerto 80 servidor Apache al que accederemos mediante el navegador. Nos muestra una página por defecto de Apache.

```
http://<IP victima>/
```

![Acceso servidor Apache](/assets/images/thm-writeup-lazyadmin/accesoServerApache.png)

Para analizar más en detalle, vamos a hacer descubrimientos de directorios en el servidor. Para ello, utilizaremos la herramienta Gobuster que nos reportará que directorios válidos podemos acceder.

```bash
gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP victima>/ -t 100
```

![Enumerar Gobuster servidor Apache](/assets/images/thm-writeup-lazyadmin/gobusterServerApache.png)

Nos ha reportado un directorio accesible: `/content`. Al acceder al directorio , podemos ver un página que nos muestra que en dicho sitio web se ha instalado un CMS llamado ***SweetRice***.

```
http://<IP victima>/content/
```

![Directorio Content Apache](/assets/images/thm-writeup-lazyadmin/directorioContentApache.png)

Investigando, encontramos una ruta en la que podemos obtener información sobre la base de datos del CMS (`http://<IP victima>/inc/mysql_backup`).

```bash
searchsploit SweetRice

cat /usr/share/exploitdb/exploits/php/webapps/40718.txt
```

![Searchsploit SweetRice](/assets/images/thm-writeup-lazyadmin/searchsploitSweetRice.png)

Si accedemos a dicha ruta, podemos ver un archivo llamado `mysql_bakup_20191129023059-1.5.1.sql`. Nos lo descargamos para más tarde analizarlo.

```
http://<IP victima>/content/inc/mysql_backup/
```

![Directorio MySQL Apache](/assets/images/thm-writeup-lazyadmin/directorioMySQLApache.png)

El archivo `mysql_bakup_20191129023059-1.5.1.sql` parece ser la base de datos donde se almacena la información del CMS ***SweetRice***. Si lo analizamos, podemos ver unas posibles credenciales, pero la contraseña está hasheada (`manager:42f749ade7f9e195bf475f37a44cafcb`).

```bash
cat mysql_bakup_20191129023059-1.5.1.sql
```

![Archivo Backup MySQL](/assets/images/thm-writeup-lazyadmin/archivoBackupMySQL.png)

## Explotación

Teniendo todos los datos que hemos enumerado en la fase anterior, vamos a intentar acceder al panel administrativo del CMS.

Una vez hemos obtenido el hash de las credenciales de la base de datos del CMS (`42f749ade7f9e195bf475f37a44cafcb`), vamos a intentar crackearlo mediante un servicio de cracking online llamado `crackstation.net`.

```
https://crackstation.net/
```

![Crackear Hash](/assets/images/thm-writeup-lazyadmin/crackearHash.png)

Como podemos ver, hemos obtenido la contraseña en texto plano. Con ella podemos acceder al CMS ***SweetRice*** proporcionando dicha contraseña (`manager:Password123`) en la ruta del panel de login.

```
http://<IP victima>/content/as/
```

![Login SweetRice](/assets/images/thm-writeup-lazyadmin/loginSweetRice.png)

Una vez hemos accedido, vamos a buscar información sobre este CMS ***SweetRice 1.5.1*** para ver si existe alguna vulnerabilidad. Investigando un poco, podemos ver que existe una vulnerabilidad RCE en dicho apartado `Ads` ya que permite la subida de archivos sin una correcta validación, lo que posibilita la ejecución de código remoto (RCE).

```
https://www.exploit-db.com/exploits/40716
```

![ExploitDB SweetRice](/assets/images/thm-writeup-lazyadmin/exploitDBSweetRice.png)

Ahora que sabemos como acceder, vamos a generar un payload en PHP que nos proporcione una reverse shell hacia nuestra máquina atacante en el apartado `Ads`.

```
http://<IP victima>/content/as/?type=ad
```

![Payload PHP SweetRice](/assets/images/thm-writeup-lazyadmin/payloadPHPSweetRice.png)

![Payload Subido SweetRice](/assets/images/thm-writeup-lazyadmin/payloadSubidoSweetRice.png)

Una vez subido dicho archivo, debemos de ponernos en escucha por el puerto 4444 con la herramienta `netcat`.

```bash
rlwrap nc -lvnp 4444
```

![Netcat Escucha](/assets/images/thm-writeup-lazyadmin/netcatEscucha.png)

Si accedemos a dicho archivo subido en la ruta especificada, podemos entablarnos la reverse shell desde la máquina víctima hacia nuestra máquina atacante.

```
http://<IP victima>/content/inc/ads/shell.php
```

![Ejecutar Shell](/assets/images/thm-writeup-lazyadmin/ejecutarShell.png)

![Shell www-data](/assets/images/thm-writeup-lazyadmin/shellwww-data.png)

Por último, podemos obtener la flag del usuario (`THM{63e5bce9271952aad1113b6f1ac28a07}`) que se encuentra en el directorio personal del usuario `itguy`.

```bash
cat /home/itguy/user.txt
```

![Flag User](/assets/images/thm-writeup-lazyadmin/flagUser.png)

## Post-explotación

Ahora que tenemos acceso a la máquina víctima, solo debemos de elevar privilegios hacia el usuario `root`. Analizando un poco más la máquina, podemos ver que tenemos permisos de `sudo` para ejecutar `/usr/bin/perl /home/itguy/backup.pl` con el usuario `root`.

```bash
sudo -l
```

![Sudo Permisos](/assets/images/thm-writeup-lazyadmin/sudoPermisos.png)

Si analizamos el archivo `backup.pl`, podemos ver que ejecuta un script en bash (`/etc/copy.sh`).

```bash
cat /home/itguy/backup.pl
```

![Archivo Perl Backup](/assets/images/thm-writeup-lazyadmin/archivoPerlBackup.png)

Podemos ver que en el script `copy.sh` nuestro usuario tiene permisos completos, así que podemos modificar el archivo para que ejecute una shell con permisos `root`.

```bash
ls -l /etc/copy.sh
```

![Script Copy](/assets/images/thm-writeup-lazyadmin/scriptCopy.png)

Modificamos dicho script para que nos ejecute dicha shell.

```bash
nano /etc/copy.sh
```

![Modificación Script Copy](/assets/images/thm-writeup-lazyadmin/modificacionScriptCopy.png)

Una vez modificado dicho archivo, debemos de ejecutar dicho script y nos proporcionará dicha shell con permisos `root`.

```bash
sudo /usr/bin/perl /home/itguy/backup.pl

script /dev/null -c bash
```

![Shell Root](/assets/images/thm-writeup-lazyadmin/shellRoot.png)

Por último, podemos obtener la flag de root (`THM{6637f41d0177b6f37cb20d775124699f}`) del archivo `root.txt` en su directorio personal.

```bash
cat /root/root.txt
```

![Flag Root](/assets/images/thm-writeup-lazyadmin/flagRoot.png)

## Conclusión

En esta máquina se observa una mala configuración en un CMS que expone información sensible, como un backup de la base de datos accesible públicamente. A partir de este, se obtienen credenciales que pueden ser crackeadas para acceder al panel administrativo.

Posteriormente, se explota una vulnerabilidad de subida de archivos que permite la ejecución de código remoto, obteniendo una shell en el sistema. Finalmente, la escalada de privilegios se consigue mediante un script ejecutado con permisos `sudo` que invoca otro script modificable, permitiendo la ejecución de comandos como `root`.