Esta wiki describe en detalle la infraestructura del proyecto **DevOps Text Toolkit**, gestionada con **Terraform** sobre **AWS** y apoyada por buenas prácticas de **DevOps**, **seguridad** y **FinOps**.

El código de esta infra vive en el repositorio:

- `infra-terraform` → backend remoto de Terraform, Lambda + API Gateway, bucket S3 del frontend.

---

## 🎯 Objetivos de la infraestructura

La infraestructura está diseñada para:

- Proveer una **API serverless** (Lambda + API Gateway HTTP) que expone el backend de análisis de texto.
- Servir el **frontend React** desde un bucket S3 en modo static website.
- Gestionar el **state de Terraform** de forma segura y colaborativa:
  - State remoto en S3 (privado, cifrado, versionado).
  - Locks en DynamoDB (cifrado + point-in-time recovery).
- Integrarse con:
  - **GitHub Actions** para CI.
  - **tfsec** para seguridad de IaC (ejecutado en el pipeline).
  - **Infracost** para visibilidad de costos (orientado a free tier).

La prioridad es una solución:

- **Simple** → pocos componentes, todos conocidos (S3, Lambda, API Gateway, DynamoDB).
- **Barata** → pensada para la **capa gratuita** de AWS.
- **Automatizada** → todo se define como código y se valida en pipelines.

---

## 🗂️ Estructura del repositorio de infra

Referencia rápida de carpetas:

```text
infra-terraform/
├── bootstrap/
│   └── main.tf                 # Backend remoto de Terraform (S3 + DynamoDB)
│
├── envs/
│   └── dev/
│       ├── backend.tf          # Configuración del backend remoto (S3 + DynamoDB)
│       ├── main.tf             # Uso de módulos para Lambda, API Gateway y S3 frontend
│       ├── outputs.tf          # Outputs (api_url, frontend_website_url, etc.)
│       └── variables.tf        # Variables del entorno dev
│
├── modules/
│   ├── lambda_api/             # Módulo para la Lambda del backend
│   ├── api_gateway/            # Módulo para el API Gateway HTTP
│   └── frontend_s3/            # Módulo para el bucket S3 del frontend
│
├── artifacts/
│   └── backend.zip             # ZIP del backend (generado en el repo microservice-api)
│
└── .github/
    └── workflows/
        ├── ci.yml              # CI de Terraform: fmt, validate, tfsec (en pipeline)
        └── infracost.yml       # Infracost: reporte de costo en PR
```

---

## 🔐 Backend remoto de Terraform (resumen)

Definido en `bootstrap/main.tf`:

- Crea un bucket S3 para el **state remoto**:

  ```hcl
  resource "aws_s3_bucket" "tf_state" {
    bucket = "devops-tf-state-enrique-textapp"

    lifecycle {
      prevent_destroy = true
    }

    tags = {
      Name        = "terraform-state"
      Environment = "dev"
      Project     = "devops-text-toolkit"
    }
  }
  ```

- Activa **versioning** y bloqueo de acceso público.
- Crea una tabla DynamoDB para **locks** de Terraform:

  ```hcl
  resource "aws_dynamodb_table" "tf_lock" {
    name         = "devops-tf-locks"
    billing_mode = "PAY_PER_REQUEST"
    hash_key     = "LockID"

    attribute {
      name = "LockID"
      type = "S"
    }
  }
  ```

Más detalles en la página: **Arquitectura de Infra**.

---

## 🧱 Entorno `dev` (resumen)

En `envs/dev` se declara la infraestructura de la aplicación:

- Uso de backend remoto:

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

- Uso de módulos:

  ```hcl
  module "lambda_api" {
    source          = "../../modules/lambda_api"
    function_name   = "devops-text-toolkit-api-dev"
    runtime         = "python3.11"
    handler         = "main.handler"
    lambda_filename = "${path.module}/../artifacts/backend.zip"
    app_env         = "dev"
  }

  module "api_gateway" {
    source                = "../../modules/api_gateway"
    lambda_function_arn   = module.lambda_api.lambda_arn
    lambda_invoke_arn     = module.lambda_api.lambda_invoke_arn
    stage_name            = "dev"
    api_name              = "devops-text-toolkit-api-dev"
  }

  module "frontend_s3" {
    source        = "../../modules/frontend_s3"
    bucket_name   = "devops-text-toolkit-frontend-dev"
    index_document = "index.html"
    error_document = "index.html"
  }
  ```

Los outputs típicos incluyen:

```hcl
output "api_url" {
  value = module.api_gateway.api_url
}

output "frontend_website_url" {
  value = module.frontend_s3.website_url
}
```

---

## 🤖 CI/CD, seguridad y costos (resumen)

- **CI de Terraform** (`ci.yml`):
  - Verifica formato y validez de los archivos `.tf`.
  - Ejecuta análisis de seguridad con tfsec dentro del pipeline.
- **Infracost** (`infracost.yml`):
  - Calcula el costo estimado de `envs/dev` y comenta el diff en los PRs.
  - Se usa para confirmar que la solución se mantiene dentro de la capa gratuita de AWS.

Los detalles están desarrollados en la página: **CI/CD, seguridad y costos**.

---

## 📚 Navegación de la wiki de infra

Páginas relacionadas:

- **Arquitectura de Infra**  
  Diagrama lógico y ejemplos de código de módulos y recursos.

- **CI/CD, seguridad y costos**  
  Detalle de los workflows de GitHub Actions y decisiones de seguridad/costo.

- **Guía de uso y operación**  
  Comandos concretos para bootstrap, despliegue de `envs/dev` y flujo de trabajo de cambios.