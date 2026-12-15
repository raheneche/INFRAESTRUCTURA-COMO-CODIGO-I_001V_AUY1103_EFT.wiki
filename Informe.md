# Informe Técnico — Evaluación Final Transversal (EFT)
**AUY1103 — Infraestructura como Código I**

| Campo | Detalle de Ejecución |
|---|---|
| **Estudiante** | Rafael Heneche (`ra.heneche@duocuc.cl`) |
| **Modalidad** | Ejecución práctica individual (Semana 18) |
| **Asignatura / Ponderación** | AUY1103 — Infraestructura como Código I (40%) |
| **Docente** | Juan Carlos Aguirre |
| **Fecha de Ejecución** | 15 de diciembre de 2026 |
| **Entorno Cloud** | AWS Academy Learner Lab — Cuenta `820630621060` (Región `us-east-1`) |
| **Stack y Versiones** | Terraform `v1.17.3` \| AWS CLI `v2.44.0` \| `aws v6.69.1` \| `random v3.9.1` \| `http v3.6.2` |
| **Módulo Público Registry** | `terraform-aws-modules/vpc/aws` (constraint `~> 5.0`, resuelta `v5.21.0`) |

---

## 1. Resumen Ejecutivo y Arquitectura de la Solución

El presente informe documenta la ejecución práctica completa e individual de la **Evaluación Final Transversal (EFT)** de la asignatura `AUY1103`, estructurada en los dos tiempos definidos por la pauta:

- **Tiempo 1 (Ítem I — Carpeta `EV3/`):** Ejecución del proyecto Terraform del portafolio semestral en AWS Academy (cuenta `820630621060`, `us-east-1`), aprovisionando **43 recursos** sin errores: VPC, 6 subredes en 2 AZs, 2 Application Load Balancers, 2 Target Groups, 1 servidor Nginx estático, 2 nodos Docker backend y 1 instancia RDS MySQL 8.0.
- **Tiempo 2 (Ítem II — Carpeta `EFT/`):** Evolución de la infraestructura viva hacia un backend remoto en S3 con cifrado y bloqueo nativo (`use_lockfile = true`), refactorización de los 4 Security Groups hacia el módulo local reutilizable `./modules/security` mediante `terraform state mv` (sin destruir ni recrear recursos), incorporación de parametrización avanzada (`*_override` y `extra_tags`), pruebas reales de detección/reconciliación de *drift*, depuración con `TF_LOG=DEBUG` y cierre completo del ciclo de vida con `terraform destroy`.

```text
                                      [ INTERNET ]
                                           |
              +----------------------------+----------------------------+
              |                                                         |
              v                                                         v
 [ ALB Sitio Estatico ]                                    [ ALB Backends API ]
 (duoc-eval3-dev-alb-web)                                  (duoc-eval3-dev-alb-api)
              |                                                         |
              v                                                         v
 [ EC2 Sitio Estatico ]                               [ EC2 Backends Docker x2 ]
 (i-085bcbfd43a09a312 | Nginx)                        (i-0f858a49190922e27 / i-095bfebbf88dc4612)
              |                                                         |
              +----------------------------+----------------------------+
                                           | (TCP 3306 via module.rds_sg)
                                           v
                                  [ RDS MySQL 8.0 ]
                        (duoc-eval3-dev-mysql | db.t3.micro)

 [ Estado Remoto (EFT) ] -> S3: s3://auy1103-eft-tfstate-820630621060/eft/dev/terraform.tfstate (.tflock + versionado)
```

### 1.1 Coherencia, Integridad y Escalabilidad Multi-Ambiente

La base declarativa adapta dinámicamente su topología según el archivo `.tfvars` (`dev`, `qa`, `prod`) sin duplicar código, manteniendo coherencia entre seguridad, capacidad de cómputo y alta disponibilidad:

| Parámetro | `dev` (`dev.tfvars`) | `qa` (`qa.tfvars`) | `prod` (`prod.tfvars`) | Mecanismo HCL |
|---|---|---|---|---|
| CIDR VPC y AZs | `10.10.0.0/16` (2 AZs) | `10.20.0.0/16` (2 AZs) | `10.30.0.0/16` (3 AZs) | `slice()` + `cidrsubnet()` |
| Nodos Backend Docker | 2 (`t3.micro`) | 3 (`t3.micro`) | 4 (`t3.small`) | `local.config` + `lookup()` + `coalesce()` |
| Subred Backends / NAT GW | Públicas / Sin NAT | Públicas / Sin NAT | Privadas / 1 NAT GW | Ternario sobre `local.es_prod` |
| RDS Multi-AZ / Retención | `false` / 1 día | `false` / 3 días | `true` / 7 días | `local.es_prod` + `precondition` |
| SSH:22 / Alarma CW | SSH Sí / Alarma 0 | SSH No / Alarma 0 | SSH No / Alarma 1 | `dynamic` + `for..if` + `count` |

---

## 2. Tiempo 1 (Ítem I): Ejecución del Script Base (`EV3/`)

### 2.1 Comandos Clave de Terraform Aplicados y su Funcionalidad

| Comando | Funcionalidad Técnica | Aplicación en la EFT |
|---|---|---|
| `terraform init` | Inicializa el directorio, configura el backend y descarga módulos/providers fijados en `.terraform.lock.hcl`. | Descargó `vpc v5.21.0` y migró el estado al backend S3 (`-migrate-state -force-copy`). |
| `terraform fmt -recursive` | Estandariza formato e indentación HCL de `.tf` y `.tfvars`. | Detectó desalineación en `dev.tfvars` (`fmt -check`) y normalizó el proyecto. |
| `terraform validate` | Valida sintaxis HCL, tipos y referencias internas sin consultar AWS. | Verificó `EV3/` y `EFT/` antes de planificar y sirvió para capturar trazas `TF_LOG=DEBUG`. |
| `terraform plan (-out)` | Construye el grafo de dependencias, lee data sources y calcula cambios deterministas. | Generó el plan binario `tfplan` (43 recursos) y `tfplan_t2` (30 *in-place*). |
| `terraform apply` | Aplica exactamente el plan aprobado manteniendo locks e integridad. | Creó los 43 recursos en Tiempo 1, actualizó tags en Tiempo 2 y reconcilió el drift. |
| `terraform output` | Expone salidas declaradas (DNS, IDs, JSON resumen) de forma segura. | Extrajo `alb_estatico_dns`, `alb_backend_dns`, `vpc_id` y `security_group_ids`. |
| `terraform console` | Evalúa expresiones HCL, funciones built-in y locals en vivo contra el estado. | Validó `local.prefijo`, `cidrhost()`, `coalesce()`, `merge()` y `local.tags_comunes`. |
| `terraform state list / mv` | Inspecciona o reubica direcciones en el estado sin alterar recursos reales. | Movió los 4 Security Groups hacia `./modules/security` con cero recreaciones. |
| `terraform plan -refresh-only` | Compara la nube real contra el `tfstate` sin proponer cambios de escritura. | Detectó el cambio manual `Evaluacion = MANUAL-DRIFT` en `sg-0e94a6bd0d5296fcb`. |
| `terraform destroy` | Desmantela todos los recursos gestionados respetando dependencias inversas. | Eliminó los 43 recursos en AWS dejando la cuenta limpia y estado vacío. |

### 2.2 Despliegue Inicial y Salidas Obtenidas (`02_tiempo1_apply.txt`)

```text
aws_db_instance.mysql: Creation complete after 8m5s [id=db-ELGRSZM5XR6VHWEJAW342LKVPU]

Apply complete! Resources: 43 added, 0 changed, 0 destroyed.

Outputs:
alb_backend_dns = "duoc-eval3-dev-alb-api-908606322.us-east-1.elb.amazonaws.com"
alb_estatico_dns = "duoc-eval3-dev-alb-web-134796218.us-east-1.elb.amazonaws.com"
backend_instance_ids = ["i-0f858a49190922e27", "i-095bfebbf88dc4612"]
estatico_instance_id = "i-085bcbfd43a09a312"
prefijo_estandarizado = "duoc-eval3-dev"
rds_endpoint = "duoc-eval3-dev-mysql.cwqw9stvsec3.us-east-1.rds.amazonaws.com:3306"
vpc_id = "vpc-02714dc90b4a64995"
```

### 2.3 Verificación Funcional en Vivo y Diversidad de Recursos AWS

```text
﻿=== VERIFICACION TIEMPO 1 EN AWS (2026-12-14 23:40:05) ===
VPC ID: vpc-02714dc90b4a64995
ALB Web: http://duoc-eval3-dev-alb-web-134796218.us-east-1.elb.amazonaws.com
ALB API: http://duoc-eval3-dev-alb-api-908606322.us-east-1.elb.amazonaws.com

--- 1. Sitio Web Estatico (HTTP) ---
Status: 200
Title: Sitio Web EstÃ¡tico - DEV

--- 2. ALB Backends Docker (Round-Robin) ---
Peticion #1 -> HTTP 200 | Backend Docker #2 - DEV | Host: 4d8c412f5556
Peticion #2 -> HTTP 200 | Backend Docker #1 - DEV | Host: bc8d9afae5b6
Peticion #3 -> HTTP 200 | Backend Docker #2 - DEV | Host: 4d8c412f5556
Peticion #4 -> HTTP 200 | Backend Docker #1 - DEV | Host: bc8d9afae5b6
Peticion #5 -> HTTP 200 | Backend Docker #2 - DEV | Host: 4d8c412f5556
Peticion #6 -> HTTP 200 | Backend Docker #1 - DEV | Host: bc8d9afae5b6
Peticion #7 -> HTTP 200 | Backend Docker #2 - DEV | Host: 4d8c412f5556
Peticion #8 -> HTTP 200 | Backend Docker #1 - DEV | Host: bc8d9afae5b6

--- 3. AWS CLI describe-instances ---
------------------------------------------------------------------------------------------------------------
|                                             DescribeInstances                                            |
+---------------------+----------------------------+-----------+----------+----------------+---------------+
|  i-0f858a49190922e27|  duoc-eval3-dev-backend-1  |  t3.micro |  running |  3.91.73.202   |  10.10.0.224  |
|  i-085bcbfd43a09a312|  duoc-eval3-dev-estatico   |  t3.micro |  running |  3.81.157.233  |  10.10.0.153  |
|  i-095bfebbf88dc4612|  duoc-eval3-dev-backend-2  |  t3.micro |  running |  44.204.206.10 |  10.10.1.79   |
+---------------------+----------------------------+-----------+----------+----------------+---------------+

--- 4. AWS CLI describe-db-instances ---
---------------------------------------------------------------------------------------------------------------------------------------------------------------
|                                                                     DescribeDBInstances                                                                     |
+----------------------+--------+----------------------+--------------+------------+-----------------------------------------------------------------+--------+
|  duoc-eval3-dev-mysql|  mysql |  8.0.46-rds.20260908 |  db.t3.micro |  available |  duoc-eval3-dev-mysql.cwqw9stvsec3.us-east-1.rds.amazonaws.com  |  3306  |
+----------------------+--------+----------------------+--------------+------------+-----------------------------------------------------------------+--------+
```

<img width="840" height="676" alt="image" src="https://github.com/user-attachments/assets/588b3f96-e4f5-43e7-b991-3ae76e1aa26d" />

*Figura 1: Sitio web estático Nginx en vivo (`duoc-eval3-dev-alb-web-134796218.us-east-1.elb.amazonaws.com`) mostrando `Integrantes: Rafael Heneche`.*

<img width="840" height="676" alt="image" src="https://github.com/user-attachments/assets/c60894c5-d611-4c9f-a12e-5e1fd169f23c" />

*Figura 2: Respuesta en vivo del contenedor Backend Docker #2 (hostname `4d8c412f5556`) detrás del ALB `duoc-eval3-dev-alb-api`.*

<img width="945" height="426" alt="image" src="https://github.com/user-attachments/assets/3133aa6b-297d-46e2-b72c-53ed6b61e5b9" />

*Figura 3: Consola AWS (`EC2 > Instancias`) en cuenta `820630621060` — Las 3 instancias `t3.micro` en ejecución (3/3 comprobaciones aprobadas).*

---

## 3. Configuración y Uso de Backend Remoto S3

### 3.1 Fundamento Técnico del Backend Remoto, Cifrado y State Locking

Almacenar el archivo `terraform.tfstate` en local representa un riesgo crítico: puede perderse, exponer secretos (como `db_password` generado por `random_password`) o corromperse ante ejecuciones simultáneas. Al configurar un backend remoto S3 con cifrado en reposo (`encrypt = true`), versionado habilitado y bloqueo de acceso público, se asegura:

- **Integridad y recuperación:** El versionado S3 conserva cada snapshot del estado (se registraron 8 versiones sucesivas durante la sesión), permitiendo revertir ante errores.
- **Bloqueo nativo en S3 (`use_lockfile = true`):** A partir de Terraform `>= 1.10/1.11`, S3 soporta bloqueo nativo mediante un archivo temporal `.tflock` en el mismo bucket (observado en `ListObjectVersions` como `eft/dev/terraform.tfstate.tflock`), eliminando la necesidad de mantener una tabla DynamoDB separada.
- **Configuración parcial (*Partial Configuration*):** `EFT/terraform.tf` declara `backend "s3" {}` sin valores fijos, delegando `bucket`, `key`, `region`, `encrypt` y `use_lockfile` a `EFT/backend.hcl`.

```hcl
terraform {
  required_version = ">= 1.10"

  # Configuracion parcial del backend remoto S3 (los parametros de cuenta se cargan con -backend-config="backend.hcl")
  backend "s3" {}

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
    http = {
      source  = "hashicorp/http"
      version = "~> 3.4"
    }
  }
}

# --- EFT/backend.hcl ---
bucket       = "auy1103-eft-tfstate-820630621060"
key          = "eft/dev/terraform.tfstate"
region       = "us-east-1"
encrypt      = true
use_lockfile = true
```

```text
﻿=== CREACION BUCKET S3 Y MIGRACION DE ESTADO ===
make_bucket: auy1103-eft-tfstate-820630621060
{
    "Status": "Enabled"
}

--- terraform init -backend-config=backend.hcl -migrate-state ---
Initializing the backend...

Successfully configured the backend "s3"! Terraform will automatically
use this backend unless the backend configuration changes.

Initializing modules...
- alb_sg in modules\security
- servidor_backend in modules\servidor
- estatico_sg in modules\security
- backend_sg in modules\security
- servidor_estatico in modules\servidor
- rds_sg in modules\security
Downloading registry.terraform.io/terraform-aws-modules/vpc/aws 5.21.0 for vpc...
- vpc in .terraform\modules\vpc

Initializing provider plugins...
- Reusing version 3.9.1 of hashicorp/random from the dependency lock file
- Reusing version 3.6.2 of hashicorp/http from the dependency lock file
- Reusing version 6.69.1 of hashicorp/aws from the dependency lock file
- Installing hashicorp/http v3.6.2...
- Installed hashicorp/http v3.6.2 (signed by HashiCorp)
- Installing hashicorp/aws v6.69.1...
- Installed hashicorp/aws v6.69.1 (signed by HashiCorp)
- Installing hashicorp/random v3.9.1...
- Installed hashicorp/random v3.9.1 (signed by HashiCorp)

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.

--- Verificacion objeto terraform.tfstate en S3 ---
2026-12-14 23:56:18     139927 terraform.tfstate
```

```text
﻿=== INVENTARIO REAL EN AWS POST-TIEMPO 2 ===

--- 1. Bucket S3 Backend y Versiones ---
--------------------------------------------------------------------------------------------------------------------------
|                                                   ListObjectVersions                                                   |
+-----------------------------------+------------------------------------+--------+----------------------------+---------+
|  eft/dev/terraform.tfstate        |  Fd0cgtcTxsNL_RT8oaqY91q1bJiZsVnA  |  True  |  2026-12-15T03:12:50+00:00 |  147752 |
|  eft/dev/terraform.tfstate        |  7IQcIai5Ird0C0xLz3Mz.6ToXJhCRVkf  |  False |  2026-12-15T02:59:53+00:00 |  147752 |
|  eft/dev/terraform.tfstate        |  NXFl2SjdVD92PG0xzVs6kIMMPM.z1M0R  |  False |  2026-12-15T02:59:52+00:00 |  160362 |
|  eft/dev/terraform.tfstate        |  4pm98ioJPFOG1.IAin1PA8n7kk2Uk3w.  |  False |  2026-12-15T02:58:21+00:00 |  134879 |
|  eft/dev/terraform.tfstate        |  eGDORCdwuPpBjafIzAokpQ57e0axLnIE  |  False |  2026-12-15T02:58:03+00:00 |  134848 |
|  eft/dev/terraform.tfstate        |  8XMVZFB1vvf_ruyW3z1kuZnMXTddX5yQ  |  False |  2026-12-15T02:57:45+00:00 |  134817 |
|  eft/dev/terraform.tfstate        |  v14MoHNztlv2aBcg67N637HJHjq0uK1k  |  False |  2026-12-15T02:57:24+00:00 |  134786 |
|  eft/dev/terraform.tfstate        |  hMeJcWCPUJCIFAykM3tsrQNQsPutuLNr  |  False |  2026-12-15T02:56:18+00:00 |  139927 |
|  eft/dev/terraform.tfstate.tflock |  qIngJjstAc82itBAj9gzJTogRvuB2TAm  |  False |  2026-12-15T03:15:45+00:00 |  262    |
|  eft/dev/terraform.tfstate.tflock |  xevO9Hey40LM1250yizhTKSvMm5vQVVt  |  False |  2026-12-15T03:13:43+00:00 |  262    |
|  eft/dev/terraform.tfstate.tflock |  Z4iRHRCj_D3JypxSdZZ6tgN6P3ujrMYy  |  False |  2026-12-15T03:13:22+00:00 |  262    |
|  eft/dev/terraform.tfstate.tflock |  TuRx3lgrTP2awQdO1RG3KtHuyQkgnCAH  |  False |  2026-12-15T03:12:58+00:00 |  262    |
|  eft/dev/terraform.tfstate.tflock |  u2rShQ.ONOqKBvbEFu8oKP6P_KGmQWWt  |  False |  2026-12-15T03:12:31+00:00 |  263    |
|  eft/dev/terraform.tfstate.tflock |  yuabFDyUjRgtkVe97cIEj.boWtQLsb1G  |  False |  2026-12-15T03:12:10+00:00 |  261    |
|  eft/dev/terraform.tfstate.tflock |  VjHSYg7sboFQScUCBEZs6UZbJrO9FQ6J  |  False |  2026-12-15T02:59:10+00:00 |  263    |
|  eft/dev/terraform.tfstate.tflock |  7vZdFh8apg9QeApIRndZI63p_Q_k50Fi  |  False |  2026-12-15T02:58:50+00:00 |  261    |
|  eft/dev/terraform.tfstate.tflock |  LbyIEOpt7JLiivSdt8Yq6Vwvo9ozxOiH  |  False |  2026-12-15T02:58:28+00:00 |  262    |
|  eft/dev/terraform.tfstate.tflock |  RQcvnDoMVDKf0Rt9aKdWew7zpJK98Wt0  |  False |  2026-12-15T02:58:15+00:00 |  253    |
|  eft/dev/terraform.tfstate.tflock |  ANzROpDpGCK9uEUl.CEtcVd.uuy03wy2  |  False |  2026-12-15T02:57:56+00:00 |  253    |
|  eft/dev/terraform.tfstate.tflock |  bW4w9.838n5kEr8EheWhh0gQANEHyV1C  |  False |  2026-12-15T02:57:36+00:00 |  253    |
|  eft/dev/terraform.tfstate.tflock |  SOI7XbrFZcbWjaqCcjyxrFr3GvG.hULq  |  False |  2026-12-15T02:57:18+00:00 |  253    |
|  eft/dev/terraform.tfstate.tflock |  uhutNXS49mFGR1xEbT3zTwdIIIxp0oiI  |  False |  2026-12-15T02:56:17+00:00 |  272    |
+-----------------------------------+------------------------------------+--------+----------------------------+---------+
```

<img width="945" height="430" alt="image" src="https://github.com/user-attachments/assets/bc1e4e33-51ff-4c9c-9826-d8b3aa17a02e" />

*Figura 4: Consola AWS (`Amazon S3 > Buckets`) — Bucket `auy1103-eft-tfstate-820630621060` creado en `us-east-1`.*

<img width="945" height="425" alt="image" src="https://github.com/user-attachments/assets/6b031b57-9d54-4b32-b3a6-2a1b694bc299" />

*Figura 5: Consola AWS (`S3 > auy1103-eft-tfstate-820630621060/eft/dev/`) — Estado remoto `terraform.tfstate` (144.3 KB) almacenado y versionado.*

---

## 4. Módulos del Registro Público y Data Sources

### 4.1 Evaluación de Calidad e Idoneidad en Terraform Registry

Para abstraer la capa de red VPC se evaluó e incorporó el módulo `terraform-aws-modules/vpc/aws` (versión fijada `~> 5.0`, resuelta a `v5.21.0`) desde el registro público `registry.terraform.io`. Los criterios técnicos que justificaron su selección fueron:

- **Confiabilidad y respaldo comunitario:** Módulo verificado del ecosistema `terraform-aws-modules` con decenas de millones de descargas, mantenimiento activo y documentación exhaustiva de inputs/outputs.
- **Compatibilidad y versionado determinista:** Compatible con `hashicorp/aws ~> 6.0` y fijado con restricción pesimista (`~> 5.0`) + hashes SHA-256 en `.terraform.lock.hcl`.
- **Alternativa descartada:** Implementar manualmente ~18 recursos (`aws_vpc`, 6 `aws_subnet`, 4 `aws_route_table`, 6 `aws_route_table_association`, `aws_internet_gateway` y rutas NAT) aumentaría la complejidad y el riesgo de desalineación entre ambientes.

### 4.2 Integración del Módulo Público y Data Sources

```hcl
data "aws_region" "current" {}

data "aws_availability_zones" "available" {
  state = "available"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter { name = "name"; values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"] }
  filter { name = "virtualization-type"; values = ["hvm"] }
  lifecycle {
    postcondition {
      condition     = self.architecture == "x86_64"
      error_message = "La AMI obtenida para Ubuntu 24.04 debe ser de arquitectura x86_64."
    }
  }
}

data "http" "my_ip" { url = "https://checkip.amazonaws.com" }

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  name    = format("%s-vpc", local.prefijo)
  cidr    = var.vpc_cidr
  azs              = local.azs_seleccionadas
  public_subnets   = local.public_subnets
  private_subnets  = local.private_subnets
  database_subnets = local.database_subnets
  enable_nat_gateway      = local.es_prod
  single_nat_gateway      = local.es_prod
  map_public_ip_on_launch = true
  tags = local.tags_comunes
}
```

Los outputs del módulo público (`module.vpc.vpc_id`, `module.vpc.public_subnets`, `module.vpc.private_subnets` y `module.vpc.database_subnets`) alimentan directamente a los cuatro módulos de seguridad (`./modules/security`), ambos ALBs, el módulo local `./modules/servidor` y el grupo de subredes de RDS, logrando un acoplamiento limpio sin valores estáticos.

---

## 5. Tiempo 2 (Ítem II): Refactorización Modular y Funciones Internas

Cumpliendo con el Ítem I e Ítem II de la pauta, se implementaron mejoras concretas en **dos áreas específicas** del proyecto base:

### 5.1 Área de Mejora 1: Refactorización de Security Groups hacia `./modules/security`

En `EV3/`, los cuatro Security Groups (`alb_sg`, `estatico_sg`, `backend_sg`, `rds_sg`) repetían bloques `ingress`, `egress` y `tags`. Se creó el módulo local `EFT/modules/security/` utilizando bloques `dynamic "ingress"` y `dynamic "egress"` con objetos tipados y atributos `optional(..., null)`.

```hcl
resource "aws_security_group" "this" {
  name        = var.name
  description = var.description
  vpc_id      = var.vpc_id

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      description     = ingress.value.description
      from_port       = ingress.value.from_port
      to_port         = ingress.value.to_port
      protocol        = ingress.value.protocol
      cidr_blocks     = ingress.value.cidr_blocks
      security_groups = ingress.value.security_groups
    }
  }

  dynamic "egress" {
    for_each = var.egress_rules
    content {
      description     = egress.value.description
      from_port       = egress.value.from_port
      to_port         = egress.value.to_port
      protocol        = egress.value.protocol
      cidr_blocks     = egress.value.cidr_blocks
      security_groups = egress.value.security_groups
    }
  }

  tags = merge(var.tags, {
    Name = var.name
  })
}

# --- variables.tf ---
variable "name" {
  type        = string
  description = "Nombre del Security Group y valor para la etiqueta Name"
}

variable "description" {
  type        = string
  description = "Descripcion funcional del Security Group"
}

variable "vpc_id" {
  type        = string
  description = "ID de la VPC donde se crea el Security Group"
}

variable "ingress_rules" {
  type = list(object({
    description     = string
    from_port       = number
    to_port         = number
    protocol        = string
    cidr_blocks     = optional(list(string), null)
    security_groups = optional(list(string), null)
  }))
  description = "Lista de reglas de entrada (ingress) generadas dinamicamente"
  default     = []
}

variable "egress_rules" {
  type = list(object({
    description     = string
    from_port       = number
    to_port         = number
    protocol        = string
    cidr_blocks     = optional(list(string), null)
    security_groups = optional(list(string), null)
  }))
  description = "Lista de reglas de salida (egress) generadas dinamicamente"
  default = [
    {
      description = "Salida permitida hacia cualquier destino"
      from_port   = 0
      to_port     = 0
      protocol    = "-1"
      cidr_blocks = ["0.0.0.0/0"]
    }
  ]
}

variable "tags" {
  type        = map(string)
  description = "Etiquetas corporativas comunes a aplicar al Security Group"
  default     = {}
}
```

Para migrar los 4 Security Groups existentes en AWS hacia el nuevo módulo sin destruir ni recrear recursos, se ejecutó `terraform state mv`:

```text
﻿=== REFACTORIZACION STATE MV Y TIEMPO 2 ===

> terraform state mv aws_security_group.alb_sg module.alb_sg.aws_security_group.this
Move "aws_security_group.alb_sg" to "module.alb_sg.aws_security_group.this"
Successfully moved 1 object(s).

> terraform state mv aws_security_group.estatico_sg module.estatico_sg.aws_security_group.this
Move "aws_security_group.estatico_sg" to "module.estatico_sg.aws_security_group.this"
Successfully moved 1 object(s).

> terraform state mv aws_security_group.backend_sg module.backend_sg.aws_security_group.this
Move "aws_security_group.backend_sg" to "module.backend_sg.aws_security_group.this"
Successfully moved 1 object(s).

> terraform state mv aws_security_group.rds_sg module.rds_sg.aws_security_group.this
Move "aws_security_group.rds_sg" to "module.rds_sg.aws_security_group.this"
Successfully moved 1 object(s).

```

### 5.2 Área de Mejora 2: Parametrización Flexible y Funciones Built-In

Se incorporaron variables opcionales validadas en `EFT/variables.tf` (`aws_region` validada por `regex`, `instance_type_override`, `rds_instance_class_override`, `ssh_cidr_override` y `extra_tags`) e integradas en `EFT/locals.tf` mediante `coalesce()`, `lookup()` y `merge()`, junto a `EFT/tiempo2.tfvars` (`Evaluacion = "EFT"`, `Modalidad = "Individual"`).

```hcl
integrantes = ["rafael heneche"]

extra_tags = {
  Evaluacion = "EFT"
  Modalidad  = "Individual"
}

# --- Extracto EFT/locals.tf ---
  tags_comunes = merge(local.tags_base, {
    ManagedBy = "Terraform"
    Prefijo   = local.prefijo
  }, var.extra_tags)

  # ============================================================================
  # PARAMETRIZACION CONDICIONAL Y MATRIZ POR AMBIENTE (local.config + lookup)
  # ============================================================================
  es_prod = var.environment == "prod"
  es_dev  = var.environment == "dev"

  config = {
    dev = {
      backend_count           = 2
      instance_type           = "t3.micro"
      rds_instance_class      = "db.t3.micro"
      backup_retention_period = 1
    }
    qa = {
      backend_count           = 3
      instance_type           = "t3.micro"
      rds_instance_class      = "db.t3.micro"
      backup_retention_period = 3
    }
    prod = {
      backend_count           = 4
      instance_type           = "t3.small"
      rds_instance_class      = "db.t3.small"
      backup_retention_period = 7
    }
  }

  env_config              = lookup(local.config, var.environment, local.config["dev"])
  backend_count           = lookup(local.env_config, "backend_count", 2)
  instance_type           = coalesce(var.instance_type_override, lookup(local.env_config, "instance_type", "t3.micro"))
  rds_instance_class      = coalesce(var.rds_instance_class_override, lookup(local.env_config, "rds_instance_class", "db.t3.micro"))
  backup_retention_period = lookup(local.env_config, "backup_retention_period", 1)
  admin_cidr              = coalesce(var.ssh_cidr_override, format("%s/32", chomp(data.http.my_ip.response_body)))

  # Condiciones de proteccion y persistencia en RDS
  restaurando_snapshot = try(coalesce(var.snapshot_restauracion, ""), "") != ""
  skip_final_snapshot  = !(local.es_prod || var.environment == "qa" || var.conservar_datos)
  rds_multi_az         = local.es_prod ? true : false
  rds_deletion_prot    = local.es_prod ? true : false
  rds_publicly_acc     = local.es_prod ? false : true
```

| Categoría | Función(es) | Cuándo y Cómo se Aplica en EFT |
|---|---|---|
| Cadenas | `lower()`, `upper()`, `title()`, `trimspace()`, `replace()`, `format()` | Normaliza prefijo (`duoc-eval3-dev`), etiqueta `Environment` (`DEV`) y formatea nombres de recursos e integrantes. |
| Cadenas | `substr()`, `trim()`, `chomp()` | Recorta nombres de ALB/Target Group a `<= 32` caracteres (límite AWS) sin guiones finales y limpia saltos de línea en IP pública. |
| Colecciones | `coalesce()`, `lookup()`, `merge()`, `contains()` | Aplica *overrides* opcionales (`instance_type_override`, `ssh_cidr_override`) con fallback en `local.config`, combina `extra_tags` y filtra reglas SG. |
| Colecciones | `slice()`, `keys()`, `toset()`, `length()`, `range()` | Selecciona AZs disponibles, itera mapas de ALBs en `for_each` y distribuye backends entre zonas. |
| Red IPv4 | `cidrsubnet()`, `cidrhost()`, `cidrnetmask()` | Calcula subredes públicas/privadas/datos y gateway IP sin IPs manuales; valida máscaras IPv4 en `variables.tf`. |
| Validación/Cod. | `can()`, `regex()`, `try()`, `floor()`, `templatefile()`, `jsonencode()` | Valida entradas en 10 bloques `validation`, renderiza `user_data` Nginx/Docker y serializa resumen JSON en outputs. |

```text
Apply complete! Resources: 0 added, 30 changed, 0 destroyed.

Outputs:
security_group_ids = {
  "alb"     = "sg-0e94a6bd0d5296fcb"
  "backend" = "sg-088aca90ebfa2b893"
  "rds"     = "sg-09836e5928c2cb715"
  "web"     = "sg-0a899d25d0e5fb629"
}
```

```text
--- 2. Security Groupscon Etiqueta Evaluacion=EFT ---
--------------------------------------------------------------------------------
|                            DescribeSecurityGroups                            |
+-----------------------+-----------------------------+------+-----------------+
|  sg-0e94a6bd0d5296fcb |  duoc-eval3-dev-alb-sg      |  EFT |  Rafael Heneche |
|  sg-09836e5928c2cb715 |  duoc-eval3-dev-rds-sg      |  EFT |  Rafael Heneche |
|  sg-0a899d25d0e5fb629 |  duoc-eval3-dev-web-sg      |  EFT |  Rafael Heneche |
|  sg-088aca90ebfa2b893 |  duoc-eval3-dev-backend-sg  |  EFT |  Rafael Heneche |
|  sg-0becd62891f642c0e |  default                    |  EFT |  Rafael Heneche |
+-----------------------+-----------------------------+------+-----------------+

--- 3. Application Load Balancers y Target Groups ---
-------------------------------------------------------------------------------------------------------------------------
|                                                 DescribeLoadBalancers                                                 |
+------------------------+---------+----------------------------------------------------------------+-------------------+
|  duoc-eval3-dev-alb-web|  active |  duoc-eval3-dev-alb-web-134796218.us-east-1.elb.amazonaws.com  |  internet-facing  |
|  duoc-eval3-dev-alb-api|  active |  duoc-eval3-dev-alb-api-908606322.us-east-1.elb.amazonaws.com  |  internet-facing  |
+------------------------+---------+----------------------------------------------------------------+-------------------+
-----------------------------------------------------
|               DescribeTargetGroups                |
+------------------------+-----+-------+------------+
|  duoc-eval3-dev-tg-api |  80 |  HTTP |  instance  |
|  duoc-eval3-dev-tg-web |  80 |  HTTP |  instance  |
+------------------------+-----+-------+------------+

--- 4. Subredes en VPC vpc-02714dc90b4a64995 ---
------------------------------------------------------------------------------------------------------
|                                           DescribeSubnets                                          |
+---------------------------+-------------+----------------+-----------------------------------------+
|  subnet-035be46befa29375a |  us-east-1b |  10.10.21.0/24 |  duoc-eval3-dev-vpc-db-us-east-1b       |
|  subnet-043e4fe08cbdea28e |  us-east-1b |  10.10.11.0/24 |  duoc-eval3-dev-vpc-private-us-east-1b  |
|  subnet-073e5d96311e3c9d2 |  us-east-1a |  10.10.20.0/24 |  duoc-eval3-dev-vpc-db-us-east-1a       |
|  subnet-0b08ff8e6311dc975 |  us-east-1b |  10.10.1.0/24  |  duoc-eval3-dev-vpc-public-us-east-1b   |
|  subnet-03e047470fe6672a2 |  us-east-1a |  10.10.0.0/24  |  duoc-eval3-dev-vpc-public-us-east-1a   |
|  subnet-0efc646d137d4c65e |  us-east-1a |  10.10.10.0/24 |  duoc-eval3-dev-vpc-private-us-east-1a  |
+---------------------------+-------------+----------------+-----------------------------------------+
```

<img width="945" height="430" alt="image" src="https://github.com/user-attachments/assets/ced83158-6f8d-4f0b-b73f-dd96a8086498" />

*Figura 6: Consola AWS (`EC2 > Grupos de seguridad > sg-0e94a6bd0d5296fcb`) — Security Group gestionado por `./modules/security` con `Evaluacion=EFT`, `Modalidad=Individual` y `Owner=Rafael Heneche`.*

---

## 6. Detección y Corrección de Discrepancias / Drift

Para demostrar la detección y corrección de discrepancias entre el estado almacenado en S3 y la nube real, se modificó manualmente vía AWS CLI la etiqueta `Evaluacion` del Security Group `sg-0e94a6bd0d5296fcb` a `"MANUAL-DRIFT"`. Posteriormente se inspeccionó con `terraform plan -refresh-only` y se reconcilió con `terraform apply`.

**Diferencia entre técnicas de resolución:** `terraform plan -refresh-only` solo detecta cambios externos sin modificar AWS; `terraform apply -refresh-only` acepta el cambio manual dentro del archivo `.tfstate`; mientras que `terraform apply` (el aplicado aquí) sobrescribe el cambio manual en AWS para restaurar la especificación declarativa deseada.

```text
﻿=== DETECCION Y CORRECCION DE DRIFT (IE2.3.2) ===
Security Group ALB objetivo: sg-0e94a6bd0d5296fcb

1. Simulacion de cambio manual en AWS (Evaluacion = MANUAL-DRIFT):
----------------------------------------------------------------------------
|                               DescribeTags                               |
+--------------------------------------------------------------------------+
||                                  Tags                                  ||
|+------------+------------------------+-----------------+----------------+|
||     Key    |      ResourceId        |  ResourceType   |     Value      ||
|+------------+------------------------+-----------------+----------------+|
||  Evaluacion|  sg-0e94a6bd0d5296fcb  |  security-group |  MANUAL-DRIFT  ||
|+------------+------------------------+-----------------+----------------+|

2. Deteccion de discrepancia con terraform plan -refresh-only:
Note: Objects have changed outside of Terraform

Terraform detected the following changes made outside of Terraform since the
last "terraform apply" which may have affected this plan:

  # aws_db_instance.mysql has changed
  ~ resource "aws_db_instance" "mysql" {
        id                                    = "db-ELGRSZM5XR6VHWEJAW342LKVPU"
      ~ latest_restorable_time                = "2026-12-15T02:57:45Z" -> "2026-12-15T03:07:45Z"
        tags                                  = {
            "Asignatura"  = "AUY1103"
            "Environment" = "DEV"
            "Evaluacion"  = "EFT"
            "ManagedBy"   = "Terraform"
            "Modalidad"   = "Individual"
            "Name"        = "duoc-eval3-dev-mysql"
            "Owner"       = "Rafael Heneche"
            "Prefijo"     = "duoc-eval3-dev"
            "Project"     = "Eval3"
        }
        # (73 unchanged attributes hidden)
    }

  # module.alb_sg.aws_security_group.this has changed
  ~ resource "aws_security_group" "this" {
        id                     = "sg-0e94a6bd0d5296fcb"
        name                   = "duoc-eval3-dev-alb-sg"
      ~ tags                   = {
            "Asignatura"  = "AUY1103"
            "Environment" = "DEV"
          ~ "Evaluacion"  = "EFT" -> "MANUAL-DRIFT"
            "ManagedBy"   = "Terraform"
            "Modalidad"   = "Individual"
            "Name"        = "duoc-eval3-dev-alb-sg"
            "Owner"       = "Rafael Heneche"
            "Prefijo"     = "duoc-eval3-dev"
            "Project"     = "Eval3"
        }
      ~ tags_all               = {
          ~ "Evaluacion"  = "EFT" -> "MANUAL-DRIFT"
            # (8 unchanged elements hidden)
        }
        # (9 unchanged attributes hidden)
    }


This is a refresh-only plan, so Terraform will not take any actions to undo
these. If you were expecting these changes then you can apply this plan to
record the updated values in the Terraform state without changing any remote
objects.

plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # module.alb_sg.aws_security_group.this will be updated in-place
  ~ resource "aws_security_group" "this" {
        id                     = "sg-0e94a6bd0d5296fcb"
        name                   = "duoc-eval3-dev-alb-sg"
      ~ tags                   = {
            "Asignatura"  = "AUY1103"
            "Environment" = "DEV"
          ~ "Evaluacion"  = "MANUAL-DRIFT" -> "EFT"
            "ManagedBy"   = "Terraform"
            "Modalidad"   = "Individual"
            "Name"        = "duoc-eval3-dev-alb-sg"
            "Owner"       = "Rafael Heneche"
            "Prefijo"     = "duoc-eval3-dev"
            "Project"     = "Eval3"
        }
      ~ tags_all               = {
          ~ "Evaluacion"  = "MANUAL-DRIFT" -> "EFT"
            # (8 unchanged elements hidden)
        }
        # (9 unchanged attributes hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
module.alb_sg.aws_security_group.this: Modifying... [id=sg-0e94a6bd0d5296fcb]
module.alb_sg.aws_security_group.this: Modifications complete after 1s [id=sg-0e94a6bd0d5296fcb]

Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

aws_lb_target_group_attachment.attachment_backend[0]: Refreshing state... [id=arn:aws:elasticloadbalancing:us-east-1:820630621060:targetgroup/duoc-eval3-dev-tg-api/2e672cee98a67322,i-0f858a49190922e27,80]

No changes. Your infrastructure matches the configuration.

Terraform has compared your real infrastructure against your configuration
and found no differences, so no changes are needed.
Releasing state lock. This may take a few moments...
```

---

## 7. Técnicas de Debugging y Resolución de Fallos

Terraform dispone de la variable `TF_LOG` (niveles `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`) junto a `TF_LOG_PATH` para volcar trazas internas del grafo de dependencias y llamadas al proveedor AWS, complementadas por `terraform validate`, `terraform fmt -check` y `terraform console`.

| # | Incidencia / Falla Diagnosticada | Herramienta de Debugging | Causa Raíz y Corrección Aplicada |
|---|---|---|---|
| 1 | `Error: Invalid value for variable ssh_cidr_override = "999.999.1.1/32"` | `terraform plan` + `validation` | El octeto `999` excede el rango IPv4; la regla `can(cidrhost()) && can(cidrnetmask())` rechazó el despliegue antes de tocar AWS. |
| 2 | `Error: Invalid value for variable instance_type_override = "t2.nano"` | `terraform plan` + `validation` | Tipo de instancia fuera de catálogo permitido; la regla `contains(["t3.micro","t3.small","t3.medium"])` bloqueó el plan. |
| 3 | Desalineación de formato en `dev.tfvars` y cambio dinámico de IP pública ISP (`179.49.210.112 -> .106 -> .109`) | `terraform fmt -check` + `TF_LOG=DEBUG` + `console` | Se ejecutó `terraform fmt -recursive` corrigiendo `dev.tfvars`, y se mitigó la volatilidad de `data.http.my_ip` mediante `var.ssh_cidr_override` + `coalesce()`. |

```text

System.Management.Automation.RemoteException
Error: Invalid value for variable
System.Management.Automation.RemoteException
  on variables.tf line 140:
 140: variable "ssh_cidr_override" {
    ├────────────────
    │ var.ssh_cidr_override is "999.999.1.1/32"
System.Management.Automation.RemoteException
ssh_cidr_override debe ser null o un bloque CIDR IPv4 válido (ej.
186.10.20.30/32).
System.Management.Automation.RemoteException
This was checked by the validation rule at variables.tf:146,3-13.
Releasing state lock. This may take a few moments...

---
        }
        # (9 unchanged attributes hidden)
    }

Plan: 0 to add, 3 to change, 0 to destroy.
System.Management.Automation.RemoteException
Error: Invalid value for variable
System.Management.Automation.RemoteException
  on variables.tf line 116:
 116: variable "instance_type_override" {
    ├────────────────
    │ var.instance_type_override is "t2.nano"
System.Management.Automation.RemoteException
instance_type_override debe ser null, 't3.micro', 't3.small' o 't3.medium'.
System.Management.Automation.RemoteException
This was checked by the validation rule at variables.tf:122,3-13.
Releasing state lock. This may take a few moments...

3. Captura de trazas con TF_LOG=DEBUG y TF_LOG_PATH durante terraform validate:
Success! The configuration is valid.


--- Extracto relevante de tf_debug_trace.log ---
2026-12-15T00:13:56.445-0300 [INFO]  Terraform version: 1.17.3
2026-12-15T00:13:56.513-0300 [INFO]  CLI args: []string{"C:\\Users\\Katty\\AppData\\Local\\Microsoft\\WinGet\\Packages\\Hashicorp.Terraform_Microsoft.Winget.Source_8wekyb3d8bbwe\\terraform.exe", "-chdir=C:\\Users\\Katty\\.gemini\\antigravity\\scratch\\AUY1103-EFT\\EFT", "validate", "-no-color"}
2026-12-15T00:13:56.540-0300 [DEBUG] Using GOMAXPROCS=8 for policy evaluation parallelism
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.integrantes_str (expand)" references: [local.integrantes_titulados (expand)]
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.integrantes_str (expand)" references: local.integrantes_titulados (expand)
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.backup_retention_period (expand)" references: [local.env_config (expand)]
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.backup_retention_period (expand)" references: local.env_config (expand)
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "var.snapshot_restauracion" references: []
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.rds_instance_class (expand)" references: [var.rds_instance_class_override local.env_config (expand)]
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.rds_instance_class (expand)" references: var.rds_instance_class_override
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.rds_instance_class (expand)" references: local.env_config (expand)
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.skip_final_snapshot (expand)" references: [local.es_prod (expand) var.environment var.conservar_datos]
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.skip_final_snapshot (expand)" references: local.es_prod (expand)
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.skip_final_snapshot (expand)" references: var.environment
2026-12-15T00:13:56.540-0300 [DEBUG] ReferenceTransformer: "local.skip_final_snapshot (expand)" references: var.conservar_datos
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "var.ssh_cidr_override" references: []
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "var.aws_region" references: []
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "var.db_username" references: []
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "var.environment" references: []
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: [var.environment local.integrantes_str (expand) var.empresa var.proyecto local.prefijo (expand) var.vpc_cidr local.albs (expand) local.prefijo (expand) local.instance_type (expand) local.tags_comunes (expand)]
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: var.environment
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: local.integrantes_str (expand)
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: var.empresa
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: var.proyecto
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: local.prefijo (expand)
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: var.vpc_cidr
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: local.albs (expand)
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: local.prefijo (expand)
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: local.instance_type (expand)
2026-12-15T00:13:56.541-0300 [DEBUG] ReferenceTransformer: "module.servidor_estatico" references: local.tags_comunes (expand)
```

```text
﻿=== TERRAFORM CONSOLE Y FMT ===

1. Verificacion de formato (terraform fmt -check -recursive):
dev.tfvars

2. Evaluacion de expresiones en terraform console:
> local.prefijo
"duoc-eval3-dev"
> local.instance_type
"t3.micro"
> local.rds_instance_class
"db.t3.micro"
> local.admin_cidr
"179.49.210.106/32"
> local.public_subnets
[
  "10.10.0.0/24",
  "10.10.1.0/24",
]
> cidrhost(local.public_subnets[0], 1)
"10.10.0.1"
> local.albs["estatico"].nombre_alb
"duoc-eval3-dev-alb-web"
> local.tags_comunes
{
  "Asignatura" = "AUY1103"
  "Environment" = "DEV"
  "Evaluacion" = "EFT"
  "ManagedBy" = "Terraform"
  "Modalidad" = "Individual"
  "Owner" = "Rafael Heneche"
  "Prefijo" = "duoc-eval3-dev"
  "Project" = "Eval3"
}

3. Prueba de parametrizacion instance_type_override=t3.small (solo plan):
Acquiring state lock. This may take a few moments...
--- Prueba de override en tiempo real ---
  # module.servidor_backend[0].aws_instance.this will be updated in-place
  ~ resource "aws_instance" "this" {
        id                                   = "i-0f858a49190922e27"
      ~ instance_type                        = "t3.micro" -> "t3.small"
      ~ public_dns                           = "ec2-3-91-73-202.compute-1.amazonaws.com" -> (known after apply)
      ~ public_ip                            = "3.91.73.202" -> (known after apply)
        tags                                 = {
            "Asignatura"  = "AUY1103"
            "Environment" = "DEV"
            "Evaluacion"  = "EFT"
            "ManagedBy"   = "Terraform"
            "Modalidad"   = "Individual"
            "Name"        = "duoc-eval3-dev-backend-1"
            "Owner"       = "Rafael Heneche"
            "Prefijo"     = "duoc-eval3-dev"
            "Project"     = "Eval3"
        }
        # (38 unchanged attributes hidden)
Plan: 0 to add, 6 to change, 0 to destroy.

Changes to Outputs:
  ~ resumen_parametros_ambiente = jsonencode(
      ~ {
          ~ instance_type           = "t3.micro" -> "t3.small"
            # (9 unchanged attributes hidden)
        }
    )

─────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't
guarantee to take exactly these actions if you run "terraform apply" now.
Releasing state lock. This may take a few moments...
```

---

## 8. Cierre del Ciclo de Vida: Desmantelamiento

Para demostrar el control íntegro del ciclo de vida (`aprovisionamiento -> actualización in-place -> reconciliación de drift -> desmantelamiento`), se ejecutó `terraform destroy` respetando el grafo inverso de dependencias (primero attachments y listeners, luego instancias EC2, ALBs, RDS MySQL, Security Groups y finalmente la VPC), dejando el estado remoto S3 vacío y la cuenta AWS Academy sin costos residuales.

```text
﻿=== CIERRE DEL CICLO DE VIDA: TERRAFORM DESTROY (IL2.1.2) ===
data.http.my_ip: Reading...
random_id.snapshot_suffix: Refreshing state... [id=4K-utg]
random_password.db_password: Refreshing state... [id=none]
data.http.my_ip: Read complete after 1s [id=https://checkip.amazonaws.com]
...
aws_db_instance.mysql: Still destroying... [id=db-ELGRSZM5XR6VHWEJAW342LKVPU, 01m10s elapsed]
module.vpc.aws_internet_gateway.this[0]: Still destroying... [id=igw-0dc0a40310c98a3b0, 01m10s elapsed]
aws_db_instance.mysql: Still destroying... [id=db-ELGRSZM5XR6VHWEJAW342LKVPU, 01m20s elapsed]
module.vpc.aws_internet_gateway.this[0]: Still destroying... [id=igw-0dc0a40310c98a3b0, 01m20s elapsed]
aws_db_instance.mysql: Still destroying... [id=db-ELGRSZM5XR6VHWEJAW342LKVPU, 01m30s elapsed]
module.vpc.aws_internet_gateway.this[0]: Still destroying... [id=igw-0dc0a40310c98a3b0, 01m30s elapsed]
module.vpc.aws_internet_gateway.this[0]: Destruction complete after 1m31s
aws_db_instance.mysql: Still destroying... [id=db-ELGRSZM5XR6VHWEJAW342LKVPU, 01m40s elapsed]
aws_db_instance.mysql: Still destroying... [id=db-ELGRSZM5XR6VHWEJAW342LKVPU, 01m50s elapsed]
aws_db_instance.mysql: Destruction complete after 1m53s
aws_db_subnet_group.mysql: Destroying... [id=duoc-eval3-dev-rds-subnets]
random_id.snapshot_suffix: Destroying... [id=4K-utg]
random_password.db_password: Destroying... [id=none]
module.rds_sg.aws_security_group.this: Destroying... [id=sg-09836e5928c2cb715]
random_id.snapshot_suffix: Destruction complete after 0s
random_password.db_password: Destruction complete after 0s
aws_db_subnet_group.mysql: Destruction complete after 0s
module.vpc.aws_subnet.public[1]: Destroying... [id=subnet-0b08ff8e6311dc975]
module.vpc.aws_subnet.database[0]: Destroying... [id=subnet-073e5d96311e3c9d2]
module.vpc.aws_subnet.database[1]: Destroying... [id=subnet-035be46befa29375a]
module.vpc.aws_subnet.public[0]: Destroying... [id=subnet-03e047470fe6672a2]
module.rds_sg.aws_security_group.this: Destruction complete after 1s
module.backend_sg.aws_security_group.this: Destroying... [id=sg-088aca90ebfa2b893]
module.vpc.aws_subnet.database[1]: Destruction complete after 1s
module.vpc.aws_subnet.database[0]: Destruction complete after 2s
module.vpc.aws_subnet.public[0]: Destruction complete after 2s
module.vpc.aws_subnet.public[1]: Destruction complete after 2s
module.backend_sg.aws_security_group.this: Destruction complete after 1s
module.alb_sg.aws_security_group.this: Destroying... [id=sg-0e94a6bd0d5296fcb]
module.alb_sg.aws_security_group.this: Destruction complete after 1s
module.vpc.aws_vpc.this[0]: Destroying... [id=vpc-02714dc90b4a64995]
module.vpc.aws_vpc.this[0]: Destruction complete after 1s

Destroy complete! Resources: 43 destroyed.

--- Verificacion terraform state list post-destroy ---
Total recursos en estado: 0

--- Verificacion objeto terraform.tfstate en S3 post-destroy ---
2026-12-15 00:41:56       2274 terraform.tfstate
```

---