# Repositorio APT de masebastia

Paquetes `.deb` de las aplicaciones de masebastia para Debian 13 y derivadas, con actualizaciones por `apt`.
Alojado en GitHub Pages: <https://masebastia.github.io/apt/>

## Aplicaciones

| Paquete | Descripción |
|---------|-------------|
| [`confusb`](https://github.com/masebastia/confusb) | **Escritorio**: información de los dispositivos USB al conectarlos y búsqueda de su controlador y aplicaciones |
| `confusb-web` | **Servidor** sin pantalla: lo mismo, pero en el navegador (acceso web) |
| `confusb-common` | Lo que comparten los dos (se instala solo, como dependencia) |

**El repositorio es el mismo para el escritorio y para el servidor**: se añade de la misma forma y solo cambia el
paquete que se instala.

## Instalar el repositorio

    sudo install -d -m 0755 /usr/share/keyrings
    sudo curl -fsSL -o /usr/share/keyrings/masebastia-archive-keyring.gpg \
        https://masebastia.github.io/apt/masebastia-archive-keyring.gpg
    sudo tee /etc/apt/sources.list.d/masebastia.sources >/dev/null <<'EOF'
    Types: deb
    URIs: https://masebastia.github.io/apt
    Suites: stable
    Components: main
    Signed-By: /usr/share/keyrings/masebastia-archive-keyring.gpg
    EOF
    sudo apt update

Después, según el equipo:

    sudo apt install confusb        # un escritorio: la aplicación con sus ventanas
    sudo apt install confusb-web    # un servidor sin pantalla: el acceso web (ver abajo)

Después se actualiza con `sudo apt upgrade` como el resto del sistema.

La clave de firma tiene la huella `2A3D 246B 679C B1FF 91D0 3FCD 0CD8 83ED CF15 66FA`
(`masebastia APT repository`). Compruébala antes de fiarte: `gpg --show-keys /usr/share/keyrings/masebastia-archive-keyring.gpg`.

Para quitarlo: `sudo apt remove confusb confusb-web confusb-common && sudo rm /etc/apt/sources.list.d/masebastia.sources /usr/share/keyrings/masebastia-archive-keyring.gpg`.

## Un servidor (por ssh)

Entra por ssh en el servidor, añade el repositorio como arriba e instala `confusb-web`. No instala ningún entorno
gráfico y **no abre ningún puerto hasta que lo habilitas**:

    sudo apt install confusb-web
    sudo confusb --web enable --listen 0.0.0.0 --port 8420   # visible desde la red local (por defecto, solo desde el propio servidor)
    sudo confusb --web url                                   # la dirección con la contraseña, para abrirla en el navegador

Para verlo desde el equipo del administrador en la red local, **el puerto se abre a mano en el cortafuegos del servidor**
(8420/tcp, o el de `--port`), si tiene uno: lo tiene que hacer el administrador del servidor o de la red. confusb **no
abre ni cambia cortafuegos, a propósito**: son una parte delicada del sistema y la responsabilidad de tocarlos es de quien
los administra. Ábrelo solo para tu red local y no para todo el mundo. Por ejemplo, con ufw (cambia la red por la tuya):

    sudo ufw allow from 192.168.1.0/24 to any port 8420 proto tcp

Sin certificado el tráfico no va cifrado: usa un túnel SSH (`ssh -L 8420:127.0.0.1:8420 servidor`, y entonces basta con
`sudo confusb --web enable`, que escucha solo en el propio servidor) o HTTPS. Detalles, la contraseña y las acciones:
[Acceso web para servidores](https://github.com/masebastia/confusb/blob/main/README.es.md#acceso-web-para-servidores).

## Publicar un paquete (mantenimiento)

    ./publicar.sh ruta/al/paquete_1.0-1_all.deb     # añade, regenera los índices, firma, commit y push

Necesita la clave de firma en el llavero (`gpg --list-secret-keys`), `apt-utils` y `git`. La estructura es la de un
repositorio Debian normal: `dists/stable/main/binary-<arq>/Packages` y `pool/main/<inicial>/<paquete>/`.
