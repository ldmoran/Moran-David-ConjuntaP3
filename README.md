# inventrack-k8s - David Moran

Manifiestos de Kubernetes para el despliegue de **InvenTrack** (backend Node.js/Express, frontend React/Vite servido con Nginx, base de datos MySQL) en el namespace `inventrack-prod`.

Repositorio de la aplicación: https://github.com/agcudco/conjunta-desarrollo-seguro

## Contenido

| Archivo | Recurso |
|---|---|
| `00-namespace.yaml` | Namespace `inventrack-prod` |
| `01-secret.example.yaml` | Plantilla de Secret (JWT_SECRET, DB_PASSWORD, GROQ_API_KEY) — **no contiene valores reales** |
| `02-configmap.yaml` | Variables de entorno no sensibles del backend |
| `03-mysql-pvc.yaml` | PersistentVolumeClaim para los datos de MySQL |
| `04-mysql-init-configmap.yaml` | Script `init.sql` montado en `/docker-entrypoint-initdb.d` |
| `05-mysql-deployment.yaml` / `06-mysql-service.yaml` | Deployment y Service de MySQL |
| `07-uploads-pvc.yaml` | PVC para los archivos subidos por Multer |
| `08-backend-deployment.yaml` / `09-backend-service.yaml` | Deployment y Service del backend |
| `10-frontend-deployment.yaml` / `11-frontend-service.yaml` | Deployment y Service del frontend |
| `12-ingress.yaml` | Ingress con host `conjunta3p.espe.edu.ec` |

## Antes de desplegar: crear el Secret real

`01-secret.example.yaml` es solo una plantilla y está excluido de git (ver `.gitignore`) para no exponer credenciales en un repositorio público. Genera el Secret real localmente, sin commitearlo:

```bash
kubectl create namespace inventrack-prod

kubectl create secret generic inventrack-secrets \
  --namespace inventrack-prod \
  --from-literal=DB_PASSWORD='TU_PASSWORD_REAL' \
  --from-literal=JWT_SECRET='TU_JWT_SECRET_REAL' \
  --from-literal=GROQ_API_KEY='TU_GROQ_API_KEY_REAL'
```

## Despliegue

```bash
kubectl apply -f 00-namespace.yaml
# crear el secret real (paso anterior) antes de continuar
kubectl apply -f 02-configmap.yaml
kubectl apply -f 03-mysql-pvc.yaml
kubectl apply -f 04-mysql-init-configmap.yaml
kubectl apply -f 05-mysql-deployment.yaml
kubectl apply -f 06-mysql-service.yaml
kubectl apply -f 07-uploads-pvc.yaml
kubectl apply -f 08-backend-deployment.yaml
kubectl apply -f 09-backend-service.yaml
kubectl apply -f 10-frontend-deployment.yaml
kubectl apply -f 11-frontend-service.yaml
kubectl apply -f 12-ingress.yaml
```

Requiere un Ingress Controller nginx instalado en el cluster:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.3/deploy/static/provider/cloud/deploy.yaml
```

## Resolución del dominio (entorno de prueba)

`conjunta3p.espe.edu.ec` no está delegado a este cluster de prueba, por lo que la resolución se fuerza localmente editando el archivo hosts de cada máquina cliente.

**En la máquina Windows que corre el cluster** (`C:\Windows\System32\drivers\etc\hosts`):
```
127.0.0.1 conjunta3p.espe.edu.ec
```

**En una VM de Kali (VirtualBox) usada para el pentesting**, `127.0.0.1` apunta a la propia VM, no a Windows. Con el adaptador de red de la VM en modo **NAT** (el modo por defecto de VirtualBox), la IP fija que VirtualBox asigna al host es siempre `10.0.2.2`. En `/etc/hosts` de Kali:
```
10.0.2.2 conjunta3p.espe.edu.ec
```
(Si el adaptador está en modo *Host-only* o *Bridged* en vez de NAT, usar la IP del host en esa red en lugar de `10.0.2.2`.)

En Docker Desktop (Kubernetes local), el Service `ingress-nginx-controller` expone `EXTERNAL-IP: localhost`, por lo que el tráfico a `127.0.0.1:80` llega directamente al Ingress Controller y este enruta según el header `Host` a los Services de frontend o backend.

## Verificación

```bash
kubectl get all -n inventrack-prod
kubectl get ingress -n inventrack-prod
```
