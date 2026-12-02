# Taller. Integración de una aplicación web con Oracle Autonomous Database, Python y Docker Karol Lizeth Rodriguez Gutierrez 

**Caso:** EcoRed Circular | **Nivel:** segundo semestre de Ingeniería de Software | **Duración estimada:** 2 horas, con herramientas instaladas.

<img width="596" height="335" alt="image" src="https://github.com/user-attachments/assets/81c05566-e194-4b17-85a2-442086d700bf" />

## Objetivo

Registrar y consultar empresas y materiales desde una aplicación web conectada a Oracle Autonomous Database, probarla desde VS Code y ejecutarla en Docker Desktop.

## Arquitectura

```mermaid
flowchart TD
    U[Navegador] --> F[Frontend HTML CSS JavaScript]
    subgraph Aplicación / contenedor Docker
        F --> B[Backend Python Flask]
    end
    B -->|TLS| O[(Oracle Autonomous Database)]
```

Frontend base: [EcoRed estática](https://github.com/adanbeltran/ecored-estatica). El frontend y backend se ejecutan juntos; la base de datos permanece en OCI. La pantalla de acceso es una simulación: usa datos ficticios.

## Requisitos

- Cuenta OCI con acceso a Autonomous Database.
- Windows, VS Code, Git, Python 3.12, Docker Desktop e Internet.
- Repositorio `ecored-oracle` publicado por el docente.

## Fase 1. Crear la base de datos en Oracle Cloud

### Paso 1.1. Crear la instancia Autonomous Database

1. Ingresa a https://cloud.oracle.com/ y busca **Autonomous Database** (también puede aparecer como Autonomous AI Database).
2. Selecciona **Create Autonomous Database** y el compartimento de trabajo.
3. Configura:

| Parámetro | Valor |
|---|---|
| Display name | EcoRed |
| Database name | ECORED |
| Workload type | Transaction Processing |
| Deployment | Serverless |
| Always Free | Activar si está disponible |
| Administrator | ADMIN |
| Password | Contraseña propia |

Si Always Free no está disponible en la región principal de la cuenta, utiliza una instancia proporcionada por el docente. No contrates recursos de pago sin autorización.

### Paso 1.2. Configurar el acceso a la base de datos

Durante la creación, o posteriormente desde **Network / Edit** o **More actions / Update network access**:

1. Selecciona **Secure access from allowed IPs and VCNs only**.
2. Desactiva **Require mutual TLS (mTLS) authentication**, o habilita TLS sin wallet.
4. Crea la instancia o guarda los cambios. Cuando el estado sea **Available**, verifica que el acceso por TLS esté habilitado y que la lista de acceso esté activa.

> 🎥 **Video de apoyo:** Creación Oracle Autonomous Database.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/aa692b26fb5541aa9f5384c66d478923)


### Paso 1.3. Crear el usuario de la aplicación

En la instancia selecciona **Database Actions > SQL**. Ingresa como ADMIN. Ejecuta las siguientes sentencias con **Run Script** (reemplaza la contraseña de ejemplo por una propia, robusta, sin espacios, comillas, # ni $ para facilitar la configuración del taller):

```sql
CREATE USER ecored IDENTIFIED BY "REEMPLAZAR_CONTRASENA";
GRANT CREATE SESSION, CREATE TABLE TO ecored;
ALTER USER ecored QUOTA 20M ON DATA;
```

ADMIN se utiliza solamente para preparar el usuario y sus permisos. ECORED será propietario de sus tablas y el usuario de conexión de Python.

### Paso 1.4. Habilitar el acceso web de ECORED

Sin cerrar la sesión de ADMIN, abre **Administration > Database Users** en Database Actions. Localiza ECORED, edita el usuario, activa **Web Access** y guarda. Verifica que aparezca **REST Enabled** y copia la URL de acceso que aparece en la tarjeta del usuario.

> 🎥 **Video de apoyo:** Creación Usuario Ecored y activar acceso web.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/c318aa37f94a4083a7c1ba9152fd332a)


### Paso 1.5. Conectarse como ECORED

Cierra la sesión de ADMIN. Abre la URL copiada e ingresa con el usuario ECORED y su contraseña. Selecciona **SQL** y ejecuta:

```sql
SELECT USER FROM DUAL;
```

El resultado debe ser `ECORED`. No continúes si aparece `ADMIN`.

### Paso 1.6. Crear las tablas del modelo relacional

Una empresa puede publicar varios materiales. Cada publicación pertenece a una empresa.

```mermaid
erDiagram
    EMPRESAS ||--o{ MATERIALES : publica
    EMPRESAS {
        NUMBER id_empresa PK
        VARCHAR2 nombre
        VARCHAR2 nit UK
        VARCHAR2 ciudad
        VARCHAR2 sector
    }
    MATERIALES {
        NUMBER id_material PK
        NUMBER id_empresa FK
        VARCHAR2 tipo_material
        NUMBER cantidad
        VARCHAR2 unidad
        VARCHAR2 ubicacion
    }
```

En la hoja SQL de ECORED, ejecuta el siguiente script con **Run Script**. Las tablas se crearán en su propio esquema.

```sql
CREATE TABLE empresas (
    id_empresa NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR2(120 CHAR) NOT NULL,
    nit VARCHAR2(30 CHAR) NOT NULL UNIQUE,
    ciudad VARCHAR2(80 CHAR) NOT NULL,
    sector VARCHAR2(80 CHAR) NOT NULL
);

CREATE TABLE materiales (
    id_material NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_empresa NUMBER NOT NULL,
    tipo_material VARCHAR2(80 CHAR) NOT NULL,
    cantidad NUMBER NOT NULL CHECK (cantidad > 0),
    unidad VARCHAR2(30 CHAR) NOT NULL,
    ubicacion VARCHAR2(120 CHAR) NOT NULL,
    CONSTRAINT fk_material_empresa FOREIGN KEY (id_empresa)
        REFERENCES empresas (id_empresa)
);
```

Las claves primarias identifican los registros. La clave foránea garantiza que cada material pertenezca a una empresa existente. Oracle genera los identificadores automáticamente.

### Paso 1.7. Verificar las tablas

```sql
SELECT * FROM empresas;
SELECT * FROM materiales;
```

Al principio estarán vacías. Comprueba también que pertenecen al usuario conectado:

```sql
SELECT table_name FROM user_tables
WHERE table_name IN ('EMPRESAS', 'MATERIALES');
```

> 🎥 **Video de apoyo:** Login con usuario ECORED y Creación de tablas.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/4d4c8fd35ecb4fa19491d29dca44240f)

## Fase 2. Clonar el código fuente
<img width="1562" height="870" alt="image" src="https://github.com/user-attachments/assets/caebede5-8a90-4e57-bc75-087adc188bde" />


### Paso 2.1. Clonar el repositorio

En PowerShell (terminal de VS Code), una vez publicado por el docente:

```powershell
git clone https://github.com/adanbeltran/ecored-oracle.git
cd ecored-oracle
code .
```
<img width="1903" height="1002" alt="image" src="https://github.com/user-attachments/assets/96747de4-1a46-4a21-9ef2-79178f9ecfe3" />


### Paso 2.2. Identificar los archivos

```text
ecored-oracle/
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── .dockerignore
```

`frontend/` contiene la interfaz; `app.py` contiene el backend; `requirements.txt` contiene las dependencias. No se requiere programar el frontend ni el backend.
<img width="1796" height="537" alt="image" src="https://github.com/user-attachments/assets/b1a40edc-326d-4144-8b4c-a6f755b6be44" />


## Fase 3. Configurar la conexión a Oracle
<img width="940" height="950" alt="image" src="https://github.com/user-attachments/assets/2350eb12-2e17-48b5-9c01-9b205713dc97" />
<img width="952" height="945" alt="image" src="https://github.com/user-attachments/assets/e32656b0-b8f8-4171-85b0-779103c024e6" />
<img width="950" height="314" alt="image" src="https://github.com/user-attachments/assets/5146c485-9f05-49e0-8a4f-54ddb3dcf98c" />




### Paso 3.1. Obtener la cadena de conexión

En la instancia de OCI, selecciona **Database connection**. En **TLS authentication**, selecciona **TLS** (no Mutual TLS). Copia la cadena completa del servicio `ecored_low` (o el servicio LOW mostrado por OCI), sin el nombre del alias ni el signo igual que lo separa del descriptor. Debe ser el descriptor que empieza por `(description=`. No necesitas descargar un wallet.
<img width="942" height="914" alt="image" src="https://github.com/user-attachments/assets/03778b58-ef6a-4fc8-8dbe-a41fee52cc40" />


### Paso 3.2. Crear el archivo de variables de entorno

```powershell
Copy-Item .env.example .env
```
<img width="955" height="938" alt="image" src="https://github.com/user-attachments/assets/0d446ebb-e3dd-453d-98ad-cec83c7e09bd" />


Abre `.env` y reemplaza los valores de ejemplo:

```dotenv
DB_USER=ECORED
DB_PASSWORD=REEMPLAZAR
DB_DSN=REEMPLAZAR_CON_CADENA_TLS
```
<img width="1919" height="513" alt="image" src="https://github.com/user-attachments/assets/120519f2-c03d-45ba-a345-c1ad7d3a07ff" />


Pega el descriptor TLS completo en una sola línea y sin comillas externas. Usa la contraseña del usuario ECORED, no la de ADMIN. No publiques `.env` ni lo muestres en el video.

## Fase 4. Ejecutar y probar desde VS Code

### Paso 4.1. Instalar las dependencias

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```
<img width="1919" height="1024" alt="image" src="https://github.com/user-attachments/assets/5ec9757a-1a46-4bc5-b4f3-b366689dc0de" />
<img width="1897" height="259" alt="image" src="https://github.com/user-attachments/assets/bb24be60-09a7-45cd-a661-3e65b6930400" />



### Paso 4.2. Ejecutar el backend

```powershell
.\.venv\Scripts\python.exe app.py
```
<img width="1919" height="995" alt="image" src="https://github.com/user-attachments/assets/79bb28f8-5c96-40df-8a2a-fd01d4565650" />


Abre http://localhost:5000/api/estado. El resultado esperado es:

```json
{"esquema":"ECORED","estado":"ok"}
```
<img width="1919" height="135" alt="image" src="https://github.com/user-attachments/assets/eebe4aeb-3ec4-4049-97f9-4768cb78068a" />


Si falla, verifica la IP autorizada, el estado Available, la cadena TLS y las credenciales.

### Paso 4.3. Registrar una empresa

Abre http://localhost:5000, utiliza el acceso simulado y registra:

| Campo | Valor |
|---|---|
| Nombre | Reciclar Bogotá |
| NIT | 900123456-1 |
| Ciudad | Bogotá |
| Sector | Reciclaje |
<img width="1919" height="990" alt="image" src="https://github.com/user-attachments/assets/e2bbb9fc-cfda-4f44-868c-1ead1d1b0e9e" />
<img width="1919" height="939" alt="image" src="https://github.com/user-attachments/assets/e59e062b-953e-43e0-aa5e-26d2df2323df" />


Pulsa **Guardar empresa**.

### Paso 4.4. Registrar un material

En Materiales registra:

| Campo | Valor |
|---|---|
| Empresa | Reciclar Bogotá |
| Tipo de material | Cartón |
| Cantidad | 80 |
| Unidad | kg |
| Ubicación | Bodega principal |

Pulsa **Guardar publicación**.
<img width="1913" height="984" alt="image" src="https://github.com/user-attachments/assets/4fb28fb9-d43c-40ca-b0d7-b82a710d907f" />


### Paso 4.5. Verificar la información en Oracle

En Database Actions, ingresa con ECORED y ejecuta:

```sql
SELECT * FROM empresas;
SELECT * FROM materiales;
```
<img width="1732" height="908" alt="image" src="https://github.com/user-attachments/assets/6b578802-6813-4013-8f1d-c67e93d1b343" />
<img width="1822" height="946" alt="image" src="https://github.com/user-attachments/assets/b1d34be6-c77b-4968-8fcb-87344d89be20" />



Comprueba la relación entre ambas tablas:

```sql
SELECT e.nombre, m.tipo_material, m.cantidad, m.unidad
FROM empresas e
JOIN materiales m ON e.id_empresa = m.id_empresa;
```

Detén el backend con `Ctrl+C`.

## Fase 5. Construir y ejecutar el contenedor Docker

### Paso 5.1. Crear el Dockerfile

En la carpeta principal crea un archivo `Dockerfile` sin extensión:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
COPY frontend/ frontend/
EXPOSE 5000
CMD ["python", "app.py"]
```

`FROM` selecciona Python, `WORKDIR` establece la carpeta de trabajo, `COPY` copia archivos, `RUN` instala dependencias, `EXPOSE` documenta el puerto y `CMD` inicia el backend.
<img width="961" height="766" alt="image" src="https://github.com/user-attachments/assets/f86247b2-7ed0-41ee-a23d-6ac06abb0f20" />


### Paso 5.2. Construir la imagen

Abre Docker Desktop y ejecuta en la terminal:

```powershell
docker build -t ecored-oracle:v1 .
docker images
```

En **Images** comprueba que aparezca `ecored-oracle:v1`.
<img width="1816" height="999" alt="image" src="https://github.com/user-attachments/assets/9a187eb8-cfed-4758-87e8-f1f7bd2b59ce" />


### Paso 5.3. Ejecutar el contenedor

```powershell
docker run -d --name ecored-container -p 127.0.0.1:8080:5000 --env-file .env ecored-oracle:v1
```

`-p` conecta el puerto 8080 local con el 5000 del contenedor. `--env-file` proporciona las variables de conexión sin incorporarlas a la imagen. En Docker Desktop selecciona **Containers** y comprueba el estado del contenedor.
<img width="1919" height="1030" alt="image" src="https://github.com/user-attachments/assets/812f2937-081f-4b5d-8e02-ee42bac160f8" />


### Paso 5.4. Probar la aplicación

Abre http://localhost:8080. Ingresa con el acceso simulado, comprueba los registros existentes y registra otra empresa y otro material. Verifica los nuevos datos en Oracle con las consultas del paso 4.5.

### Paso 5.5. Comprobar la persistencia de los datos

```powershell
docker stop ecored-container
docker start ecored-container
```

Vuelve a abrir http://localhost:8080 y comprueba que los registros continúan disponibles.
<img width="1800" height="959" alt="image" src="https://github.com/user-attachments/assets/8b288d3a-2bb3-4c20-bd20-cd2ca84ff4e1" />
<img width="1595" height="999" alt="image" src="https://github.com/user-attachments/assets/cb65a9ac-bb5c-4e07-bb12-50ca1ccf5176" />
<img width="1835" height="989" alt="image" src="https://github.com/user-attachments/assets/7440e630-b41f-45e6-94dd-789bdf5a23d7" />




## Reto y entregable

Graba un video de máximo cinco minutos mostrando las tablas, la prueba desde VS Code, el Dockerfile, la imagen y el contenedor en Docker Desktop, y el registro de una nueva empresa y un material con su verificación en Oracle. Explica por qué los registros permanecen al reiniciar el contenedor y cómo se relacionan las tablas. No muestres credenciales.

## Referencias

- [Crear una instancia Autonomous Database](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-provision.html)
- [Configurar acceso TLS](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/support-tls-mtls-authentication.html)
- [Conectar Python sin wallet](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/connecting-python-tls.html)
- [Crear usuarios de base de datos](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/manage-users-create.html)
- [Habilitar Database Actions para usuarios de base de datos](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/connect-database-actions.html)
