---
layout: writeup
title: Year of the Rabbit - TryHackMe
excerpt: "Para resolver Year of the Rabbit se realizó un reconocimiento inicial identificando servicios FTP, SSH y HTTP. Durante la enumeración se descubrieron rutas ocultas, archivos interesantes y credenciales ocultas en imágenes y código Brainfuck. Finalmente, se accedió al sistema mediante SSH y se escalaron privilegios aprovechando permisos sudo sobre vi, obteniendo acceso como root."
date: 2026-04-19
classes: wide
header:
  teaser: /assets/images/thm-writeup-yearOfTheRabbit/yearOfTheRabbit_logo.png
  teaser_home_page: true
  icon: /assets/images/tryhackme.png
categories:
  - TryHackMe
tags:
  - Linux
  - Apache
  - FTP
  - SSH
  - Steganography
  - Sudo
  - Bruteforce
  - Information Disclosure
---

![Logo Máquina Year of the Rabbit](/assets/images/thm-writeup-yearOfTheRabbit/yearOfTheRabbit_logo.png)

Para resolver Year of the Rabbit se realizó un reconocimiento inicial identificando servicios FTP, SSH y HTTP. Durante la enumeración se descubrieron rutas ocultas, archivos interesantes y credenciales ocultas en imágenes y código ***Brainfuck***. Finalmente, se accedió al sistema mediante SSH y se escalaron privilegios aprovechando permisos `sudo` sobre `vi`, obteniendo acceso como `root`.

## Reconocimiento

Primero, realizamos un escaneo con Nmap para descubrir los puertos y servicios que están expuestos en la máquina.

```bash
nmap -p- --open -sVC --min-rate 5000 -n -Pn <IP víctima>
```

![Escaneo puertos Nmap](/assets/images/thm-writeup-yearOfTheRabbit/scanPorts.png)

Como podemos ver, nos ha reportado varios puertos abiertos; el puerto 21 ***FTP***, el puerto 22 ***SSH*** y el puerto 80 servidor ***Apache***.

## Enumeración

Una vez hemos comprobado qué puertos están abiertos y que se está ejecutando en ellos, vamos a indagar más.

Primero, el puerto 21 FTP es un protocolo que permite la transferencia de archivos entre un cliente y un servidor. Como hemos visto en el escaneo, el servicio FTP no permite acceso `anonymous`, así que necesitamos credenciales válidas para acceder. 

Luego, el puerto 22 SSH es un protocolo que nos permite entablar una conexión remota con la máquina víctima proporcionándonos una shell, pero no podemos acceder ya que necesitamos credenciales válidas.

Después, el puerto 80 HTTP está sirviendo un servidor Apache. Si accedemos mediante el navegador a dicho servicio, podemos ver una página por defecto de Apache.

```
http://<IP víctima>/
```

![Acceso servidor Apache](/assets/images/thm-writeup-yearOfTheRabbit/accesoServidorApache.png)

Para descubrir más sobre el sitio web, vamos a hacer descubrimientos de directorios/archivos en el servidor. Para ello, utilizaremos la herramienta Gobuster que nos reportará que directorios y archivos válidos podemos acceder.

```bash
gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP víctima>/ -x txt,php,html -t 100 -r
```

![Gobuster servidor Apache](/assets/images/thm-writeup-yearOfTheRabbit/gobusterApache.png)

Nos ha reportado un directorio accesible: `/assets`. Si accedemos a dicho directorio, podemos ver dos archivos a los que podemos acceder: `RickRolled.mp4` y `style.css`.

```
http://<IP víctima>/assets/
```

![Directorio Assets servidor Apache](/assets/images/thm-writeup-yearOfTheRabbit/directorioAssetsServidorApache.png)

El archivo `RickRolled.mp4` es un vídeo troll (broma) de la canción ***Never gonna give you up***. Luego, está el archivo `style.css`, en el que podemos ver que nos muestra un posible archivo del servidor web (`/sup3r_s3cr3t_fl4g.php`).

```
http://<IP víctima>/assets/style.css
```

![Archivo Style servidor Apache](/assets/images/thm-writeup-yearOfTheRabbit/archivoStyleServidorApache.png)

Si accedemos a dicho archivo `/sup3r_s3cr3t_fl4g.php`, podemos ver que dicha página nos fuerza a que deshabilitemos ***Javascript*** para ver su contenido.

```
http://<IP víctima>/sup3r_s3cr3t_fl4g.php
```

![Archivo SuperSecretFlag servidor Apache](/assets/images/thm-writeup-yearOfTheRabbit/archivoSuperSecretFlagServidorApache.png)

Para deshabilitar ***Javascript***, solo debemos de marcar dicha opción en las herramientas de `DevTools (F12) --> Settings`.

![Deshabilitar Javascript](/assets/images/thm-writeup-yearOfTheRabbit/deshabilitarJavascript.png)

Si volvemos a acceder a dicho archivo con ***Javascript*** deshabilitado, podemos ver que nos muestra el contenido de dicha página correctamente. En ella, nos muestra un video troll como anteriormente.

```
http://<IP víctima>/sup3r_s3cr3t_fl4g.php
```

![Cotenido SuperSecretFlag servidor Apache](/assets/images/thm-writeup-yearOfTheRabbit/contenidoSuperSecretFlagServidorApache.png)

Si analizamos dicha página, vemos que en una de sus peticiones aparece una ruta hacia un directorio oculto (`/WExYY2Cv-qU`).

![Petición SuperSecretFlag servidor Apache](/assets/images/thm-writeup-yearOfTheRabbit/peticionSuperSecretFlagServidorApache.png)

Accedemos al directorio oculto `/WExYY2Cv-qU`. Podemos ver que contiene un archivo llamado `Hot_Babe.png`.

```
http://<IP víctima>/WExYY2Cv-qU
```

![Directorio Oculto servidor Apache](/assets/images/thm-writeup-yearOfTheRabbit/directorioOcultoServidorApache.png)

Se trata de una imágen de una mujer, la guardamos para analizarla más adelante.

```
http://<IP víctima>/WExYY2Cv-qU/Hot_Babe.png
```

![Guardar Imagen servidor Apache](/assets/images/thm-writeup-yearOfTheRabbit/guardarImagenServidorApache.png)

Una vez guardada, vamos a analizar dicha imágen. Con la herramienta `strings` podemos ver que en la imágen se esconde una lista de posibles contraseñas para el usuario `ftpuser` del servicio FTP.

```bash
strings Hot_Babe.png
```

![Strings Imagen](/assets/images/thm-writeup-yearOfTheRabbit/stringsImagen.png)

Nos guardamos dichas contraseñas para más tarde intentar acceder por dicho servicio FTP.

```bash
nano passwords.txt
```

![Diccionario Passwords](/assets/images/thm-writeup-yearOfTheRabbit/diccionarioPasswords.png)

## Explotación

Teniendo todos los datos que hemos enumerado en la fase anterior, vamos a intentar acceder por el servidor FTP.

Utilizamos la herramienta `hydra` para probar todas las contraseñas que hemos obtenido anteriormente para el usuario `ftpuser`. Hemos obtenido credenciales válidas para acceder a dicho servicio.

```bash
hydra -l ftpuser -P passwords.txt ftp://<IP víctima>
```

![Hydra FTP](/assets/images/thm-writeup-yearOfTheRabbit/hydraFTP.png)

Accedemos por el servicio FTP con las credenciales que hemos obtenido (`ftpuser:5iez1wGXKfPKQ`). Accedemos y descargamos dichos archivos que contiene este servidor FTP: `Eli's_Creds.txt`.

```bash
ftp ftpuser@<IP víctima>

dir

get Eli's_Creds.txt
```

![Acceso Descarga FTP](/assets/images/thm-writeup-yearOfTheRabbit/accesoDescargaFTP.png)

Analizamos el contenido de dicho archivo descargado (`Eli's_Creds.txt`). 

```bash
cat Eli's_Creds.txt
```

![Contenido Archivo FTP](/assets/images/thm-writeup-yearOfTheRabbit/contenidoArchivoFTP.png)

Como podemos ver, es una especie de lenguaje de programación al que si investigamos un poco, podemos llegar a la conclusión de que es `Brainfuck`.

![Brainfuck Código](/assets/images/thm-writeup-yearOfTheRabbit/brainfuckCodigo.png)

Para obtener el resultado de dicho código, vamos a utilizar una herramienta web llamada `dcode.fr`. Nos da como resultado unas credenciales que podemos utilizar más tarde en el servicio SSH (`eli:DSpDiM1wAEwid`).

```
https://www.dcode.fr/brainfuck-language
```

![Brainfuck Resuelto](/assets/images/thm-writeup-yearOfTheRabbit/brainfuckResuelto.png)

Si probamos a acceder por el servicio SSH con la credenciales que hemos obtenido (`eli:DSpDiM1wAEwid`), podemos ver que hemos accedido correctamente con dicho usuario. Además, podemos ver un mensaje de `root` para el usuario `Gwendoline`, donde dice que no está contento y que busque un lugar secreto en la máquina.

```bash
ssh eli@<IP víctima>
```

![Eli SSH](/assets/images/thm-writeup-yearOfTheRabbit/eliSSH.png)

## Post-explotación

Ahora que tenemos acceso a la máquina víctima, solo debemos de elevar privilegios hacia el usuario `root`. Analizando un poco más la máquina, podemos encontrar el archivo oculto que nos decía en el mensaje de `root`.

```bash
locate s3cr3t
```

![Locate Secret](/assets/images/thm-writeup-yearOfTheRabbit/locateSecret.png)

El archivo `.th1s_m3ss4ag3_15_f0r_gw3nd0l1n3_0nly!` contiene una posible contraseña para el usuario `Gwendoline`.

```bash
cat /usr/games/s3cr3t/.th1s_m3ss4ag3_15_f0r_gw3nd0l1n3_0nly!
```

![Contenido Secret](/assets/images/thm-writeup-yearOfTheRabbit/contenidoSecret.png)

Si probamos a acceder por el servicio SSH con la credenciales nuevas que hemos obtenido (`gwendoline:MniVCQVhQHUNI`), podemos ver que hemos accedido correctamente con dicho usuario.

```bash
ssh gwendoline@<IP víctima>
```

![Gwendoline SSH](/assets/images/thm-writeup-yearOfTheRabbit/gwendolineSSH.png)

Siendo el usuario `gwendoline`, podemos obtener la flag de usuario (`THM{1107174691af9ff3681d2b5bdb5740b1589bae53}`) del archivo `user.txt` en su directorio personal.

```bash
cat user.txt
```

![Flag Usuario](/assets/images/thm-writeup-yearOfTheRabbit/flagUsuario.png)

Vamos a seguir analizando el usuario `gwendoline` para ver si podemos acceder al usuario `root`. En dicho usuario podemos ver que tenemos permisos de `sudo` para ejecutar `/usr/bin/vi /home/gwendoline/user.txt` con cualquier usuario que no sea `root`.

```bash
sudo -l
```

![Sudo Permisos](/assets/images/thm-writeup-yearOfTheRabbit/sudoPermisos.png)

Investigando, podemos encontrar en la página de ***CTFOBins*** un payload para aprovechar dichos permisos en el binario de `vi`.

```
https://gtfobins.org/
```

![Vi CTFOBins](/assets/images/thm-writeup-yearOfTheRabbit/viCTFOBins.png)

Para escalar dichos privilegios, se aprovecha que el binario `vi` puede ejecutarse con `sudo` sin restricciones adecuadas.

Según GTFOBins, es posible abusar de esta configuración para obtener una shell de root ejecutando `vi` con privilegios elevados.

Una vez abierto el editor, se invoca una shell desde dentro de `vi` para obtener acceso como root.

```bash
sudo -u#-1 /usr/bin/vi /home/gwendoline/user.txt

:!/bin/bash
```

![Vi Payload](/assets/images/thm-writeup-yearOfTheRabbit/viPayload.png)

![Shell Root](/assets/images/thm-writeup-yearOfTheRabbit/shellRoot.png)

Por último, podemos obtener la flag de root (`THM{8d6f163a87a1c80de27a4fd61aef0f3a0ecf9161}`) del archivo `root.txt` en su directorio personal.

```bash
cat /root/root.txt
```

![Flag Root](/assets/images/thm-writeup-yearOfTheRabbit/flagRoot.png)

## Conclusión

En esta máquina se combinan técnicas de enumeración web y análisis de archivos, donde a través de rutas ocultas, inspección de código y esteganografía se obtienen credenciales válidas para acceder al sistema.

Una vez dentro, se encadenan distintos accesos entre usuarios hasta lograr la escalada de privilegios aprovechando permisos `sudo` sobre `vi`, lo que permite ejecutar comandos como `root` y obtener control total de la máquina.