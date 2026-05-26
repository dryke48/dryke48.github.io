---
layout: writeup
title: Blaster - TryHackMe
excerpt: "Para resolver Blaster realizamos un reconocimiento inicial identificando un servidor IIS en el puerto 80. Tras enumerar el sitio web, se obtuvieron credenciales válidas que permitieron acceso mediante RDP y, posteriormente, se escalaron privilegios hasta NT AUTHORITY\\SYSTEM explotando una vulnerabilidad UAC."
date: 2026-03-31
classes: wide
header:
  teaser: /assets/images/thm-writeup-blaster/blaster_logo.png
  teaser_home_page: true
  icon: /assets/images/tryhackme.png
categories:
  - TryHackMe
tags:
  - Windows
  - IIS
  - CVE-2019-1388
  - RDP
  - Information Disclosure
  - UAC Bypass
---

![Logo Máquina Blaster](/assets/images/thm-writeup-blaster/blaster_logo.png)

Para resolver Blaster realizamos un reconocimiento inicial identificando un servidor IIS en el puerto 80. Tras enumerar el sitio web, se obtuvieron credenciales válidas que permitieron acceso mediante RDP y, posteriormente, se escalaron privilegios hasta `NT AUTHORITY\\SYSTEM` explotando una vulnerabilidad UAC.

## Reconocimiento

Primero, realizamos un escaneo con Nmap para descubrir los puertos y servicios que están expuestos en la máquina.

```bash
nmap -p- --open -sVC --min-rate 5000 -n -Pn <IP victima>
```

![Escaneo puertos Nmap](/assets/images/thm-writeup-blaster/scanPorts.png)

Como podemos ver, nos ha reportado dos puertos abiertos, tanto el puerto 80 corriendo ***"Microsoft IIS httpd 10.0"*** como el puerto 3389 corriendo RDP (Remote Desktop Protocol).

## Enumeración

Una vez hemos comprobado qué puertos están abiertos y que se está ejecutando en ellos, vamos a indagar más. 

Primero, el puerto 3389 RDP es un protocolo que nos permite acceder mediante una interfaz gráfica al equipo víctima, pero no podemos acceder ya que necesitas credenciales válidas. 

Luego está en el puerto 80 corriendo un servidor http IIS de Microsoft, esta es la ruta más directa para comprometer el equipo. Para ello, accedemos al servidor mediante el navegador.

```
http://<IP victima>/
```

![Acceso servidor Microsoft IIS](/assets/images/thm-writeup-blaster/accesoServerIIS.png)

Al acceder a dicha url, podemos ver correctamente el servidor Microsoft IIS. Ya que no podemos acceder a nada ni hay una vía de ataque claro, vamos a hacer descubrimientos de directorios en el servidor. Para ello, utilizaremos la herramienta Gobuster que nos reportará que directorios válidos podemos acceder.

```bash
gobuster dir -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -u http://<IP victima>/ -t 100 -r
```

![Enumerar Gobuster servidor IIS](/assets/images/thm-writeup-blaster/gobusterServerIIS.png)

Nos ha reportado dos directorios accesibles; ***retro*** y ***Retro***. Al acceder al directorio `/retro`, vemos un portal de videojuegos retros donde puedes hacer posts de tus videojuegos favoritos.

![Directorio Retro Servidor IIS](/assets/images/thm-writeup-blaster/directorioRetroIIS.png)

Investigando en el portal, podemos ver un usuario llamado ***Wade*** que ha estado posteando varios articulos.

![Username Wade](/assets/images/thm-writeup-blaster/usernameWade.png)

Si accedemos a su perfil, podemos ver todos los posts que ha subido.

```
http://<IP victima>/retro/index.php/author/wade/
```

![Posts Wade](/assets/images/thm-writeup-blaster/postsWade.png)

Revisando todos los posts de ***Wade***, lo único que se puede destacar es, al acceder al post `Ready Player One`, podemos ver un comentario del propio usuario diciendo `"Dejando una nota en caso de que se me olvide como se deletrea: parzival"`.

![Password Wade](/assets/images/thm-writeup-blaster/passwordWade.png)

## Explotación

Al tener estos datos del usuario ***Wade***, probamos las credenciales obtenidas para acceder al equipo mediante el protocolo RDP del puerto 3389: `wade:parzival`.

```bash
sudo rdesktop -u wade -p parzival <IP victima>
```

![Acceso RDP](/assets/images/thm-writeup-blaster/accesoRDP.png)

Como podemos ver, hemos accedido correctamente al equipo víctima, con el usuario ***Wade***, mediante las credenciales obtenidas en la enumeración del servidor web IIS.

En el directorio `Desktop`, podemos visualizar la flag del usuario en el archivo `user.txt`.

```
THM{HACK_PLAYER_ONE}
```

![Flag Usuario](/assets/images/thm-writeup-blaster/flagUsuario.png)

## Post-explotación

Ahora que tenemos acceso al equipo víctima, solo debemos de elevar nuestros privilegios al usuario `NT AUTHORITY\SYSTEM`, ya que el usuario ***Wade*** no tiene permisos de Administrador.

Investigando la máquina, podemos ver que se ha intentado acceder por la vulnerabilidad `CVE-2019-1388`, aprovechando el binario ***hhupd.exe***: `"vulnerabilidad de bypass de UAC que permite ejecutar código con privilegios elevados mediante la interacción con certificados"`

![CVE HHUDP](/assets/images/thm-writeup-blaster/cveHHUDP.png)

Vamos a realizar la escalada de privilegios con esta vulnerabilidad. Para ello, ejecutamos el `hhudp.exe` con privilegios de administrador, y nos mostrará una ventana que nos pedirá las credenciales de Administrador.

![Ejecutar HHUDP](/assets/images/thm-writeup-blaster/ejecutarHHUDP.png)

Luego, solo debemos de acceder a `Show more details --> Show information about publisher's certificate`, hacer clic en la editora del certificado y cerrar todas las ventanas.

![Editora Certificado](/assets/images/thm-writeup-blaster/editoraCertificado.png)

Se nos abrirá una pestaña en Internet Explorer. Una vez haya cargado, debemos de guardar dicho archivo.

![Editora Guardar Certificado](/assets/images/thm-writeup-blaster/editoraGuardarCertificado.png)

Una vez nos salga la ventana de guardado, solo debemos de especificar la ruta del ejecutable `cmd.exe` y darle a enter. 

![Ejecutar Cmd Certificado](/assets/images/thm-writeup-blaster/ejecutarCmdCertificado.png)

Esto nos abrirá la shell con permisos de `NT AUTHORITY\SYSTEM`, es decir, somos Administradores.

![Cmd](/assets/images/thm-writeup-blaster/cmd.png)

Por último, podemos acceder a la flag del Administrador dentro del directorio `Desktop\root.txt`.

```
THM{COIN_OPERATED_EXPLOITATION}
```

![Flag Root](/assets/images/thm-writeup-blaster/flagRoot.png)

## Conclusión

En esta máquina se identificó un servidor IIS expuesto durante la fase de reconocimiento. Tras enumerarlo, se obtuvieron credenciales válidas del usuario `Wade`, que permitieron acceso al sistema mediante RDP. Posteriormente, se explotó una vulnerabilidad de bypass de UAC (`CVE-2019-1388`) para escalar privilegios hasta `NT AUTHORITY\SYSTEM`.