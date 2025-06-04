
# Wiki del Proyecto: Consulta 01

## Tema: Instalación y creación de bases de datos en MongoDB

---

## 1. Introducción a MongoDB

MongoDB es una base de datos NoSQL orientada a documentos, diseñada para almacenar grandes cantidades de datos en formato BSON (una extensión de JSON). Es ampliamente utilizada en aplicaciones web modernas por su flexibilidad, escalabilidad y rendimiento.

---

## 2. Instalación de MongoDB

### 2.1 Instalación manual en Linux con paquetes `.deb`

Se realizó la instalación de MongoDB utilizando archivos `.deb` descargados previamente:

```bash
sudo dpkg -i mongodb-org-server_8.0.9_amd64.deb
sudo systemctl start mongod.service
sudo systemctl status mongod.service
sudo dpkg -i mongodb-compass_1.46.2_amd64.deb
```

- El primer comando instala el servidor MongoDB.  
- El segundo inicia el servicio `mongod`.  
- El tercero verifica el estado del servicio para confirmar que está activo.  
- El último comando instala MongoDB Compass, la interfaz gráfica para la administración de MongoDB.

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
