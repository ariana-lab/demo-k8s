# Laboratorio de Kubernetes Local con Minikube

Este proyecto demuestra el flujo de trabajo moderno para el despliegue de microservicios, desde la creación de una API en Node.js hasta su orquestación en un cluster de Kubernetes.

## Flujo Completo del Proyecto
1. **Desarrollo:** Creación de una API simple usando Node.js y Express.
2. **Contenerización:** Escritura de un `Dockerfile` usando una imagen ligera de Alpine para empaquetar la aplicación.
3. **Entorno Local:** Configuración de un cluster de un solo nodo usando **Minikube** y conexión del entorno Docker local al del cluster.
4. **Despliegue (K8s):** Creación de un `Deployment` para manejar réplicas y un `Service` (NodePort) para habilitar el acceso externo.
5. **Escalamiento:** Prueba de resiliencia y escalamiento dinámico a 4 réplicas.

## ¿Qué hace Kubernetes?
Kubernetes (K8s) actúa como el cerebro de la infraestructura. Sus funciones principales en este laboratorio fueron:
* **Orquestación:** Gestionar cuándo y dónde se ejecutan los contenedores.
* **Autocuración (Self-healing):** Si un Pod es eliminado o falla, K8s crea uno nuevo automáticamente para mantener el "estado deseado".
* **Escalamiento Dinámico:** Permite aumentar o disminuir el número de instancias (réplicas) de la app con un solo comando.
* **Balanceo de Carga:** Repartir el tráfico de red de forma equitativa entre todos los Pods disponibles a través del Service.

## ¿Qué cambiaría al ir a la nube?
Al pasar de un entorno local (Minikube) a un proveedor como AWS (EKS), Google Cloud (GKE) o Azure (AKS), los cambios principales serían:
1. **Registry:** La imagen de Docker se subiría a un registro remoto (como Docker Hub o ECR) en lugar de vivir solo en la máquina local.
2. **Service Type:** Se cambiaría `type: NodePort` por `type: LoadBalancer` para que el proveedor de nube asigne una IP pública real y un balanceador de carga profesional.
3. **Persistencia y Seguridad:** Se añadirían capas de certificados SSL/TLS, gestión de secretos y volúmenes de almacenamiento persistente gestionados por la nube.
