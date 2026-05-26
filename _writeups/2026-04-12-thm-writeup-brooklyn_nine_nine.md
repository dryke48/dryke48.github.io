---
layout: writeup
title: Brooklyn Nine Nine - TryHackMe
excerpt: "Para resolver Brooklyn Nine Nine se realizó un reconocimiento inicial identificando servicios FTP, SSH y HTTP. Durante la enumeración se accedió al FTP de forma anónima, donde se obtuvo un usuario válido con contraseña débil. Mediante fuerza bruta sobre SSH se lograron credenciales de acceso. Finalmente, se escalaron privilegios aprovechando permisos sudo sobre el binario less para obtener acceso como root."
date: 2026-04-12
classes: wide
header:
  teaser: /assets/images/thm-brooklyn_nine_nine/brooklyn-nine-nine_logo.png
  teaser_home_page: true
  icon: /assets/images/tryhackme.png
categories:
  - TryHackMe
tags:
  - Linux
  - FTP
  - Anonymous Login
  - Bruteforce
  - SSH
  - Sudo
---

![Logo Máquina Brooklyn Nine Nine](/assets/images/thm-brooklyn_nine_nine/brooklyn-nine-nine_logo.png)

Para resolver Brooklyn Nine Nine se realizó un reconocimiento inicial identificando servicios FTP, SSH y HTTP. Durante la enumeración se accedió al FTP de forma anónima, donde se obtuvo un usuario válido con contraseña débil. Mediante fuerza bruta sobre SSH se lograron credenciales de acceso. Finalmente, se escalaron privilegios aprovechando permisos `sudo` sobre el binario `less` para obtener acceso como `root`.

## Reconocimiento

Primero, realizamos un escaneo con Nmap para descubrir los puertos y servicios que están expuestos en la máquina.

```bash
nmap -p- --open -sVC --min-rate 5000 -n -Pn <IP victima>
```

![Escaneo puertos Nmap](/assets/images/thm-brooklyn_nine_nine/scanPorts.png)

Como podemos ver, nos ha reportado varios puertos abiertos; el puerto 21 ***FTP***, el puerto 22 ***SSH*** y el puerto 80 servidor ***Apache***.

## Enumeración

Una vez hemos comprobado qué puertos están abiertos y que se está ejecutando en ellos, vamos a indagar más. 

Primero, el puerto 21 FTP es un protocolo que permite la transferencia de archivos entre un cliente y un servidor. Como hemos visto en el escaneo, el servicio FTP permite acceso `anonymous`, lo que nos permite enumerar su contenido sin credenciales. Al acceder podemos ver un archivo llamado `note_to_jake.txt`.

```bash
ftp anonymous@<IP victima>

dir

get note_to_jake.txt
```

![Anonymous FTP](/assets/images/thm-brooklyn_nine_nine/anonymousFTP.png)

Si vemos el contenido del archivo llamado `note_to_jake.txt`, podemos ver que está dando a entender de que el usuario `jake` tiene la contraseña débil.

```bash
cat note_to_jake.txt
```

![Archivo Note](/assets/images/thm-brooklyn_nine_nine/archivoNote.png)

Luego, el puerto 22 SSH es un protocolo que nos permite entablar una conexión remota con la máquina víctima proporcionándonos una shell, pero no podemos acceder ya que necesitamos credenciales válidas.

Después, el puerto 80 HTTP está sirviendo un servidor Apache. Si accedemos mediante el navegador a dicho servicio, podemos ver que solo hay una página que contiene una imágen de ***Brooklyn Nine-Nine***.

```
http://<IP victima>/
```

![Acceso servidor Apache](/assets/images/thm-brooklyn_nine_nine/accesoServidorApache.png)

Para descubrir más sobre el sitio web, vamos a hacer descubrimientos de directorios/archivos en el servidor. Para ello, utilizaremos la herramienta Gobuster que nos reportará que directorios válidos podemos acceder.

```bash
gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP victima>/ -x txt,php,html -t 100 -r
```

![Gobuster servidor Apache](/assets/images/thm-brooklyn_nine_nine/gobusterApache.png)

Nos ha reportado solo el archivo `index.html`, es decir, este sitio web parece que no contiene nada más.

## Explotación

Teniendo todos los datos que hemos enumerado en la fase anterior, vamos a intentar acceder por el servicio SSH. Utilizamos la herramienta Hydra para realizar un ataque por diccionario con el usuario `jake` que hemos recogido y las contraseñas comunes almacenadas en el diccionario llamado `rockyou.txt`.

Primero, ejecutamos la herramienta Hydra con el usuario y el diccionario hacia el servicio SSH.

```bash
hydra -l jake -P /usr/share/wordlists/rockyou.txt ssh://<IP victima>
```

![Hydra Credenciales](/assets/images/thm-brooklyn_nine_nine/hydraCredenciales.png)

La herramienta nos ha reportado unas credenciales válidas para el servicio SSH (`jake:987654321`). Con esto ya tenemos acceso a la máquina víctima con el usuario `jake`.

```bash
ssh jake@<IP victima>
```

![Acceso SSH](/assets/images/thm-brooklyn_nine_nine/accesoSSH.png)

Por último, podemos obtener la flag del usuario (`ee11cbb19052e40b07aac0ca060c23ee`) del archivo `user.txt`, en el directorio personal del usuario `holt`.

```bash
cat /home/holt/user.txt
```

![Flag User](/assets/images/thm-brooklyn_nine_nine/flagUser.png)

## Post-explotación

Ahora que tenemos acceso a la máquina víctima, solo debemos de elevar privilegios hacia el usuario `root`. Analizando un poco más la máquina, podemos ver que tenemos permisos de `sudo` para ejecutar `/usr/bin/less` con el usuario `root`.

```bash
sudo -l
```

![Sudo Permisos](/assets/images/thm-brooklyn_nine_nine/sudoPermisos.png)

Investigando, podemos encontrar en la página de ***CTFOBins*** un payload para aprovechar dichos permisos en el binario de `less`.

```
https://gtfobins.org/
```

![Less CTFOBins](/assets/images/thm-brooklyn_nine_nine/lessCTFOBins.png)

Para obtener una shell de `root` mediante dicha vulnerabilidad, solo debemos de ejecutar dicho payload y nos proporcionará dicha shell.

```bash
sudo less /etc/passwd

!/bin/bash
```

![Shell Root 1](/assets/images/thm-brooklyn_nine_nine/shellRoot1.png)

![Shell Root 2](/assets/images/thm-brooklyn_nine_nine/shellRoot2.png)

Por último, podemos obtener la flag de root (`63a9f0ea7bb98050796b649e85481845`) del archivo `root.txt` en su directorio personal.

```bash
cat /root/root.txt
```

![Flag Root](/assets/images/thm-brooklyn_nine_nine/flagRoot.png)

## Conclusión

En esta máquina se identificaron varios servicios expuestos, destacando FTP, SSH y un servidor web. Durante la enumeración se aprovechó el acceso anónimo al servicio FTP, lo que permitió obtener un usuario con contraseña débil.

Mediante un ataque de fuerza bruta sobre SSH se lograron credenciales válidas, obteniendo acceso al sistema. Finalmente, se identificaron permisos `sudo` sobre el binario `less`, lo que permitió escalar privilegios a `root` utilizando técnicas conocidas.