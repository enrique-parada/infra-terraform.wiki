Esta página explica cómo trabajar con el repositorio `infra-terraform` en el día a día: bootstrap del backend de state, despliegue de `envs/dev` y flujo de cambios seguro.

---

## 1️⃣ Bootstrap – Backend remoto de Terraform

El módulo de `bootstrap` prepara:

- El bucket S3 para el state.
- La tabla DynamoDB para los locks.

Este paso se hace **una sola vez** por cuenta/entorno.

### Pasos

1. Clonar el repo (si no se ha hecho):

   ```bash
   git clone git@github.com:enrique-parada/infra-terraform.git
   cd infra-terraform
   ```

2. Ir a la carpeta `bootstrap`:

   ```bash
   cd bootstrap
   ```

3. Inicializar y aplicar:

   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

   Verás en el plan recursos como:

   - `aws_s3_bucket.tf_state`
   - `aws_dynamodb_table.tf_lock`

4. Confirmar en AWS:

   - En S3 aparecerá el bucket de state (ej. `devops-tf-state-enrique-textapp`).
   - En DynamoDB aparecerá la tabla de locks `devops-tf-locks`.

A partir de aquí, los entornos (`envs/dev`, futuros `envs/stage`, `envs/prod`) pueden reutilizar este backend remoto.

---

## 2️⃣ Despliegue del entorno `dev`

El entorno `dev` crea:

- La **Lambda** con el backend.
- El **API Gateway HTTP**.
- El **bucket S3** para el frontend.

### Pre-requisitos

- Bootstrap aplicado.
- Archivo `artifacts/backend.zip` presente, generado desde el repo `microservice-api` (por ejemplo, ejecutando el script de build allí y copiando el ZIP aquí).

### Pasos

1. Volver a la raíz del repo y entrar a `envs/dev`:

   ```bash
   cd infra-terraform/envs/dev
   ```

2. Inicializar con el backend remoto:

   ```bash
   terraform init
   ```

   Terraform leerá la configuración de backend:

   ```hcl
   terraform {
     backend "s3" {
       bucket         = "devops-tf-state-enrique-textapp"
       key            = "envs/dev/terraform.tfstate"
       region         = "us-east-1"
       dynamodb_table = "devops-tf-locks"
       encrypt        = true
     }
   }
   ```

3. Revisar el plan:

   ```bash
   terraform plan
   ```

   Verás recursos como:

   - `aws_lambda_function` (desde el módulo `lambda_api`).
   - Recursos de `aws_apigatewayv2_*` (desde `api_gateway`).
   - `aws_s3_bucket` del frontend (desde `frontend_s3`).

4. Aplicar:

   ```bash
   terraform apply
   ```

5. Consultar outputs:

   ```bash
   terraform output
   terraform output api_url
   terraform output frontend_website_url
   ```

   - `api_url` → URL base del API Gateway (ej. `https://xxxxx.execute-api.us-east-1.amazonaws.com`).
   - `frontend_website_url` → URL del static website de S3.

Estos valores se utilizan:

- En el frontend (`VITE_API_URL`).
- En la documentación para probar la solución end-to-end.

---

## 3️⃣ Flujo de cambios (Git + Terraform)

Para introducir cambios de forma controlada:

1. Crear una rama de feature:

   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/nueva-feature-infra
   ```

2. Modificar:

   - `bootstrap/` si cambias el backend de state (caso poco frecuente).
   - `envs/dev/` si añades/ajustas recursos del entorno dev.
   - `modules/` si mejoras o reutilizas módulos.

3. Validar localmente (opcional, pero recomendado):

   ```bash
   cd infra-terraform/bootstrap
   terraform fmt
   terraform validate

   cd ../envs/dev
   terraform fmt
   terraform validate
   ```

4. Hacer commit y push:

   ```bash
   git add .
   git commit -m "feat: descripción breve del cambio de infra"
   git push -u origin feature/nueva-feature-infra
   ```

5. Abrir Pull Request → `develop`.

6. Revisar en GitHub:

   - Que el workflow `CI - infra-terraform` esté en verde.
   - Que el workflow de Infracost haya comentado el costo estimado (sin sorpresas).

7. Tras revisión, hacer merge a `develop` y, cuando corresponda, promover a `main`.

---

## 4️⃣ Rollback y recuperación

En caso de problemas con la infraestructura:

- **State de Terraform (S3 con versioning)**:
  - El bucket de state tiene versioning habilitado.
  - Desde la consola de S3 se puede:
    - Examinar versiones anteriores de `terraform.tfstate`.
    - Restaurar una versión conocida.

- **Locks (DynamoDB con PITR)**:
  - Si hay un problema grave en la tabla de locks, se puede:
    - Usar Point-in-time recovery (PITR) para restaurarla a un punto anterior.
  - Normalmente no es necesario, pero está disponible como mecanismo de seguridad.

- **Cambios de infraestructura**:
  - Para cambios delicados:
    - Revisar cuidadosamente el `terraform plan` antes del `apply`.
    - Acompañar cambios con buena descripción en el PR.
    - Evitar cambios masivos de una sola vez.

---

## 5️⃣ Futuras extensiones

El diseño actual permite extender la solución fácilmente:

- Añadir `envs/stage` y `envs/prod` reutilizando:
  - El mismo patrón de módulos.
  - El mismo backend de state (cambiando `key` en el backend).
- Integrar **CloudFront** delante del S3 del frontend para:
  - Mejor latencia global.
  - HTTPS gestionado por ACM.
- Refinar IAM para:
  - Hacer las políticas de Lambda y del usuario Terraform más “least privilege”.
- Añadir más observabilidad:
  - Dashboards de CloudWatch para Lambda y API Gateway.
  - Alarmas básicas (errores 5xx, tiempos de respuesta, etc.).

Esta guía debería servir como referencia para operar y evolucionar la infraestructura manteniendo la coherencia con lo que se implementó en la prueba técnica.
