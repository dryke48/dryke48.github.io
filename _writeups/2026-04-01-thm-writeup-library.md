---
layout: writeup
title: Library - TryHackMe
excerpt: "Para resolver Library realizamos un reconocimiento inicial identificando servicios SSH y HTTP. A través de la enumeración web se obtuvo una pista que permitió realizar un ataque de fuerza bruta contra SSH, consiguiendo credenciales válidas. Finalmente, se escalaron privilegios mediante la ejecución de un script Python con permisos sudo."
date: 2026-04-01
classes: wide
header:
  teaser: /assets/images/thm-writeup-library/library_logo.png
  teaser_home_page: true
  icon: /assets/images/tryhackme.png
categories:
  - TryHackMe
tags:
  - Linux
  - Apache
  - SSH
  - Bruteforce
  - Sudo
---

![Logo Máquina Library](/assets/images/thm-writeup-library/library_logo.png)

Para resolver Library realizamos un reconocimiento inicial identificando servicios SSH y HTTP. A través de la enumeración web se obtuvo una pista que permitió realizar un ataque por diccionario contra SSH, consiguiendo credenciales válidas. Finalmente, se escalaron privilegios mediante la ejecución de un script Python con permisos `sudo`.

## Reconocimiento

Primero, realizamos un escaneo con Nmap para descubrir los puertos y servicios que están expuestos en la máquina.

```bash
nmap -p- --open -sVC --min-rate 5000 -n -Pn <IP victima>
```

![Escaneo puertos Nmap](/assets/images/thm-writeup-library/scanPorts.png)

Como podemos ver, nos ha reportado dos puertos abiertos; el puerto 22 SSH y el puerto 80 HTTP Apache.

## Enumeración

Una vez hemos comprobado qué puertos están abiertos y que se está ejecutando en ellos, vamos a indagar más. 

Primero, el puerto 22 SSH es un protocolo que nos permite entablar una conexión remota con la máquina víctima proporcionándonos una shell, pero no podemos acceder ya que necesitamos credenciales válidas.

Luego, el puerto 80 HTTP está sirviendo un servidor Apache. Si accedemos mediante el navegador a dicho servicio, podemos ver un blog llamado ***boot2root machine***. 

```
http://<IP victima>/
```

![Acceso servidor Apache](/assets/images/thm-writeup-library/accesoServidorApache.png)

Este blog se encuentra en desarrollo, pero si investigamos un poco, podemos ver diferentes nombres de usuarios posibles; `root`, `www-data`, `Anonymous` o el propietario del post llamado `meliodas`.

![Usuarios Blog 1](/assets/images/thm-writeup-library/usuariosBlog1.png)

![Usuarios Blog 2](/assets/images/thm-writeup-library/usuariosBlog2.png)

Si enumeramos los diferentes directorios y archivos de este servidor Apache, solo podemos destacar que el archivo `/robots.txt` nos da una pista sobre qué debemos usar para explotar esta máquina. Su contenido nos dice ***rockyou***, por uno de los diccionarios más grandes de contraseñas conocidas.

```
http://<IP victima>/robots.txt
```

![Archivo Robots Apache](/assets/images/thm-writeup-library/robotsApache.png)

## Explotación

Teniendo todos los datos que hemos enumerado en la fase anterior, vamos a intentar acceder por el servicio SSH. Utilizamos la herramienta Hydra para realizar un ataque por diccionario con los usuarios que hemos recogido y las contraseñas comunes almacenadas en el diccionario llamado `rockyou.txt`.

Primero, creamos el archivo `users.txt` con los usuarios identificados; `root`, `www-data`, `Anonymous`, `meliodas`.

```bash
nano users.txt
```

![Diccionario Users](/assets/images/thm-writeup-library/diccionarioUsers.png)

Luego, ejecutamos la herramienta Hydra con los diferentes diccionarios hacia el servicio SSH.

```bash
hydra -L users.txt -P /usr/share/wordlists/rockyou.txt ssh://<IP victima>
```

![Hydra Credenciales](/assets/images/thm-writeup-library/hydraCredenciales.png)

La herramienta nos ha reportado unas credenciales válidas para el servicio SSH (`meliodas:iloveyou1`). Con esto ya tenemos acceso a la máquina víctima sin permisos de administrador con el usuario `meliodas`.

```bash
ssh meliodas@<IP victima>
```

![Acceso SSH](/assets/images/thm-writeup-library/accesoSSH.png)

Por último, podemos obtener la flag del usuario (`6d488cbb3f111d135722c33cb635f4ec`) del archivo `user.txt` en su directorio personal.

```bash
cat user.txt
```

![Flag User](/assets/images/thm-writeup-library/flagUser.png)

## Post-explotación

Ahora que tenemos acceso a la máquina víctima, solo debemos de elevar privilegios hacia el usuario `root`. Analizando un poco más la máquina, podemos ver que tenemos permisos de `sudo` si ejecutamos con `python` el archivo `bak.py`.

```bash
sudo -l
```

![Sudo Permisos](/assets/images/thm-writeup-library/sudoPermisos.png)

Si comprobamos los permisos que tenemos en el archivo `bak.py`, podemos ver que no tenemos permisos de escritura.

```bash
ls -l
```

![Permisos Bak](/assets/images/thm-writeup-library/permisosBak.png)

Pero si tenemos permisos para eliminarlo ya que el directorio padre somos propietarios, es decir, vamos a borrar el archivo `bak.py` y lo volvemos a crear para poder lanzar una shell desde python.

```bash
rm bak.py
```

![Eliminar Bak](/assets/images/thm-writeup-library/eliminarBak.png)

Para poder lanzar una shell desde python, el contenido seria el siguiente:

```python
import pty

pty.spawn("bash")
```

![Contenido Bak](/assets/images/thm-writeup-library/contenidoBak.png)

Por último, ejecutamos el archivo python con permisos de `sudo`. Esto nos permite lanzar una shell con el usuario que estamos ejecutando, es decir, al ejecutarlo con `sudo` lo estamos ejecutando con el usuario `root`.

```bash
sudo python3 /home/meliodas/bak.py

whoami
```

![Ejecución Shell Root](/assets/images/thm-writeup-library/ejecucionShellRoot.png)

Por último, podemos obtener la flag de root (`e8c8c6c256c35515d1d344ee0488c617`) del archivo `root.txt` en su directorio personal.

```bash
cat /root/root.txt
```

![Flag Root](/assets/images/thm-writeup-library/flagRoot.png)

## Conclusión

En esta máquina se identificaron servicios expuestos como SSH y HTTP. Durante la enumeración web, el archivo `robots.txt` proporcionó una pista clave que permitió realizar un ataque de fuerza bruta contra el servicio SSH, obteniendo credenciales válidas. Una vez dentro del sistema, se detectó una mala configuración en los permisos `sudo` que permitía ejecutar un script en Python. Aprovechando esta configuración, se logró escalar privilegios hasta `root`, comprometiendo completamente la máquina.