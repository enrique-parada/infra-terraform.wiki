Esta página describe la arquitectura de la infraestructura definida en `infra-terraform`, con énfasis en:

- Cómo se organizan los módulos.
- Qué recursos se crean.
- Cómo se conectan backend, frontend e infra de soporte.

---

---

## 🧩 Contexto en la arquitectura

A alto nivel, se tiene el siguiente flujo

```mermaid
graph LR
    %% Estilos
    classDef aws fill:#FF9900,stroke:#232F3E,color:white;
    classDef react fill:#61DAFB,stroke:#20232A,color:black;
    classDef code fill:#3776AB,stroke:#white,color:white;

    subgraph Client ["🖥️ Cliente / Frontend"]
        direction TB
        FE[React App en S3]:::react
    end

    subgraph AWS ["☁️ Infraestructura (Terraform)"]
        GW[API Gateway HTTP]:::aws
        Lambda[AWS Lambda Runtime]:::aws
    end

    subgraph App ["🐍 Microservice-API "]
        direction TB
        Mangum[Mangum Adapter]:::code
        FastAPI[FastAPI App]:::code
        Logic[Lógica de Negocio<br/>Análisis Texto/Pass]:::code
    end

    %% Conexiones
    FE -->|fetch VITE_API_URL| GW
    GW -->|Proxy / Enruta| Lambda
    Lambda -->|Invoca Handler| Mangum
    Mangum -->|Traduce a ASGI| FastAPI
    FastAPI -->|Procesa| Logic

```

## 1️⃣ Capa de estado y coordinación – `bootstrap/`

Objetivo: proporcionar un **backend remoto robusto** para Terraform.

Archivo principal: `bootstrap/main.tf`.

### S3 – Bucket de state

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

resource "aws_s3_bucket_versioning" "tf_state_versioning" {
  bucket = aws_s3_bucket.tf_state.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "tf_state_block" {
  bucket                  = aws_s3_bucket.tf_state.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "tf_state_encryption" {
  bucket = aws_s3_bucket.tf_state.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}
```

Puntos clave:

- Evita el acceso público accidental.
- Permite recuperar versiones anteriores del `terraform.tfstate`.
- Cifra el state en reposo.

### DynamoDB – Tabla de locks

```hcl
resource "aws_dynamodb_table" "tf_lock" {
  name         = "devops-tf-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }

  server_side_encryption {
    enabled = true
  }

  point_in_time_recovery {
    enabled = true
  }

  tags = {
    Name        = "terraform-locks"
    Environment = "dev"
    Project     = "devops-text-toolkit"
  }
}
```

Sirve para:

- Evitar ejecuciones concurrentes de `terraform apply`.
- Recuperar el estado de la tabla si algo sale mal (PITR).

---

## 2️⃣ Capa de entorno `dev` – `envs/dev/`

Archivo principal: `envs/dev/main.tf`.

### Backend remoto (en `backend.tf`)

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

### Módulo Lambda – `modules/lambda_api`

Uso en `envs/dev/main.tf`:

```hcl
module "lambda_api" {
  source          = "../../modules/lambda_api"

  function_name   = "devops-text-toolkit-api-dev"
  runtime         = "python3.11"
  handler         = "main.handler"
  lambda_filename = "${path.module}/../artifacts/backend.zip"

  app_env = "dev"
}
```

Dentro de `modules/lambda_api/main.tf` (simplificado):

```hcl
resource "aws_iam_role" "lambda_role" {
  name = "${var.function_name}-role"

  assume_role_policy = data.aws_iam_policy_document.lambda_assume_role.json
}

resource "aws_lambda_function" "this" {
  function_name = var.function_name
  role          = aws_iam_role.lambda_role.arn
  handler       = var.handler
  runtime       = var.runtime
  filename      = var.lambda_filename

  environment {
    variables = {
      APP_ENV = var.app_env
    }
  }
}

output "lambda_arn" {
  value = aws_lambda_function.this.arn
}

output "lambda_invoke_arn" {
  value = aws_lambda_function.this.invoke_arn
}
```

### Módulo API Gateway – `modules/api_gateway`

Uso en `envs/dev/main.tf`:

```hcl
module "api_gateway" {
  source              = "../../modules/api_gateway"
  api_name            = "devops-text-toolkit-api-dev"
  stage_name          = "dev"
  lambda_function_arn = module.lambda_api.lambda_arn
  lambda_invoke_arn   = module.lambda_api.lambda_invoke_arn
}
```

El módulo crea:

- Un API Gateway HTTP.
- Integración con Lambda.
- Rutas que apuntan a la función.

Expone un output `api_url` que se usa en el frontend.

### Módulo frontend S3 – `modules/frontend_s3`

Uso en `envs/dev/main.tf`:

```hcl
module "frontend_s3" {
  source         = "../../modules/frontend_s3"
  bucket_name    = "devops-text-toolkit-frontend-dev"
  index_document = "index.html"
  error_document = "index.html"
}
```

El módulo configura:

- Un bucket S3 con static website hosting.
- Objetivos de index y error document.
- Política mínima necesaria para servir el sitio.

Expone un `website_url` que se usa como URL del frontend.

---

## 3️⃣ Relación entre repos

- **`microservice-api`**:
  - Construye `backend.zip` con el código FastAPI/Mangum.
  - Ese ZIP se copia a `infra-terraform/artifacts/backend.zip`.
- **`infra-terraform`**:
  - Usa el ZIP para desplegar la Lambda.
  - Crea API Gateway y S3 frontend.
- **`microservice-frontend`**:
  - Se despliega a S3 (por Actions).
  - Usa `VITE_API_URL` apuntando a `api_url` de Terraform.

La arquitectura resultante es:

- Infra dinámica y barata (Lambda + API Gateway).
- Infra estática para frontend y state (S3 + DynamoDB).
- Buena separación de responsabilidades entre repos.
