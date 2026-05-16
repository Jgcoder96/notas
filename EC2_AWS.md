# Guía de Configuración de Amazon S3 e IAM

Sigue estos pasos para configurar correctamente el almacenamiento de archivos y los permisos de acceso, diferenciando entre tu entorno local y el servidor de producción.

---

## 1. Configuración del Bucket en Amazon S3

1. **Creación:** Ve a la consola de **S3** > **Create bucket**.
2. **Nombre:** Asígnale un nombre único a nivel global (ej: `nombre-app-storage-2024`).
3. **CORS (Cross-Origin Resource Sharing):** Esto permite que tu aplicación (desde el navegador o el servidor) tenga permiso para subir o leer archivos.
   - Ve a la pestaña **Permissions**.
   - Busca la sección **Cross-origin resource sharing (CORS)** y haz clic en **Edit**.
   - Pega el siguiente código JSON:

```json
[
    {
        "AllowedHeaders": ["*"],
        "AllowedMethods": ["GET", "PUT", "POST", "DELETE"],
        "AllowedOrigins": ["*"],
        "ExposeHeaders": ["ETag"]
    }
]
```
## 2. Configuración de Seguridad (IAM)

Para que tu aplicación pueda interactuar con el Bucket de S3, debemos gestionar los permisos de forma distinta según el entorno.

### A. Entorno de Desarrollo (Tu PC Local)
Dado que tu computadora personal es externa a AWS, necesitas credenciales físicas para identificarte.

1. **Crear un Usuario IAM:**
   - Ve a la consola de **IAM** -> **Users** -> **Create user**.
   - Asigna un nombre descriptivo (ej: `usuario-desarrollo-s3`).
2. **Asignar Permisos:**
   - En el paso de permisos, selecciona **Attach policies directly**.
   - Busca y selecciona la política: `AmazonS3FullAccess`. 
   - *(Nota: Para mayor seguridad en el futuro, puedes crear una política que solo dé acceso a tu bucket específico).*
3. **Obtener las Credenciales:**
   - Una vez creado el usuario, selecciónalo y ve a la pestaña **Security credentials**.
   - Busca la sección **Access keys** y haz clic en **Create access key**.
   - Selecciona el caso de uso **Local code**.
   - AWS generará un **Access Key ID** y un **Secret Access Key**. Cópialos inmediatamente o descarga el archivo `.csv`.
4. **Configuración en Node.js:**
   - En la raíz de tu proyecto, crea un archivo `.env` (asegúrate de que esté incluido en tu `.gitignore`).
   - Define las variables de la siguiente manera:

```env
AWS_ACCESS_KEY_ID=tu_access_key_aqui
AWS_SECRET_ACCESS_KEY=tu_secret_key_aqui
AWS_REGION=us-east-1
AWS_BUCKET_NAME=nombre-de-tu-bucket
```

### B. Configuración en el Servidor EC2 (Entorno de Producción)

**Regla de Seguridad:** Nunca guardes el archivo `.env` con las llaves (`Access Keys`) dentro del servidor. En su lugar, utilizaremos un **IAM Role**. Esto permite que la instancia de EC2 tenga permisos "nativos" para hablar con S3 sin necesidad de contraseñas guardadas en el disco duro.

#### 1. Crear el IAM Role
1. Ve a la consola de **IAM** -> **Roles** -> **Create role**.
2. **Trusted entity type (Tipo de entidad de confianza):** Selecciona `AWS Service`.
3. **Service or use case:** Selecciona `EC2`.
4. **Add permissions:** 
   - Busca en el filtro: `AmazonS3FullAccess`.
   - Marca la casilla de la política y dale a **Next**.
5. **Role name:** Asigna el nombre `Rol-EC2-S3-Acceso`.
6. Haz clic en **Create role**.

#### 2. Asignar el Rol a la Instancia EC2
1. Ve a la consola de **EC2** -> **Instances**.
2. Selecciona la instancia que tiene tu aplicación desplegada.
3. Haz clic en el botón **Actions** (Acciones) -> **Security** (Seguridad) -> **Modify IAM Role**.
4. En el desplegable, busca y selecciona el rol que acabas de crear: `Rol-EC2-S3-Acceso`.
5. Haz clic en **Update IAM role**.

---
> **💡 ¿Por qué hacemos esto?**
> Al asignar un Rol, el SDK de AWS en tu código (Node.js/Python) detectará automáticamente los permisos del servidor. No necesitas configurar nada en el código; simplemente elimina las líneas de `AWS_ACCESS_KEY` y `AWS_SECRET` de tu configuración de producción y la aplicación funcionará de forma transparente y segura.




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

# Guía de Instalación de Docker y Docker Compose en Amazon Linux (EC2)

Sigue estos pasos para preparar tu servidor y poder desplegar aplicaciones utilizando contenedores.

---

## 1. Instalación y Configuración de Docker

Primero, actualizaremos el sistema e instalaremos el motor de Docker.

1. **Actualizar el sistema operativo:**
   ```bash
   sudo yum update -y
   ```
2. **Instalar Docker:**
   ```bash
   sudo yum install docker -y
   ```
3. **Iniciar el servicio de Docker:**
   ```bash
   sudo service docker start
   ```
4. **Configurar inicio automático**
   ```bash
   sudo systemctl enable docker
   ```

## 2. Gestión de Permisos de Usuario

Para poder ejecutar comandos de Docker sin necesidad de usar sudo constantemente, añadiremos tu usuario al grupo de Docker.

1. **Agregar el usuario actual al grupo docker:**
   ```bash
   sudo usermod -aG docker ec2-user
   ```
2. **Aplicar los cambios de grupo:**
   ```bash
   newgrp docker
   ```

## 3. Instalación de Docker Compose

Docker Compose te permitirá gestionar múltiples contenedores mediante un solo archivo de configuración.

1. **Descargar la última versión estable:**
   ```bash
   sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   ```
2. **Asignar permisos de ejecución:**
   ```bash
   sudo chmod +x /usr/local/bin/docker-compose
   ```
3. **Verificar la instalación:**
   ```bash
   docker-compose --version
   ```
## 4. Preparación del Proyecto

Ahora que el entorno está listo, crea el directorio para tu aplicación.

1. **Crear carpeta del proyecto:**
   ```bash
   mkdir mi-proyecto
   ```
2. **Entrar en la carpeta:**
   ```bash
   cd mi-proyecto
   ```
3. **Crear y configurar el archivo de despliegue:**
   ```bash
   nano docker-compose.yml
   ```
