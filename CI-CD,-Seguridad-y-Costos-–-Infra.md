Esta página describe cómo se controla la calidad, la seguridad y el coste de la infraestructura definida en el repo `infra-terraform`.

---

## ⚙️ CI de Terraform (GitHub Actions)

Workflow principal: `.github/workflows/ci.yml`.

Se ejecuta en:

- `push` a `main` y `develop`.
- `pull_request` hacia `main` y `develop`.

### Estructura general del workflow

Ejemplo simplificado:

```yaml
name: CI - infra-terraform

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  terraform-ci:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.7.5

      - name: Terraform fmt
        run: terraform fmt -check -recursive

      - name: Terraform init (no backend remoto)
        working-directory: ./envs/dev
        run: terraform init -backend=false

      - name: Terraform validate
        working-directory: ./envs/dev
        run: terraform validate

  security-tfsec:
    runs-on: ubuntu-latest
    needs: [terraform-ci]
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # Paso que instala tfsec y ejecuta el escaneo sobre el código Terraform
      - name: Run tfsec security scan
        run: |
          # Instalación y ejecución de tfsec según la documentación oficial
          # (ver archivo ci.yml en este repositorio para el detalle exacto)
          echo "Running tfsec scan in CI"
```

Puntos clave:

- **`terraform fmt`**: obliga a mantener un formato consistente en todos los `.tf`.
- **`terraform init -backend=false`**: permite validar el código sin conectarse al backend remoto.
- **`terraform validate`**: verifica que la configuración es sintáctica y semánticamente válida.
- **Job de seguridad**:
  - Depende de `terraform-ci`.
  - Ejecuta `tfsec` dentro del pipeline (no se requiere instalación local).

---

## 🔐 Seguridad de IaC – tfsec

El objetivo de integrar tfsec es:

- Detectar problemas de seguridad en:
  - Buckets S3 (state, frontend).
  - Tablas DynamoDB.
  - Configuración de Lambda y API Gateway.
- Forzar buenas prácticas como:
  - Cifrado en reposo.
  - Bloqueo de acceso público.
  - Versioning para el state.

### Ejemplos de findings corregidos

Al integrar tfsec se detectaron, por ejemplo:

- Bucket de state sin:
  - Versioning.
  - Public access block.
  - Cifrado explícito.
- Tabla de locks sin:
  - Cifrado configurado.
  - Point-in-time recovery (PITR).

Se endureció la configuración de `bootstrap/main.tf` para que:

- El bucket de state esté:
  - Versionado.
  - Cifrado.
  - Bloqueado frente a políticas/ACLs públicas.
- La tabla de locks tenga:
  - Cifrado activado.
  - PITR habilitado.

### Reglas avanzadas (documentadas como mejoras futuras)

tfsec también recomendó:

- Uso de claves KMS administradas por el cliente (CMK) en lugar de claves administradas por AWS.
- Activar logging detallado en el bucket de state.

Para esta prueba técnica se decidió:

- Documentar estas recomendaciones como mejoras de una siguiente iteración.
- Marcar explícitamente algunas reglas con `tfsec:ignore` en el código, con comentarios que explican el motivo.

Esto demuestra una decisión consciente entre:

- Seguridad y buenas prácticas.
- Complejidad y coste de la solución.

---

## 💰 Control de costos – Infracost

Workflow: `.github/workflows/infracost.yml`.

### ¿Qué hace Infracost?

- Calcula el costo estimado de la infraestructura definida en `envs/dev`.
- Compara el costo:
  - Antes de los cambios del PR (rama base).
  - Después de los cambios del PR (rama feature).
- Publica un comentario en el Pull Request con:
  - Costo estimado mensual actual.
  - Diferencia introducida por el PR.
  - Desglose por servicio si aplica.

Ejemplo de estructura (simplificada):

```yaml
name: Infracost - Terraform cost estimate

on:
  pull_request:
    branches: [main, develop]

jobs:
  infracost:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # Pasos para configurar credenciales y ejecutar infracost diff
      # (ver archivo infracost.yml en este repo para el detalle exacto)
```

### Diseño orientado a free tier

La arquitectura se eligió pensando en un coste cercano a **0 USD/mes**:

- **Lambda**: uso bajo, entra en la capa gratuita.
- **API Gateway HTTP**: bajo volumen de llamadas.
- **S3**: uso mínimo para state y frontend.
- **DynamoDB**: tabla pequeña para locks, con `PAY_PER_REQUEST`.

Infracost ayuda a:

- Confirmar que seguimos dentro de ese objetivo.
- Evitar cambios que introduzcan costes inesperados.

---

## 🔁 Estrategia de ramas y calidad

El repositorio `infra-terraform` sigue una variante simple de GitFlow:

- `main` → rama estable (lo que está “en producción”/entregable).
- `develop` → rama de integración.
- `feature/*` → ramas para cambios en infra.

Flujo típico:

1. Crear una rama desde `develop`:
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/nueva-feature-infra
   ```
2. Modificar `bootstrap/`, `envs/dev/` o `modules/`.
3. Validar localmente (fmt/validate).
4. Hacer push y abrir PR → `develop`.
5. Verificar:
   - CI de Terraform (fmt/validate) en verde.
   - Job de seguridad (tfsec) en verde.
   - Comentario de Infracost sin sorpresas de coste.
6. Hacer merge cuando todo es consistente.

---

## ✅ Beneficios

Este set de controles aporta:

- Confianza en los cambios de infraestructura.
- Evidencia de:
  - Automatización.
  - Seguridad integrada en el ciclo de desarrollo.
  - Sensibilidad hacia el coste desde el diseño.

Ideal para mostrar madurez DevOps en una prueba técnica y servir como base realista para crecer la infraestructura en el futuro.
