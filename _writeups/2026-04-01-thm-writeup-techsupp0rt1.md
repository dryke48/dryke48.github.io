---
layout: writeup
title: "Tech_Supp0rt: 1 - TryHackMe"
excerpt: "Para resolver Tech_Supp0rt: 1 realizamos un reconocimiento inicial identificando servicios SMB, HTTP y SSH. Tras enumerar SMB, se obtuvieron credenciales cifradas que fueron descifradas. Posteriormente, se identificó un CMS Subrion vulnerable a RCE, permitiendo obtener acceso al sistema. Finalmente, se escalaron privilegios hasta root aprovechando permisos sudo sobre el binario iconv."
date: 2026-04-01
classes: wide
header:
  teaser: /assets/images/thm-writeup-techsupp0rt1/techsupp0rt1_logo.png
  teaser_home_page: true
  icon: /assets/images/tryhackme.png
categories:
  - TryHackMe
tags:
  - Linux
  - Subrion
  - RCE
  - SMB
  - WebShell
  - Credential Reuse
---

![Logo Máquina Tech_Supp0rt: 1](/assets/images/thm-writeup-techsupp0rt1/techsupp0rt1_logo.png)

Para resolver ***Tech_Supp0rt: 1*** realizamos un reconocimiento inicial identificando servicios ***SMB, HTTP y SSH***. Tras enumerar SMB, se obtuvieron credenciales cifradas que fueron descifradas. Posteriormente, se identificó un ***CMS Subrion*** vulnerable a RCE, permitiendo obtener acceso al sistema. Finalmente, se escalaron privilegios hasta `root` aprovechando permisos sudo sobre el binario `iconv`.

## Reconocimiento

Primero, realizamos un escaneo con Nmap para descubrir los puertos y servicios que están expuestos en la máquina.

```bash
nmap -p- --open -sVC --min-rate 5000 -n -Pn <IP victima>
```

![Escaneo puertos Nmap](/assets/images/thm-writeup-techsupp0rt1/scanPorts.png)

Como podemos ver, nos ha reportado varios puertos abiertos; el puerto 22 SSH, el puerto 80 HTTP y los puertos 139/445 de SMB (nos permiten compartir archivos por red).

## Enumeración

Una vez hemos comprobado qué puertos están abiertos y que se está ejecutando en ellos, vamos a indagar más.

Primero, el puerto 22 SSH es un protocolo que nos permite entablar una conexión remota con la máquina víctima proporcionándonos una shell, pero no podemos acceder ya que necesitamos credenciales válidas.

Segundo, los puertos 139 / 445 de SMB nos permite acceder a archivos que ha compartido por red la máquina víctima. Si accedemos a dichos recursos sin credenciales, podemos encontrar una carpeta llamada `websvr`.

```bash
smbclient -L //<IP victima>/ -N
```

![SMB Recursos](/assets/images/thm-writeup-techsupp0rt1/smbRecursos.png)

Si accedemos a dicha carpeta compartida, podemos ver un archivo llamado `enter.txt`. Nos lo podemos descargar para más tarde mirar su contenido. 

```bash
smbclient //<IP victima>/websvr -N

ls

get enter.txt
```

![SMB Descarga Recurso](/assets/images/thm-writeup-techsupp0rt1/smbDescargaRecurso.png)

Podemos ver unas posibles credenciales de `admin`, pero están cifradas.

![Archivo Enter Credenciales](/assets/images/thm-writeup-techsupp0rt1/archivoEnterCredenciales.png)

Con la ayuda de herramientas podemos intentar descifrarlas, como es la herramienta cyberchef. Si introducimos las credenciales y aplicamos el módulo `magic`, esto nos permite que dicha herramienta lo descifre automáticamente sin especificar que algoritmo de cifrado está utilizando, ya que podría ser un conjunto de algoritmos de cifrado y tardaríamos demasiado.

```
https://gchq.github.io/CyberChef/
```

![Cyberchef Credenciales](/assets/images/thm-writeup-techsupp0rt1/cyberchefCredenciales.png)

Cyberchef nos ha dado la contraseña descifrada: `admin:Scam2021`, se trataba de un cifrado de 3 niveles; ***base58, base32 y base64***. Con esto tenemos unas posibles credenciales de la máquina víctima. Os adelanto que estas credenciales no permiten acceder por el protocolo SSH.

Y por último, el puerto 80 HTTP está corriendo un servidor Apache. Si accedemos mediante el navegador a dicho servicio, podemos ver la página por defecto de Apache.

```
http://<IP victima>/
```

![Acceso Apache](/assets/images/thm-writeup-techsupp0rt1/accesoApache.png)

Ya que no nos muestra nada importante ni hay una vía de ataque clara, vamos a hacer descubrimientos de directorios/archivos en el servidor. Para ello, utilizaremos la herramienta Gobuster que nos reportará que directorios válidos podemos acceder.

```bash
gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP victima>/ -t 100 -x txt,php,html
```

![Enumerar Gobuster Apache](/assets/images/thm-writeup-techsupp0rt1/gobusterApache.png)

Nos ha reportado varios directorios/archivos accesibles, los más destacables son; ***/wordpress, /test***. Si accedemos a `/wordpress`, podemos ver que se ha desplegado el CMS WordPress en dicha ruta.

```
http://<IP victima>/wordpress/
```

![Directorio WordPress](/assets/images/thm-writeup-techsupp0rt1/directorioWordPress.png)

Investigando WordPress, vemos que contiene las rutas típicas: `wp-admin, wp-content, etc.`. Al hacer intentos de ataques por diccionario, buscar CVEs para dicha versión, no he encontrado ninguna vía potencial para comprometer WordPress.

Luego, tenemos el directorio `/test` que al acceder nos muestra una página de Microsoft con diferentes ***pop-ups*** de alertas de ***Windows Firewall***.

![Directorio Test](/assets/images/thm-writeup-techsupp0rt1/directorioTest.png)

En dicho directorio, aunque apliquemos los atributos `display: none;` en los diferentes pop-ups, no podemos sacar nada en claro. Tampoco es una vía directa para comprometer dicha máquina.

En este caso, vamos a volver a nuestros pasos para analizar todos los datos que hemos recogido. Si recordamos el archivo `enter.txt` que descargamos, podemos ver que en su contenido hace referencia hacia el sito web ***/subrion***, pero que solo es accesible por su panel.

![Archivo Enter Subrion](/assets/images/thm-writeup-techsupp0rt1/archivoEnterSubrion.png)

Si investigamos sobre ***Subrion***: `"Subrion es un CMS open-source modular basado en PHP/MySQL diseñado para escalar desde blogs hasta portales corporativos."`. Si interpretamos lo que dice en el archivo `enter.txt`, podemos acceder al panel de administración de ***Subrion*** en la ruta `/subrion/panel`.

```
http://<IP victima>/subrion/panel/
```

![Panel Subrion](/assets/images/thm-writeup-techsupp0rt1/panelSubrion.png)

Como podemos ver, es una página que nos permite loguearnos para acceder al panel de administración de ***Subrion*** y la versión es ***Subrion 4.2.1***. Si investigamos dicha versión, podemos llegar a la conclusión de que es vulnerable a RCE mediante una webShell, dicha vulnerabilidad es el ***CVE-2018-19422***.

![CVE Subrion](/assets/images/thm-writeup-techsupp0rt1/cveSubrion.png)

## Explotación

Teniendo todos los datos que hemos enumerado en la fase anterior, vamos a intentar acceder a dicho panel de administración de ***Subrion***. Si probamos las credenciales que hemos obtenido (`admin:Scam2021`), son credenciales válidas y podemos acceder a dicho panel.

![Panel Subrion Accesible](/assets/images/thm-writeup-techsupp0rt1/panelSubrionAccesible.png)

Ahora que tenemos acceso, vamos a explotar dicha vulnerabilidad identificada con el ***CVE-2018-19422***. Para ello, obtenemos el script que nos proporciona ***db-exploit***.

```bash
searchsploit Subrion 4.2.1

cp /usr/share/exploitdb/exploits/php/webapps/49876.py .
```

![Searchsploit Subrion](/assets/images/thm-writeup-techsupp0rt1/searchsploitSubrion.png)

Una vez tenemos el script que nos permite entablar una webShell, solo debemos de ejecutarlo. Para ello, es necesario las credenciales que hemos obtenido y comprobado anteriormente.

```bash
python3 49876.py -u http://<IP victima>/subrion/panel/ -l admin -p Scam2021

whoami
```

![WebShell Subrion](/assets/images/thm-writeup-techsupp0rt1/webShellSubrion.png)

Como podemos ver, tenemos acceso a una webShell con los permisos del usuario `www-data`. 

En este punto, lo que buscamos es entablar una shell completamente interactiva. Analizando la máquina, podemos encontrar los archivos de configuración de wordpress en la ruta `/var/www/html/wordpress`. En esta ruta se encuentra el archivo llamado `wp-config.php`, donde se almacenan ciertas credenciales para que WordPress pueda acceder a dichos servicios.

```bash
ls /var/www/html/wordpress
```

![WebShell Ruta WordPress](/assets/images/thm-writeup-techsupp0rt1/webShellRutaWordPress.png)

Al mostrar su contenido, podemos ver que contiene ciertas credenciales para acceder al servicio MySQL (`support:ImAScammerLOL!123!`), pero no podemos acceder de ninguna manera al servicio ya que estamos en una webShell y la máquina no expone ningún puerto para acceder a la base de datos.

```bash
cat /var/www/html/wordpress/wp-config.php
```

![WebShell Credenciales MySQL](/assets/images/thm-writeup-techsupp0rt1/webShellCredencialesMySQL.png)

Al tener una contraseña, podemos pensar que es posible que hayan reutilizado la contraseña, para ello vamos a identificar los usuarios existente que permitan abrir una shell.

```bash
cat /etc/passwd | grep bash
```

![WebShell Usuario Existentes](/assets/images/thm-writeup-techsupp0rt1/webShellUsuarios.png)

Tenemos dos usuarios posibles; `root` y `scamsite`. Si probamos a acceder mediante el puerto 22 SSH, con estos dos usuarios y la contraseña `ImAScammerLOL!123!`, podemos ver que hemos accedido mediante las credenciales `scamsite:ImAScammerLOL!123!`.

```bash
ssh scamsite@<IP victima>
```

![SSH Acceso](/assets/images/thm-writeup-techsupp0rt1/accesoSSH.png)

## Post-explotación

Ahora que tenemos acceso a la máquina víctima, solo debemos de elevar privilegios hacia el usuario `root`. Analizando un poco más la máquina, podemos ver que tenemos permisos de `sudo` en el binario `/usr/bin/iconv`.

```bash
sudo -l
```

![Sudo Permisos](/assets/images/thm-writeup-techsupp0rt1/sudoPermisos.png)

Investigando si podemos ejecutar una shell con los permisos de sudo (`root`), llegamos a la conclusión de que tenemos acceso a lectura y escritura de cualquier archivo del sistema. En la siguiente página llamada ***GTFOBins***, podemos ver los payloads que se puede utilizar para lectura o escritura.

```
https://gtfobins.org/gtfobins/iconv/
```

![GTFOBins iconv](/assets/images/thm-writeup-techsupp0rt1/gtfobinsIconv.png)

Para ganar acceso `root`, podemos crear un par de claves para el servidor SSH y una vez añadida la clave pública en el archivo `/root/.ssh/authorized_keys` podemos conectarnos por SSH con la clave privada (que nos compartiremos).

Para ello, primero vamos a crear el par de claves en la máquina víctima.

```bash
ssh-keygen -t rsa -b 4096
```

![Crear Par Claves](/assets/images/thm-writeup-techsupp0rt1/crearParClaves.png)

Una vez creadas, se almacenan en el directorio `/home/scamsite/.ssh`. Vamos a escribir en el archivo `/root/.ssh/authorized_keys` la clave pública para validar el par de claves y que podamos conectarnos.

```bash
echo $(cat /home/scamsite/.ssh/id_rsa.pub) | sudo iconv -f 8859_1 -t 8859_1 -o /root/.ssh/authorized_keys
```

![Escitura authorized_keys](/assets/images/thm-writeup-techsupp0rt1/escrituraAuthorized_keys.png)

Ahora, copiamos la clave privada y la almacenamos en nuestra máquina atacante para más tarde acceder.

```bash
cat .ssh/id_rsa
```

![Archivo Clave Privada](/assets/images/thm-writeup-techsupp0rt1/archivoClavePrivada.png)

Creamos el archivo para la clave privada con el mismo contenido del archivo `id_rsa` que hemos visto anteriormente.

```bash
nano id_rsa
```

![Crear Archivo Clave Privada](/assets/images/thm-writeup-techsupp0rt1/crearArchivoClavePrivada.png)

Modificamos los permisos a unos adecuados para que sea válida la clave privada.

```bash
chmod 600 id_rsa
```

![Modificar Permisos Clave Privada](/assets/images/thm-writeup-techsupp0rt1/modificarPermisosClavePrivada.png)

Accedemos mediante el usuario `root` proporcionando la clave privada por SSH.

```bash
ssh -i id_rsa root@<IP victima>
```

![Shell Root](/assets/images/thm-writeup-techsupp0rt1/shellRoot.png)

Por último, ya podemos acceder a la flag de root (`851b8233a8c09400ec30651bd1529bf1ed02790b`) en el directorio (`/root/root.txt`).

```bash
sudo iconv -f 8859_1 -t 8859_1 /root/root.txt
```

![Flag Root](/assets/images/thm-writeup-techsupp0rt1/flagRoot.png)

## Conclusión

En esta máquina se identificaron múltiples servicios expuestos, incluyendo ***SMB, HTTP y SSH***. Durante la enumeración de SMB se obtuvieron credenciales cifradas que, tras ser descifradas, permitieron el acceso a un panel de administración del ***CMS Subrion***. Se identificó una vulnerabilidad RCE (***CVE-2018-19422***), que permitió obtener una webShell en el sistema. Posteriormente, se aprovecharon credenciales encontradas en archivos de configuración para acceder mediante SSH. Finalmente, se escalaron privilegios hasta `root` aprovechando permisos sudo sobre el binario iconv.