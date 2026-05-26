---
layout: writeup
title: Anthem - TryHackMe
excerpt: "Para resolver Anthem se realizó una enumeración del sitio web donde se obtuvieron usuarios, credenciales y rutas ocultas mediante análisis manual y Gobuster. Estas credenciales permitieron acceder al panel de Umbraco y posteriormente al servicio RDP. Finalmente, se encontraron credenciales en un archivo accesible que permitieron escalar privilegios al usuario Administrator."
date: 2026-04-05
classes: wide
header:
  teaser: /assets/images/thm-writeup-anthem/anthem_logo.png
  teaser_home_page: true
  icon: /assets/images/tryhackme.png
categories:
  - TryHackMe
tags:
  - Windows
  - OSINT
  - RDP
  - Umbraco
  - Information Disclosure
---

![Logo Máquina Anthem](/assets/images/thm-writeup-anthem/anthem_logo.png)

Para resolver Anthem se realizó una enumeración del sitio web donde se obtuvieron usuarios, credenciales y rutas ocultas mediante análisis manual y Gobuster. Estas credenciales permitieron acceder al panel de ***Umbraco*** y posteriormente al servicio ***RDP***. Finalmente, se encontraron credenciales en un archivo accesible que permitieron escalar privilegios al usuario `Administrator`.

## Reconocimiento

Primero, realizamos un escaneo con Nmap para descubrir los puertos y servicios que están expuestos en la máquina.

```bash
nmap -p- --open -sVC --min-rate 5000 -n -Pn <IP victima>
```

![Escaneo puertos Nmap](/assets/images/thm-writeup-anthem/scanPorts.png)

Como podemos ver, nos ha reportado dos puertos abiertos: el puerto 80 servidor HTTP y el puerto 3389 corriendo ***RDP*** (Remote Desktop Protocol).

## Enumeración

Una vez hemos comprobado qué puertos están abiertos y que se está ejecutando en ellos, vamos a indagar más.

Primero, el puerto 3389 RDP es un protocolo que nos permite acceder mediante una interfaz gráfica al equipo víctima, pero no podemos acceder ya que necesitamos credenciales válidas.

Luego está el puerto 80 corriendo un servidor HTTP, esta es la ruta más directa para comprometer el equipo. Para ello, accedemos al servidor mediante el navegador.

```
http://<IP victima>/
```

![Acceso HTTP](/assets/images/thm-writeup-anthem/accesoHTTP.png)

Como podemos ver, se trata sobre un blog llamado `Anthem.com` en el que se pueden publicar diferentes artículos.

Analizando la página, podemos obtener del articulo `We are hiring` un posible correo de usuario.

```
JD@anthem.com
```

![Usuario Correo JD](/assets/images/thm-writeup-anthem/usuarioCorreoJD.png)

Si miramos su código fuente, podemos sacar una de las flags.

```
THM{L0L_WH0_US3S_M3T4}
```

![Flag Articulo 1](/assets/images/thm-writeup-anthem/flagArticulo1.png)

Y en el siguiente articulo `A cheers to our IT department`, podemos ver un poema que hace referencia al Administrador.

```
Born on a Monday,
Christened on Tuesday,
Married on Wednesday,
Took ill on Thursday,
Grew worse on Friday,
Died on Saturday,
Buried on Sunday.
That was the end…
```

![Poema Administrador](/assets/images/thm-writeup-anthem/poemaAdministrador.png)

Si buscamos dicho poema en internet, nos dice que el autor es ***Solomon Grundy***. Entonces, viendo que el formato de correo son `INICIALES@anthem.com`, el administrador podría tener el siguiente correo: `SG@anthem.com`.

![Nombre Administrador](/assets/images/thm-writeup-anthem/nombreAdministrador.png)

Además, en el código fuente de dicho articulo, podemos encontrar dos flags; `THM{AN0TH3R_M3TA}` y `THM{G!T_G00D}`.

![Flags Articulo 2](/assets/images/thm-writeup-anthem/flagsArticulo2.png)

Si accedemos al archivo `robots.txt`, nos muestra bastante información del sitio web.

```
http://<IP victima>/robots.txt
```

![Acceso Robots HTTP](/assets/images/thm-writeup-anthem/accesoRobotsHTTP.png)

Como podemos ver, tenemos una posible contraseña (`UmbracoIsTheBest!`) y posibles rutas del servidor web.

La ruta más destacada es `/umbraco/`, si accedemos a ella nos mostrará un login para el servidor ***Umbraco***. Esto podría ser una vía potencial para acceder a la máquina víctima.

```
http://<IP victima>/umbraco/
```

![Acceso Umbraco HTTP](/assets/images/thm-writeup-anthem/accesoUmbracoHTTP.png)

Para descubrir más sobre el sitio, vamos a hacer descubrimientos de directorios en el servidor. Para ello, utilizaremos la herramienta Gobuster que nos reportará que directorios válidos podemos acceder.

```bash
gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP victima>/ -t 100 -r
```

![Enumerar Gobuster servidor HTTP](/assets/images/thm-writeup-anthem/gobusterServerHTTP.png)

Nos ha reportado varios directorios, pero el más destacable es `/authors/`, ya que si accedemos a dicho directorio nos mostrará otra de las siguientes flags que necesitamos (`THM{L0L_WH0_D15}`).

```
http://<IP victima>/authors/
```

![Directorio Authors](/assets/images/thm-writeup-anthem/directorioAuthors.png)

## Explotación

Teniendo todos los datos que hemos enumerado en la fase anterior, vamos a intentar acceder al servidor de ***Umbraco***. Intentamos acceder con las credenciales que hemos recuperado del sitio web: `SG@anthem.com:UmbracoIsTheBest!`, y como podemos ver hemos accedido correctamente.

![Umbraco Login](/assets/images/thm-writeup-anthem/umbracoLogin.png)

Si accedemos a los metadatos del articulo llamado `A cheers to our IT department`, podemos encontrar la flag de Umbraco.

```
THM{AN0TH3R_M3TA}
```

![Umbraco Flag](/assets/images/thm-writeup-anthem/umbracoFlag.png)

Investigando el panel de Umbraco, no encontramos una vía directa de ejecución de código, pero sí nos permitió validar credenciales que posteriormente reutilizamos en el servicio RDP.

Al probar dichas credenciales en el servicio RDP (`SG:UmbracoIsTheBest!`), podemos ver que hemos accedido a la máquina víctima.

```
sudo rdesktop -u SG -p UmbracoIsTheBest! <IP victima>
```

![Acceso RDP](/assets/images/thm-writeup-anthem/accesoRDP.png)

Con esto hemos ganado acceso a la máquina víctima con el usuario `SG`, y podemos acceder a la flag de usuario que se encuentra en el directorio `Desktop\user.txt`.

```
THM{N00T_NO0T}
```

![Flag Usuario](/assets/images/thm-writeup-anthem/flagUsuario.png)

## Post-explotación

Ahora que tenemos acceso a la máquina víctima, solo debemos de elevar privilegios hacia el usuario `Administrator`.

Si analizamos la máquina, encontramos un directorio oculto llamado `backup`, en el que contiene un archivo `restore` al que no tenemos permisos definidos.

![Directorio Backup](/assets/images/thm-writeup-anthem/directorioBackup.png)

![Archivo Restore](/assets/images/thm-writeup-anthem/archivoRestore.png)

Para ello, definimos que nuestro usuario `SG` tenga el control total sobre este archivo. Accedemos a `Properties --> Security --> Edit --> Add` y añadimos nuestro usuario y le damos control total.

![Propiedades Restore](/assets/images/thm-writeup-anthem/propiedadesRestore.png)

Una vez hemos modificado los permisos, podemos acceder a dicho archivo. Este archivo contiene, por lo que parece, una contraseña de un usuario.

```
ChangeMeBaby1MoreTime
```

![Password Administrador](/assets/images/thm-writeup-anthem/passwordAdministrador.png)

Si probamos a acceder al directorio del Administrador con dicha contraseña obtenida, podemos ver que accedemos correctamente y que se trata de la contraseña del usuario Administrador.

![Directorio Administrador](/assets/images/thm-writeup-anthem/directorioAdministrador.png)

![Acceso Directorio Administrador](/assets/images/thm-writeup-anthem/accesoDirectorioAdministrador.png)

Por último, podemos acceder a la flag de Administrador dentro del directorio `Desktop\root.txt`.

```
THM{Y0U_4R3_1337}
```

![Flag Root](/assets/images/thm-writeup-anthem/flagRoot.png)

## Conclusión

En esta máquina se realizó una enumeración del sitio web donde se obtuvieron usuarios, credenciales y rutas ocultas mediante análisis del contenido y herramientas como Gobuster. Estas credenciales permitieron acceder al panel de Umbraco y posteriormente al servicio RDP. Finalmente, se encontraron credenciales en un archivo accesible debido a una mala configuración de permisos, lo que permitió escalar privilegios al usuario `Administrator` y comprometer completamente el sistema.