---
layout: writeup
title: Lian_Yu - TryHackMe
excerpt: "Para resolver Lian_Yu se realizó un reconocimiento inicial identificando servicios FTP, SSH y HTTP. Durante la enumeración se descubrieron rutas ocultas y archivos sensibles que contenían credenciales y pistas mediante esteganografía. Finalmente, se accedió al sistema por SSH y se escalaron privilegios aprovechando permisos sudo sobre pkexec, obteniendo acceso como root."
date: 2026-04-19
classes: wide
header:
  teaser: /assets/images/thm-writeup-lianyu/lianyu_logo.png
  teaser_home_page: true
  icon: /assets/images/tryhackme.png
categories:
  - TryHackMe
tags:
  - Linux
  - FTP
  - Steganography
  - SSH
  - pkexec
  - Information Disclosure
---

![Logo Máquina Lian_Yu](/assets/images/thm-writeup-lianyu/lianyu_logo.png)

Para resolver Lian_Yu se realizó un reconocimiento inicial identificando servicios FTP, SSH y HTTP. Durante la enumeración se descubrieron rutas ocultas y archivos sensibles que contenían credenciales y pistas mediante ***esteganografía***. Finalmente, se accedió al sistema por SSH y se escalaron privilegios aprovechando permisos `sudo` sobre `pkexec`, obteniendo acceso como `root`.

## Reconocimiento

Primero, realizamos un escaneo con Nmap para descubrir los puertos y servicios que están expuestos en la máquina.

```bash
nmap -p- --open -sVC --min-rate 5000 -n -Pn <IP victima>
```

![Escaneo puertos Nmap](/assets/images/thm-writeup-lianyu/scanPorts.png)

Como podemos ver, nos ha reportado varios puertos abiertos; el puerto 21 ***FTP***, el puerto 22 ***SSH***, el puerto 80 servidor ***Apache*** y los puertos 111/48020 ***rpcbind*** (el puerto 111 es el encargado de mapear todos los puertos con servicios RPC).

## Enumeración

Una vez hemos comprobado qué puertos están abiertos y que se está ejecutando en ellos, vamos a indagar más.

Primero, el puerto 21 FTP es un protocolo que permite la transferencia de archivos entre un cliente y un servidor. Como hemos visto en el escaneo, el servicio FTP no permite acceso `anonymous`, así que necesitamos credenciales válidas para acceder. 

Luego, el puerto 22 SSH es un protocolo que nos permite entablar una conexión remota con la máquina víctima proporcionándonos una shell, pero no podemos acceder ya que necesitamos credenciales válidas.

Después, el puerto 80 HTTP está sirviendo un servidor Apache. Si accedemos mediante el navegador a dicho servicio, podemos ver una página ambientada en la serie ***Arrow***.

```
http://<IP victima>/
```

![Acceso servidor Apache](/assets/images/thm-writeup-lianyu/accesoServidorApache.png)

Para descubrir más sobre el sitio web, vamos a hacer descubrimientos de directorios/archivos en el servidor. Para ello, utilizaremos la herramienta Gobuster que nos reportará que directorios y archivos válidos podemos acceder.

```bash
gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP victima>/ -x txt,php,html -t 100 -r
```

![Gobuster servidor Apache](/assets/images/thm-writeup-lianyu/gobusterApache.png)

Nos ha reportado un directorio accesible: `island`. Si accedemos a dicho directorio, podemos ver una página que nos muestra un posible usuario llamado `vigilante` y nos dice que sigamos buscando (que es el camino planeado).

```
http://<IP victima>/island/
```

![Directorio Island servidor Apache](/assets/images/thm-writeup-lianyu/directorioIslandServidorApache.png)

Vamos a seguir descubriendo más sobre el sitio web. Para ello, utilizaremos nuevamente la herramienta Gobuster que nos reportará que directorios y archivos válidos podemos acceder.

```bash
gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP victima>/island -x txt,php,html -t 100 -r
```

![Gobuster Island servidor Apache](/assets/images/thm-writeup-lianyu/gobusterIslandApache.png)

Nos ha reportado un directorio accesible: `2100`. Si accedemos a dicho directorio, podemos ver una página explicando como ***Oliver Queen*** llegó a la isla.

```
http://<IP victima>/island/2100/
```

![Directorio 2100 servidor Apache](/assets/images/thm-writeup-lianyu/directorio2100ServidorApache.png)

En el código fuente de dicha página nos muestra un comentario al que nos dice que podemos acceder a un archivo con extensión `.ticket`. 

![Código Fuente 2100 servidor Apache](/assets/images/thm-writeup-lianyu/codigoFuente2100ServidorApache.png)

Para ello, vamos a utilizar la herramienta llamada `Wfuzz` para descubrir el archivo con dicha extensión.

```bash
sudo wfuzz -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP victima>/island/2100/FUZZ.ticket --hc 404
```

![Wfuzz Directorio 2100 servidor Apache](/assets/images/thm-writeup-lianyu/wfuzzDirectorio2100.png)

Nos ha reportado un archivo accesible: `green_arrow.ticket`. Si accedemos a dicho archivo, este contiene una cadena hasheada a la que más tarde descifraremos.


```
http://<IP victima>/island/2100/green_arrow.ticket
```

![Archivo green_arrow servidor Apache](/assets/images/thm-writeup-lianyu/directorioGreenArrowServidorApache.png)

Vamos a intentar descifrarlo con la herramienta web llamada `CyberChef`. Intentando con diferentes tipos de algoritmos, podemos ver que esta cadena está codificada en `base58` y nos muestra una posible contraseña (`!#th3h00d`).

```
https://gchq.github.io/CyberChef/
```

![CyberChef Hash](/assets/images/thm-writeup-lianyu/cyberchefHash.png)

## Explotación

Teniendo todos los datos que hemos enumerado en la fase anterior, vamos a intentar acceder por el servidor FTP.

Accedemos por el servicio FTP con las posibles credenciales que hemos obtenido anteriormente (`vigilante:!#th3h00d`). Hemos accedido correctamente y nos descargamos dichos archivos que contiene este servidor FTP: `Leave_me_alone.png`, `Queen's_Gambit.png` y `aa.jpg`.

```bash
ftp vigilante@<IP victima>

dir

get Leave_me_alone.png

get Queen's_Gambit.png

get aa.jpg
```

![Acceso Descarga FTP](/assets/images/thm-writeup-lianyu/accesoDescargaFTP.png)

Además, como podemos ver tenemos permisos para ir al directorio padre de dicha carpeta (o a cualquier directorio del sistema), en el que podemos ver un directorio personal del usuario `slade`.

```bash
ls -la

cd ..

ls
```

![Directorio Slade FTP](/assets/images/thm-writeup-lianyu/directorioSladeFTP.png)

Luego, vamos a analizar las imágenes por si están utilizando técnicas de esteganografía (ocultar información dentro de archivos).

Analizando la imágen `Leave_me_alone.png`, nos aparece que está corrupta y que no se puede mostrar esta ***Image Magick***.

![Imagen Magick Corrupta](/assets/images/thm-writeup-lianyu/imagenMagickCorrupta.png)

Vamos a intentar restaurarla con la herramienta `hexeditor`. 

```bash
hexeditor Leave_me_alone.png
```

![Hexeditor Imagen Magick](/assets/images/thm-writeup-lianyu/hexeditorImagenMagick.png)

Si la abrimos con dicha herramienta, nos dice que es un archivo `XEo`, es decir, está corrupta la cabecera de `PNG`. Para ello, vamos a modificar los primeros números hexadecimales para definir que es una imagen PNG. La cabecera PNG Magic son las siguientes: `89 50 4E 47 0D 0A 1A 0A`.

![Modificación Cabecera Magick](/assets/images/thm-writeup-lianyu/modificacionCabeceraMagick.png)

Una vez modificado, guardamos dichos cambios y mostramos la imágen. Dicha imágen nos dice una posible contraseña (`password`).

![Imagen Magick Restaurada](/assets/images/thm-writeup-lianyu/imagenMagickRestaurada.png)

Analizando las otras imágenes, podemos encontrar que en el archivo `aa.jpg` se puede utilizar dicha contraseña (`password`) para obtener los archivos ocultos dentro.

```bash
steghide extract -sf aa.jpg
```

![Steghide Archivo AA](/assets/images/thm-writeup-lianyu/steghideArchivoAA.png)

Como podemos ver, nos ha reportado un archivo comprimido llamado `ss.zip`. Si lo descomprimimos nos proporciona dos archivos: `passwd.txt` y `shado`.

```bash
unzip ss.zip
```

![Descomprimir Archivo SS](/assets/images/thm-writeup-lianyu/descomprimirArchivoSS.png)

El archivo `passwd.txt` contiene una nota que nos dice que tenemos un visado para ir a la isla.

```bash
cat passwd.txt
```

![Archivo Passwd](/assets/images/thm-writeup-lianyu/archivoPasswd.png)

El archivo `shado` contiene una posible contraseña que podemos utilizar (`M3tahuman`).

```bash
cat shado
```

![Archivo Shado](/assets/images/thm-writeup-lianyu/archivoShado.png)

Si probamos a acceder por el servicio SSH con la credenciales que hemos obtenido (`slade:M3tahuman`), podemos ver que hemos accedido correctamente con dicho usuario.

```bash
ssh slade@<IP victima>
```

![SSH Slade](/assets/images/thm-writeup-lianyu/sshSlade.png)

Por último, podemos obtener la flag del usuario (`THM{P30P7E_K33P_53CRET5__C0MPUT3R5_D0N'T}`) que se encuentra en su directorio personal.

```bash
cat user.txt
```

![Flag User](/assets/images/thm-writeup-lianyu/flagUser.png)

## Post-explotación

Ahora que tenemos acceso a la máquina víctima, solo debemos de elevar privilegios hacia el usuario `root`. Analizando un poco más la máquina, podemos ver que tenemos permisos de `sudo` para ejecutar `/usr/bin/pkexec` con el usuario `root`.

```bash
sudo -l
```

![Sudo Permisos](/assets/images/thm-writeup-lianyu/sudoPermisos.png)

Investigando, podemos encontrar en la página de ***CTFOBins*** un payload para aprovechar dichos permisos en el binario de `pkexec`.

```
https://gtfobins.org/
```

![Pkexec CTFOBins](/assets/images/thm-writeup-lianyu/pkexecCTFOBins.png)

Para obtener una shell de `root` mediante dicha vulnerabilidad, solo debemos de ejecutar dicho payload y nos proporcionará dicha shell.

```bash
sudo pkexec /bin/bash
```

![Shell Root](/assets/images/thm-writeup-lianyu/shellRoot.png)

Por último, podemos obtener la flag de root (`THM{MY_W0RD_I5_MY_B0ND_IF_I_ACC3PT_YOUR_CONTRACT_THEN_IT_WILL_BE_COMPL3TED_OR_I'LL_BE_D34D}`) del archivo `root.txt` en su directorio personal.

```bash
cat /root/root.txt
```

![Flag Root](/assets/images/thm-writeup-lianyu/flagRoot.png)

## Conclusión

En esta máquina se combinan técnicas de enumeración web y análisis de archivos, donde a través de rutas ocultas y esteganografía se obtienen credenciales válidas para acceder al sistema.

Una vez dentro, la escalada de privilegios se consigue aprovechando permisos `sudo` sobre `pkexec`, lo que permite ejecutar comandos como `root` y obtener control total de la máquina.