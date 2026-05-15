# Guía de Configuración de Infraestructura de Red en AWS (VPC)

Sigue estos pasos detallados para configurar el entorno de red necesario antes de desplegar tu instancia EC2.

## 1. Crear la VPC (Virtual Private Cloud)
1. Ve al servicio de **VPC** en la consola de AWS.
2. Haz clic en **Create VPC**.
3. Selecciona **VPC only**.
4. **Nombre:** `teg-vpc` (o el nombre de tu preferencia).
5. **Bloque CIDR IPv4:** `10.0.0.0/24`.
6. Haz clic en **Create VPC**.

## 2. Configurar las Subredes (Subnets)
Debes crear dos subredes dentro de tu nueva VPC:

### A. Subred Pública
1. Ve a **Subnets** -> **Create subnet**.
2. **VPC ID:** Selecciona `teg-vpc`.
3. **Subnet name:** `teg-subred-publica`.
4. **Availability Zone:** Elige una (ej. `us-east-1a`).
5. **IPv4 CIDR block:** `10.0.0.0/26`.

### B. Subred Privada
1. Haz clic en **Add new subnet**.
2. **Subnet name:** `teg-subred-privada`.
3. **Availability Zone:** La misma que elegiste arriba (preferiblemente).
4. **IPv4 CIDR block:** `10.0.0.64/26`.
5. Haz clic en **Create subnet**.

## 3. Configurar el Acceso a Internet (Internet Gateway)
1. Ve a **Internet Gateways** -> **Create internet gateway**.
2. **Nombre:** `teg-gateway`.
3. Una vez creado, selecciona el IGW, ve a **Actions** -> **Attach to VPC**.
4. Selecciona `teg-vpc` y haz clic en **Attach**.

## 4. Configuración de Tablas de Rutas (Route Tables)

### A. Ruta Pública (Acceso a Internet)
1. Ve a **Route Tables** -> **Create route table**.
2. **Nombre:** `teg-tabla-de-ruta-publica`.
3. **VPC:** `teg-vpc`.
4. Tras crearla, selecciona la tabla y ve a la pestaña **Routes** -> **Edit routes**.
   - Haz clic en **Add route**.
   - **Destination:** `0.0.0.0/0`.
   - **Target:** `Internet Gateway` -> Selecciona `teg-gateway`.
5. Ve a la pestaña **Subnet associations** -> **Edit subnet associations**.
   - Selecciona la `Subred-Publica` y guarda los cambios.

### B. Ruta Privada (Aislada)
1. Crea otra tabla llamada `teg-tabla-de-ruta-privada` asociada a la misma VPC.
2. **Importante:** En la pestaña **Routes**, asegúrate de que solo exista la ruta local (`10.0.0.0/24`). No añadas salida a internet.
3. Ve a **Subnet associations** -> **Edit subnet associations**.
   - Selecciona la `Subred-Privada` y guarda los cambios.

## 5. Automatización de IPs Públicas
Para facilitar el acceso a tus instancias en la subred pública:
1. Ve a **Subnets** y selecciona `Subred-Publica`.
2. Ve a **Actions** -> **Edit subnet settings**.
3. En la sección **Auto-assign IP settings**, marca la casilla: 
   - `Enable auto-assign public IPv4 address`.
4. Baja y haz clic en **Save**.

---
**Nota:** Ahora tu red está lista. Al lanzar tu instancia EC2, asegúrate de colocarla en la `Subred-Publica` para que sea accesible desde el exterior.

# Guía de Lanzamiento y Configuración de Instancia EC2

Una vez configurada la red, sigue estos pasos para desplegar el servidor donde se ejecutará tu aplicación.

## 1. Selección de Imagen (AMI)
1. En el panel de EC2, haz clic en **Launch Instance**.
2. **Nombre:** `Servidor-App-Produccion`.
3. **Application and OS Images (AMI):** 
   - Selecciona **Ubuntu** (Recomendado: Ubuntu Server 22.04 LTS) o **Amazon Linux 2023**.
   - Asegúrate de que diga "Free tier eligible" si estás usando la capa gratuita.

## 2. Tipo de Instancia
1. **Instance type:** Selecciona `t2.micro` (o `t3.micro` dependiendo de tu región).
   - Estas instancias son ideales para aplicaciones ligeras y califican para la capa gratuita.

## 3. Par de Claves (Key Pair)
1. **Key pair name:** Selecciona una llave existente o haz clic en **Create new key pair**.
2. **Formato:** `.pem` (para OpenSSH/Mac/Linux) o `.ppk` (para PuTTY en Windows).
3. **Importante:** Descarga el archivo y guárdalo en un lugar seguro; es la única forma de acceder al servidor.

## 4. Configuración de Red (Network Settings)
Haz clic en **Edit** en la sección de Network Settings:
1. **VPC:** Selecciona la VPC creada anteriormente (`MiProyecto-VPC`).
2. **Subnet:** Selecciona la `Subred-Publica`.
3. **Auto-assign public IP:** Asegúrate de que esté en **Enable**. 
   - *Nota: Esto es vital para que el servidor tenga una dirección accesible desde internet.*

## 5. Configuración del Firewall (Security Group)
Selecciona **Create security group** y configura las siguientes reglas de entrada (Inbound Security Group Rules):

| Tipo | Puerto | Protocolo | Origen (Source) | Descripción |
|------|--------|-----------|-----------------|-------------|
| SSH | 22 | TCP | `0.0.0.0/0`* | Acceso remoto por terminal |
| HTTP | 80 | TCP | `0.0.0.0/0` | Tráfico web estándar |
| HTTPS | 443 | TCP | `0.0.0.0/0` | Tráfico web seguro |
| MQTT | 1883 | TCP | `0.0.0.0/0` | Comunicación IoT |
| PostgreSQL| 5432 | TCP | `0.0.0.0/0`* | Acceso a base de datos |

> **Seguridad:** *Para producción, se recomienda cambiar el origen de SSH (22) y PostgreSQL (5432) a tu IP específica (`My IP`) en lugar de `0.0.0.0/0` para evitar ataques de fuerza bruta.*

## 6. Almacenamiento (Storage)
1. Por defecto, verás **8 GB** o **20 GB** de tipo **gp3**. 
2. Puedes aumentarlo según tus necesidades (la capa gratuita permite hasta 30 GB).

## 7. Lanzar Instancia
1. Revisa el resumen en el panel derecho.
2. Haz clic en **Launch Instance**.
3. Ve a **View all instances** y espera a que el estado cambie a "Running".

---
**Resultado:** Ahora puedes conectarte a tu instancia mediante SSH usando la IP pública que AWS le ha asignado automáticamente.


**1. Actualización del sistema operativo:**
```
sudo yum update -y
```
**2. Instala Docker:**
```
sudo yum install docker -y
```
**3. Inicia el servicio de Docker:**
```
sudo service docker start
```
**4. Habilita Docker para que inicie si reinicias el servidor:
```
sudo systemctl enable docker
```
**5. Importante: Agrega el usuario ec2-user al grupo de Docker (para no usar sudo siempre):**
```
sudo usermod -aG docker ec2-user
```
**6**
```
newgrp docker
```
7. instalar docker compose
```
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
**8. Permisos al archivo**
```
sudo chmod +x /usr/local/bin/docker-compose
```
9. version docker compose
```
docker-compose --version
```
10. crear carpeta
```
mkdir <nombre>
```
11. Entra en la carpeta
```
cd <nombre>
```
12. Crea y abre el archivo
```
nano docker-compose.yml
```
