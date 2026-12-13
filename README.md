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

Es lo que tiene que hacer el administrador de un servidor sin pantalla (Debian 13 o derivada, amd64 o arm64, con un
usuario con `sudo`). **Todos los pasos son necesarios**: instalar el paquete no abre ningún puerto, y si se salta
uno la página no abre. Los detalles y qué hacer si falla están en
[Acceso web para servidores](https://github.com/masebastia/confusb/blob/main/README.es.md#acceso-web-para-servidores).

1. **Entra por ssh** en el servidor y **añade el repositorio** como en «Instalar el repositorio» (si no tiene `curl`:
   `sudo apt install curl ca-certificates`).
2. **Instala `confusb-web`** (no `confusb`, que arrastra GTK y libadwaita):

   ```sh
   sudo apt install confusb-web
   ```

3. **Habilita el acceso web en la red** (por defecto solo escucha en el propio servidor y desde otro equipo se rechaza):

   ```sh
   sudo confusb --web enable --listen 0.0.0.0 --port 8420
   ```

4. **Abre el puerto en el cortafuegos, a mano**, solo para tu red local. confusb **no abre ni cambia cortafuegos, a
   propósito**: son una parte delicada del sistema y la responsabilidad de tocarlos es de quien los administra
   (`enable` y `status` te avisan y te dan la orden). Cambia la red por la tuya; en un servidor con varias interfaces
   (un router, por ejemplo), la regla debe ser la de la que mira a tu red local. **No lo abras a Internet.**

   ```sh
   sudo ufw allow from 192.168.1.0/24 to any port 8420 proto tcp
   sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port port="8420" protocol="tcp" accept' && sudo firewall-cmd --reload
   ```

5. **Activa HTTPS** (recomendado: sin él la contraseña viaja en claro). Con un certificado propio válido para la IP y el
   nombre del servidor (cámbialos por los tuyos), fuera de `/home`:

   ```sh
   sudo openssl req -x509 -newkey rsa:3072 -sha256 -days 825 -nodes \
     -keyout /etc/confusb/web.key -out /etc/confusb/web.crt \
     -subj "/CN=confusb-web servidor" \
     -addext "subjectAltName=IP:192.168.1.10,DNS:servidor"
   sudo chmod 600 /etc/confusb/web.key
   sudo chmod 644 /etc/confusb/web.crt
   sudo python3 - <<'PY'
   import json
   p = "/etc/confusb/web.json"
   d = json.load(open(p))
   d["certificado"] = "/etc/confusb/web.crt"
   d["clave"] = "/etc/confusb/web.key"
   json.dump(d, open(p, "w"), indent=2)
   PY
   sudo confusb --web status        # debe decir «cifrado (HTTPS)»
   ```

   Con certificado, el servicio **solo** habla HTTPS en ese puerto; sin él, solo HTTP.

6. **Abre la página** desde el equipo del administrador. `sudo confusb --web url` da la dirección con la contraseña:
   escríbela **con el protocolo que toca** (`https://` si hiciste el paso 5, `http://` si no) y con la IP del servidor
   (la versión 0.2.16 escribe su nombre en vez de la IP: cámbialo por la IP, que sale de `ip -4 -br addr`):

   ```
   https://192.168.1.10:8420/#token=…
   ```

   Con un certificado propio el navegador avisa de «riesgo potencial de seguridad»: es normal. Compara la huella que
   enseña con la del servidor (`openssl x509 -in /etc/confusb/web.crt -noout -fingerprint -sha256`) y, si coincide,
   acepta la excepción.

Sin abrir ningún puerto, con un túnel SSH: `sudo confusb --web enable` y, desde tu equipo, `ssh -L 8420:127.0.0.1:8420
servidor`; después abre `http://localhost:8420/` (no hacen falta los pasos 4 y 5).

## Publicar un paquete (mantenimiento)

    ./publicar.sh ruta/al/paquete_1.0-1_all.deb     # añade, regenera los índices, firma, commit y push

Necesita la clave de firma en el llavero (`gpg --list-secret-keys`), `apt-utils` y `git`. La estructura es la de un
repositorio Debian normal: `dists/stable/main/binary-<arq>/Packages` y `pool/main/<inicial>/<paquete>/`.
