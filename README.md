# 🚀 Hadoop en Docker (Mac M4)

Este proyecto levanta un clúster básico de **Hadoop 3.3.6** usando Docker Compose.  
Incluye **HDFS** y **YARN**, con servicios de NameNode, DataNode, ResourceManager, NodeManager y JobHistoryServer.

---

## 📂 Archivos principales del repositorio

- **`docker-compose.yml`**  
  Orquesta los servicios de Hadoop en contenedores:
  - **namenode** → gestiona el HDFS (puerto 9870).  
  - **datanode** → almacena bloques de datos.  
  - **resourcemanager** → gestiona recursos y jobs en YARN (puerto 8088).  
  - **nodemanager** → ejecuta tareas asignadas por YARN.  
  - **historyserver** → muestra historial de jobs completados (puerto 19888).  

- **`core-site.xml`**  
  Configuración básica del sistema de archivos de Hadoop (HDFS).  

- **`hdfs-site.xml`**  
  Configuración de NameNode y DataNode (replicación, directorios, etc.).  

- **`yarn-site.xml`**  
  Configuración del clúster YARN (ResourceManager y NodeManager).  

- **`mapred-site.xml`**  
  Configuración de MapReduce sobre YARN.  

---

## ▶️ Comandos básicos

### Levantar el cluster
```bash
docker compose up -d
