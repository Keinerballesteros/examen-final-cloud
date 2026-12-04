# Examen Final – Cloud Computing

Infraestructura como Código en AWS con **CloudFormation** y **GitHub Actions** para *CloudComputing Electiva S.A.*

**Integrantes**

| Integrante | Código | Responsabilidad |
|---|---|---|
| Keiner (Integrante 1) | 0000000 | Stacks S3, IAM, Security + `deploy.yml` |
| Santiago (Integrante 2) | 0000000 | Stacks EC2, ALB-ASG, Automation + `destroy.yml` |

## Estructura

```
.github/workflows/
  deploy.yml        # crea los 6 stacks en orden (solo desde main)
  destroy.yml       # borra los 6 stacks en orden inverso (manual, pide "DESTRUIR")
templates/
  s3.yml            # Stack 1 - bucket privado: app/, logs/deploy/, logs/debug/
  iam.yml           # Stack 2 - política (GetObject/PutObject), rol e Instance Profile
  security.yml      # Stack 3 - Security Groups (ALB, EC2 pública, instancias ASG)
  ec2.yml           # Stack 4 - EC2 + Elastic IP + UserData (Apache, app desde S3, logs a S3)
  alb-asg.yml       # Stack 5 - ALB, Target Group, Launch Template, ASG, Warm Pool
  automation.yml    # Stack 6 - 4 acciones programadas (+ Launch Template v2 vía AppVersion)
app/                # aplicación web que se empaqueta como app.zip y se sube a S3
README.md
```

## Orden de despliegue

S3 → IAM → SecurityGroups → EC2 → ALB-ASG → Automation

La destrucción va en orden inverso y vacía el bucket antes de borrarlo.

## Secretos requeridos (Settings → Secrets and variables → Actions)

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

Credenciales de un usuario IAM (no requieren session token).

## Nombres de los recursos (sufijo `keiner-santiago`)

| Stack | Recursos principales |
|---|---|
| S3-keiner-santiago | Bucket `s3-keiner-santiago-<id de cuenta>` |
| IAM-keiner-santiago | `Policy-S3-App-Logs-keiner-santiago`, `Role-EC2-S3-keiner-santiago`, `InstanceProfile-keiner-santiago` |
| SecurityGroups-keiner-santiago | `SG-ALB-keiner-santiago`, `SG-EC2-Publica-keiner-santiago`, `SG-ASG-Instancias-keiner-santiago` |
| EC2-keiner-santiago | `EC2-keiner-santiago`, `EIP-keiner-santiago` |
| ALB-ASG-keiner-santiago | `ALB-keiner-santiago`, `TG-keiner-santiago`, `LT-keiner-santiago`, `ASG-keiner-santiago` + Warm Pool |
| Automation-keiner-santiago | 4 acciones programadas sobre `ASG-keiner-santiago` |

## GitFlow

`feature/*` → PR → `develop` → PR → `main` (despliega). Ramas `main` y `develop` protegidas, 1 aprobación obligatoria del otro integrante.
