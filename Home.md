
# Wiki del Proyecto: Consulta 01

## Tema: Instalación y creación de bases de datos en MongoDB

---

## 1. Introducción a MongoDB

MongoDB es una base de datos NoSQL orientada a documentos, diseñada para almacenar grandes cantidades de datos en formato BSON (una extensión de JSON). Es ampliamente utilizada en aplicaciones web modernas por su flexibilidad, escalabilidad y rendimiento.

---

## 2. Instalación de MongoDB

### 2.1 Requisitos previos

- Sistema operativo (Windows, Linux o macOS)
- Acceso a internet
- Permisos de administrador

### 2.2 Instrucciones de instalación

#### En Linux (Debian/Ubuntu):

```bash
wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
sudo apt update
sudo apt install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
```

> ⚠️ Si usas Ubuntu 20.04, reemplaza `jammy` por `focal`.

#### En macOS (usando Homebrew):

```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb/brew/mongodb-community
```

---

## 3. Creación de una base de datos en MongoDB

1. Abrir la terminal y ejecutar `mongosh` para ingresar al shell de MongoDB.
2. Crear una base de datos:

```javascript
use datos_excel
```

3. Crear una colección e insertar datos:

```javascript
db.registros.insertOne({ año: 2022, nombre: "Ejemplo" })
```

---

## 4. Uso de archivos Excel en MongoDB con Python

Para cargar los datos de los archivos `2022.xlsx` y `2023.xlsx`, se utiliza Python con las librerías `pandas` y `pymongo`.

### 4.1 Script en Python

```python
import pandas as pd
from pymongo import MongoClient

# Conexión a MongoDB
client = MongoClient("mongodb://localhost:27017/")
db = client["datos_excel"]
collection = db["registros"]

# Lectura de archivos Excel
archivos = ["2022.xlsx", "2023.xlsx"]
for archivo in archivos:
    df = pd.read_excel(archivo)
    data = df.to_dict(orient="records")
    collection.insert_many(data)

# Consultas
print("Consulta 1: Total de documentos:")
print(collection.count_documents({}))

print("Consulta 2: Un registro de ejemplo:")
print(collection.find_one())
```

> **Nota:** Asegúrate de que los archivos estén en la misma carpeta que el script o ajusta la ruta.

---

## 5. Consultas en MongoDB

1. Contar documentos:

```javascript
db.registros.countDocuments({})
```

2. Buscar registros específicos (por ejemplo, del año 2022):

```javascript
db.registros.find({ año: 2022 })
```

---

## 6. Bibliografía

- MongoDB Official Docs: https://www.mongodb.com/docs/manual/
- Pandas Library: https://pandas.pydata.org/
- PyMongo Documentation: https://pymongo.readthedocs.io/
- MongoDB Installation Guide: https://www.mongodb.com/docs/manual/installation/

---

## 7. Instalación de dependencias en Python

Para ejecutar correctamente el script que conecta y carga datos a MongoDB desde archivos Excel, es necesario instalar las siguientes librerías:

### Instalar con pip:

```bash
pip3 install pymongo pandas openpyxl
```

> `pymongo`: permite conectar Python con MongoDB.  
> `pandas`: se usa para leer y manipular los datos de Excel.  
> `openpyxl`: permite a pandas leer archivos `.xlsx`.

Asegúrate de tener `pip3` instalado. Si usas un entorno virtual, actívalo antes de instalar los paquetes.
