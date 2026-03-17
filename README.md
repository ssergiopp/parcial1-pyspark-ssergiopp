# Parcial 1 - Machine Learning con PySpark
**Estudiante:** Sergio  
**Universidad:** Universidad Santo Tomás  
**Materia:** Machine Learning con PySpark y Docker - 2026I  
**Dataset:** FIFA Players (Kaggle)

---

## ¿Cómo ejecutar este proyecto?

### 1. Clonar el repositorio
```bash
git clone https://github.com/ssergiopp/parcial1-pyspark-ssergiopp.git
cd parcial1-pyspark-ssergiopp
```

### 2. Levantar el entorno
```bash
docker-compose up
```

### 3. Abrir Jupyter
Copia el enlace que aparece en la terminal (el que empieza con `http://127.0.0.1:8888/...`) y pégalo en tu navegador.

---

## Explicación del docker-compose.yml

- **version: '3.8'** → Indica la versión del formato de Docker Compose que se usa. Define qué funcionalidades están disponibles.

- **services** → Sección donde se definen los contenedores que se van a ejecutar. En este caso hay un solo servicio llamado `pyspark-jupyter`.

- **image: jupyter/pyspark-notebook:latest** → Es la imagen de Docker que se descarga de Docker Hub. Viene con Python, Jupyter y PySpark preinstalados, lista para usar.

- **container_name: pyspark_parcial1** → El nombre que tendrá el contenedor cuando esté corriendo. Sirve para identificarlo fácilmente.

- **ports: "8888:8888"** → Mapea el puerto 8888 del contenedor al puerto 8888 de tu computador. Así puedes acceder a Jupyter desde tu navegador en `localhost:8888`.

- **volumes** → Conecta carpetas de tu computador con carpetas dentro del contenedor. Esto es importante porque permite que los archivos persistan aunque el contenedor se apague. Sin volumes, todo lo que crees dentro del contenedor se perdería.

- **JUPYTER_ENABLE_LAB=yes** → Variable de entorno que activa JupyterLab (la versión moderna de Jupyter) en lugar de la interfaz clásica.

---

## Estructura del repositorio
```
parcial1-pyspark-ssergiopp/
├── docker-compose.yml
├── data/
│   └── fifa_players.csv
├── notebooks/
│   └── analisis_exploratorio.ipynb
└── README.md
```

---

## Fuente del dataset
FIFA Players Dataset - Kaggle  
[https://www.kaggle.com/datasets](https://www.kaggle.com/datasets)