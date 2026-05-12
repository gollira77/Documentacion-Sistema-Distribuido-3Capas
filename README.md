# Sistema Distribuido de 3 Capas en VMs

**Materia:** Seminario De Actualización II 2026
**Alumno:** Villalba Franco Javier 
**Fecha:** 12 de Mayo 2026

---

## Descripción del Proyecto

Implementación de un sistema de registro de alumnos distribuido en 3 máquinas virtuales Linux (Ubuntu 22.04) corriendo en VirtualBox, cada una con una responsabilidad específica:

|      VMs      |          Rol          |  IP NAT   |   IP Interna  | Puerto |
|---------------|-----------------------|-----------|---------------|--------|
| VM1-BaseDatos | Base de datos MariaDB | 10.0.2.15 | 192.168.56.10 |  3306  |
|---------------|-----------------------|-----------|---------------|--------|
| VM2-Backend   | API REST Python/Flask | 10.0.2.16 | 192.168.56.11 |  3454  |
|---------------|-----------------------|-----------|---------------|--------|
| VM3-Frontend  | Servidor Web Apache   | 10.0.2.17 | 192.168.56.12 |  8080  |
|---------------|-----------------------|-----------|---------------|--------|

### Flujo de datos

```
Navegador (Host)
      │
      │ localhost:8080
      ▼
VM3 - Apache (10.0.2.17)
      │
      │ 192.168.56.11:3454
      ▼
VM2 - Flask API (10.0.2.16)
      │
      │ 192.168.56.10:3306
      ▼
VM1 - MariaDB (10.0.2.15)
```

---

## Infraestructura y Red

### Configuración de Red en VirtualBox

Cada VM tiene **2 adaptadores de red**:

- **Adaptador 1 (NAT):** Para acceso SSH desde el host y salida a internet
- **Adaptador 2 (Red Interna - intnet):** Para comunicación entre VMs

### Reglas de Port Forwarding (NAT)

**VM1 - Base de Datos:**


|  Nombre  | Puerto Host | Puerto Invitado |
|----------|-------------|-----------------|
| SSH_DB   |     2215    |       22        |
|----------|-------------|-----------------|
| MySQL_DB |     3306    |      3306       |
|----------|-------------|-----------------|

**VM2 - Backend:**

|   Nombre    | Puerto Host | Puerto Invitado |
|-------------|-------------|-----------------|
| SSH_BACK    |     2216    |       22        |
|-------------|-------------|-----------------|
| API_SERVICE |     3454    |      3454       |
|-------------|-------------|-----------------|

**VM3 - Frontend:**

|   Nombre    | Puerto Host | Puerto Invitado |
|-------------|-------------|-----------------|
| SSH_FRONT   |     2217    |       22        |
|-------------|-------------|-----------------|
| WEB_SISTEMA |     8080    |      8080       |
|-------------|-------------|-----------------|

---

## Paso a Paso de Implementación

### FASE 1 — Creación de las VMs

1. Descargar Ubuntu Server 22.04 LTS desde https://releases.ubuntu.com
2. En VirtualBox crear nueva VM con estas especificaciones:
   - RAM: 2048 MB
   - Disco: 10 GB (VDI, reservado dinámicamente)
   - Tipo: Linux 64-bit
3. En Almacenamiento montar el ISO descargado
4. Instalar Ubuntu Server con las siguientes opciones:
   - Idioma: English
   - Teclado: English (US)
   - Tipo: Ubuntu Server (no minimized)
   - Tildar **Install OpenSSH server**
   - Usuario: `frank`
5. Una vez instalada la VM1, **clonarla** para crear VM2 y VM3:
   - Clic derecho → Clonar
   - Política MAC: **Generar nuevas direcciones MAC**
   - Tipo: **Clonado completo**

---

### FASE 2 — Configuración de Red

#### Adaptador 1 — IP Estática (NAT)

En cada VM editar el archivo de red:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply
```

**VM1** (`/etc/netplan/00-installer-config.yaml`):
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      addresses:
        - 10.0.2.15/24
      routes:
        - to: default
          via: 10.0.2.2
      nameservers:
        addresses:
          - 8.8.8.8
    enp0s8:
      addresses:
        - 192.168.56.10/24
```

**VM2** (cambiar IPs):
```yaml
    enp0s3:
      addresses:
        - 10.0.2.16/24
    enp0s8:
      addresses:
        - 192.168.56.11/24
```

**VM3** (cambiar IPs):
```yaml
    enp0s3:
      addresses:
        - 10.0.2.17/24
    enp0s8:
      addresses:
        - 192.168.56.12/24
```

#### Verificar conectividad entre VMs

Desde VM2 hacer ping a VM1:
```bash
ping -c 3 192.168.56.10
```
Resultado esperado: `0% packet loss`

---

### FASE 3 — VM1: Servidor de Base de Datos

#### Instalación de MariaDB

```bash
sudo apt update
sudo apt install mariadb-server -y
sudo systemctl status mariadb
```

#### Creación de la base de datos y tabla

```bash
sudo mariadb
```

```sql
CREATE DATABASE gestion_alumnos;
USE gestion_alumnos;

CREATE TABLE alumnos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  apellidos VARCHAR(100) NOT NULL,
  nombres VARCHAR(100) NOT NULL,
  dni VARCHAR(20) UNIQUE
);
```

#### Creación del usuario remoto

```sql
CREATE USER 'franker'@'%' IDENTIFIED BY 'tu_password';
GRANT ALL PRIVILEGES ON gestion_alumnos.* TO 'franker'@'%';
FLUSH PRIVILEGES;
EXIT;
```

#### Habilitar acceso remoto

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Buscar `bind-address = 127.0.0.1` y cambiar por:
```
bind-address = 0.0.0.0
```

```bash
sudo systemctl restart mariadb
```

---

### FASE 4 — VM2: Servidor Backend (Python/Flask)

#### Instalación de dependencias

```bash
sudo apt update
sudo apt install python3 python3-pip -y
pip3 install flask flask-cors mysql-connector-python
```

#### Verificar instalación

```bash
python3 -c "import flask; import mysql.connector; print('todo ok')"
```

#### Código de la API (`~/app.py`)

```python
from flask import Flask, request, jsonify
from flask_cors import CORS
import mysql.connector

app = Flask(__name__)
CORS(app)

def get_connection():
    return mysql.connector.connect(
        host="192.168.56.10",
        user="franker",
        password="tu_password",
        database="gestion_alumnos"
    )

@app.route('/grabaAlumnos', methods=['POST'])
def graba_alumnos():
    conn = None
    cursor = None
    try:
        data = request.get_json()
        apellidos = data.get('apellidos')
        nombres = data.get('nombres')
        dni = data.get('dni')
        conn = get_connection()
        cursor = conn.cursor()
        cursor.execute("SELECT COUNT(*) FROM alumnos WHERE dni = %s", (dni,))
        count = cursor.fetchone()[0]
        if count > 0:
            return jsonify({"resultado": 0, "mensaje": "DNI ya existe"})
        cursor.execute(
            "INSERT INTO alumnos (apellidos, nombres, dni) VALUES (%s, %s, %s)",
            (apellidos, nombres, dni)
        )
        conn.commit()
        return jsonify({"resultado": 1, "mensaje": "Alumno grabado correctamente"})
    except Exception as e:
        return jsonify({"resultado": 0, "mensaje": str(e)})
    finally:
        if cursor: cursor.close()
        if conn: conn.close()

@app.route('/consultarAlumnos', methods=['GET'])
def consultar_alumnos():
    conn = None
    cursor = None
    try:
        conn = get_connection()
        cursor = conn.cursor(dictionary=True)
        cursor.execute("SELECT * FROM alumnos ORDER BY apellidos ASC, nombres ASC")
        alumnos = cursor.fetchall()
        return jsonify(alumnos)
    except Exception as e:
        return jsonify({"error": str(e)})
    finally:
        if cursor: cursor.close()
        if conn: conn.close()

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=3454)
```

#### Configurar la API como servicio del sistema

```bash
sudo nano /etc/systemd/system/api-alumnos.service
```

```ini
[Unit]
Description=API Alumnos Flask
After=network.target

[Service]
User=frank
WorkingDirectory=/home/frank
ExecStart=/usr/bin/python3 /home/frank/app.py
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable api-alumnos
sudo systemctl start api-alumnos
sudo systemctl status api-alumnos
```

---

### FASE 5 — VM3: Servidor Frontend (Apache)

#### Instalación de Apache

```bash
sudo apt update
sudo apt install apache2 -y
```

#### Cambiar el puerto a 8080

```bash
sudo nano /etc/apache2/ports.conf
```
Cambiar `Listen 80` por `Listen 8080`

```bash
sudo nano /etc/apache2/sites-enabled/000-default.conf
```
Cambiar `<VirtualHost *:80>` por `<VirtualHost *:8080>`

```bash
sudo systemctl restart apache2
```

#### Crear la carpeta y el archivo del sistema

```bash
sudo mkdir /var/www/html/Sistema
sudo nano /var/www/html/Sistema/index.html
```

El archivo `index.html` contiene el formulario HTML con JavaScript que consume la API del Backend mediante Fetch API apuntando a `http://localhost:3454`.

#### Acceso al sistema

```
http://localhost:8080/Sistema
```

---

## Errores Encontrados y Aprendizajes

### Error 1 — SSH: Permission denied (publickey, password)
**Qué pasó:** Al intentar conectarme por SSH a la VM puse el usuario `alumno` pero durante la instalación había creado el usuario `frank`.  
**Causa:** No recordaba el nombre de usuario creado durante la instalación.  
**Solución:** Entrar a la ventana de VirtualBox y ver el prompt del sistema, que muestra el usuario real (`frank@db-server`).  
**Aprendizaje:** Siempre anotar el usuario y contraseña creados durante la instalación. El prompt de Linux siempre muestra `usuario@hostname`.

---

### Error 2 — Netplan: unknown key 'vi'
**Qué pasó:** Al editar el archivo YAML de netplan apareció el error `unknown key 'vi'`.  
**Causa:** Al pegar el contenido desde el chat, la línea `via: 10.0.2.2` se cortó y quedó `vi:` en una línea y `10.0.2.2` en otra.  
**Solución:** Corregir la indentación manualmente en nano y aplicar permisos correctos con `chmod 600`.  
**Aprendizaje:** Los archivos YAML son muy sensibles a la indentación y saltos de línea. Siempre verificar con `cat` el contenido después de editar.

---

### Error 3 — Netplan: Permissions too open
**Qué pasó:** `WARNING: Permissions for /etc/netplan/00-installer-config.yaml are too open`.  
**Causa:** El archivo de configuración de red tenía permisos demasiado abiertos (644 en lugar de 600).  
**Solución:** `sudo chmod 600 /etc/netplan/00-installer-config.yaml`  
**Aprendizaje:** En Linux los archivos de configuración sensibles deben tener permisos restrictivos. `600` significa que solo el dueño puede leer y escribir.

---

### Error 4 — IP dinámica en VMs clonadas
**Qué pasó:** Al clonar VM1 para crear VM2 y VM3, ambas arrancaron con la misma IP `10.0.2.15`, generando conflicto de red.  
**Causa:** El clon copia exactamente la configuración de red de la VM original.  
**Solución:** Entrar a cada VM clonada directo desde la ventana de VirtualBox (no por SSH) y editar el netplan cambiando la IP antes de intentar conectarse por SSH.  
**Aprendizaje:** Al clonar VMs siempre hay que cambiar inmediatamente la IP y la MAC del adaptador de red para evitar conflictos.

---

### Error 5 — SSH colgado al conectar a VM2
**Qué pasó:** El comando `ssh -p 2216 frank@127.0.0.1` quedaba colgado sin respuesta.  
**Causa:** VM2 tenía la misma IP que VM1 (`10.0.2.15`), por lo que el port forwarding no sabía a cuál VM enviar la conexión.  
**Solución:** Cambiar primero la IP de VM2 a `10.0.2.16` directamente desde la consola de VirtualBox.  
**Aprendizaje:** El port forwarding de VirtualBox funciona por IP de destino. Si dos VMs tienen la misma IP, el tráfico es ambiguo.

---

### Error 6 — VMs no se comunicaban entre sí (Error 113)
**Qué pasó:** La API en VM2 no podía conectarse a MariaDB en VM1. Error: `Can't connect to MySQL server on '10.0.2.15:3306' (113 - No route to host)`.  
**Causa:** Con el adaptador NAT las VMs están aisladas entre sí — solo pueden salir a internet pero no hablarse directamente.  
**Solución:** Agregar un segundo adaptador de red en modo **Red Interna** (`intnet`) a las 3 VMs y asignarles IPs en el rango `192.168.56.x`.  
**Aprendizaje:** En VirtualBox, NAT no permite comunicación entre VMs. Para eso se necesita Red Interna o Red Solo-Anfitrión. La arquitectura final usa dos adaptadores: NAT para SSH desde el host y Red Interna para comunicación inter-VM.

---

### Error 7 — UnboundLocalError: local variable 'cursor'
**Qué pasó:** La API devolvía error interno al intentar grabar un alumno.  
**Causa:** En el código Python, si la conexión a la base de datos fallaba antes de crear el `cursor`, el bloque `finally` intentaba cerrar `cursor` que nunca había sido asignado.  
**Solución:** Inicializar `conn = None` y `cursor = None` antes del bloque `try`, y verificar antes de cerrar: `if cursor: cursor.close()`.  
**Aprendizaje:** En Python siempre inicializar las variables antes de un bloque `try/finally`. El `finally` se ejecuta siempre, incluso si el `try` falla a mitad de camino.

---

### Error 8 — Dirección IP cortada en YAML (malformed address)
**Qué pasó:** Al agregar el adaptador `enp0s8`, netplan dio error `malformed address '192.168.56.10/24'`.  
**Causa:** Al pegar la IP desde el chat, se cortó en dos líneas quedando `192.168.` en una y `.56.10/24` en otra.  
**Solución:** Escribir la IP manualmente en lugar de pegarla.  
**Aprendizaje:** Al trabajar con terminales dentro de VirtualBox, es mejor escribir manualmente las IPs para evitar problemas de formato al pegar texto.

---

## Arquitectura Final

```
┌─────────────────────────────────────────────────┐
│                  PC HOST                        │
│                                                 │
│  Navegador → localhost:8080/Sistema             │
│                                                 │
│  ┌──────────────────────────────────────────┐   │
│  │           VirtualBox                     │   │
│  │                                          │   │
│  │  ┌─────────┐  ┌─────────┐  ┌──────────┐  │   │
│  │  │   VM1   │  │   VM2   │  │   VM3    │  │   │
│  │  │MariaDB  │  │  Flask  │  │ Apache   │  │   │
│  │  │.56.10   │◄─│.56.11   │◄─│.56.12    │  │   │
│  │  │:3306    │  │:3454    │  │:8080     │  │   │
│  │  └─────────┘  └─────────┘  └──────────┘  │   │
│  │       Red Interna (intnet) 192.168.56.x  │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

## Tecnologías Utilizadas

- **Virtualización:** Oracle VirtualBox
- **Sistema Operativo:** Ubuntu Server 22.04 LTS
- **Base de Datos:** MariaDB 10.6
- **Backend:** Python 3 + Flask + mysql-connector-python
- **Frontend:** HTML5 + CSS3 + JavaScript (Fetch API)
- **Servidor Web:** Apache2
- **Acceso Remoto:** SSH con port forwarding
- **Configuración de Red:** Netplan (YAML)
