# lab-cicd · AIS86 Semana 14

Servicio **lab-fallas** desplegado en AWS **sin claves y sin tocar la consola**: todo entra por
git. Un merge a `main` construye la imagen, la sube a ECR y aplica la plantilla de
CloudFormation. Un PR que rompe el servicio no pasa.

- Cuenta AWS: `us-east-2` (Ohio)
- Stack de permisos: `github-oidc` (OIDC + 2 roles, se crea una sola vez a mano)
- Stack del servicio: `lab-iac` (VPC sin NAT, ALB, ECS Fargate con 2 tareas, logs)

## Estructura

```
app/                          Servicio FastAPI (Python) + Dockerfile
infra/servicio.yaml           Plantilla del servicio: VPC, ALB, ECS Fargate, logs
infra/github-oidc.yaml        Proveedor OIDC de GitHub + 2 roles (permisos)
.github/workflows/despliegue.yml   Pipeline: CI en cada PR, CD en cada push a main
```

## El pipeline

| Evento | Qué corre | Qué cambia en AWS |
|---|---|---|
| PR abierto o actualizado | solo CI (`revisar`) | nada |
| Merge / push a `main` | CI + CD (`desplegar`) | imagen nueva en ECR y servicio actualizado |
| Actions → *Run workflow* | CI + CD | si el stack no existe, lo crea entero |

**CI (`revisar`)**: `cfn-lint` de las plantillas, `docker build` de la app y prueba de humo
(arranca el contenedor y comprueba que `/health` responde 200). Si algo falla, la ejecución sale
en rojo y el merge queda bloqueado.

**CD (`desplegar`)**: pide credenciales temporales a AWS con **OIDC** (`id-token: write`, sin
secretos guardados), sube la imagen a ECR con la etiqueta igual a los 7 primeros caracteres del
commit, aplica `infra/servicio.yaml` con `--role-arn` y verifica que `GET /` responde con esa
versión.

### Dos roles, no uno

| Rol | Quién lo usa | Qué puede hacer |
|---|---|---|
| `RolPipeline` | GitHub Actions | subir imágenes a ECR y pedir cambios a un stack |
| `RolCloudFormation` | CloudFormation | crear y borrar red, ALB, ECS, logs y el rol de las tareas |

Si se robara el pase del pipeline, solo podría desplegar su plantilla en su stack durante una
hora. No hay ninguna clave de larga duración que robar.

## Endpoints

| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/` | `{"replica", "contador", "contador_en", "version", "lento", "equipo"}` |
| GET | `/health` | 200 `{"ok": true, ...}` (500 a propósito si `ROMPER_HEALTH=1`) |
| POST | `/crash` | mata el proceso (simula una caída) |
| POST | `/lento` | activa/desactiva el modo lento en esa réplica |

`contador` vive en memoria de la réplica: al recrear el stack vuelve a 1 y la URL del ALB cambia.

## Puesta en marcha desde cero

1. **Rol de ECS y repositorio de ECR** (una vez):

   ```bash
   aws iam create-service-linked-role --aws-service-name ecs.amazonaws.com
   aws ecr create-repository --repository-name lab-fallas
   ```

2. **Stack de permisos** (`infra/github-oidc.yaml`), con los datos del repositorio:

   ```bash
   aws cloudformation deploy --template-file infra/github-oidc.yaml \
     --stack-name github-oidc --capabilities CAPABILITY_IAM \
     --parameter-overrides "Repositorio=EQUIPO/lab-cicd" \
       "IdPropietario=<id del dueño>" "IdRepositorio=<id del repo>" "CrearProveedor=si"
   ```

3. **Variables del repositorio** (Settings → Secrets and variables → Actions → Variables), con las
   salidas del stack:

   | Variable | Salida del stack |
   |---|---|
   | `AWS_REGION` | `Region` |
   | `AWS_ROLE_ARN` | `RolPipelineArn` |
   | `CFN_ROLE_ARN` | `RolCloudFormationArn` |

   Son variables, no secretos: un ARN no da acceso a nadie que no sea este repositorio.

4. **Recrear todo desde git**: Actions → CI/CD → *Run workflow* sobre `main`. Nadie toca la consola.

## Flujo de trabajo

`main` está protegida: todo entra por PR con el check `revisar` en verde.

```bash
git switch -c <n>-mi-tarea
# ... cambios ...
git commit -am "Mi tarea"
git push -u origin <n>-mi-tarea
# abrir PR con "Closes #<n>"
```

## Coste y limpieza

Mientras el stack está encendido cuesta ≈ US$ 0.075 por hora (ALB + 2 tareas Fargate + IPv4
públicas ~ US$ 0.20–0.30 por laboratorio). Por eso **se destruye al terminar**:

```bash
aws cloudformation delete-stack --stack-name lab-iac
aws cloudformation wait stack-delete-complete --stack-name lab-iac
aws elbv2 describe-load-balancers --query "LoadBalancers[].LoadBalancerName"   # []
aws ecs list-clusters                                                          # []
```

El stack `github-oidc` no cobra (IAM) y se conserva. Las imágenes de ECR sobreviven al borrado
del stack porque están fuera de él; se borran al terminar el curso:

```bash
aws ecr delete-repository --repository-name lab-fallas --force
```

## Qué no va en el repositorio

Nada que dé acceso: claves de AWS, `.env`, tokens de API. Si una clave se sube por error, hay que
**desactivarla** en el servicio; borrarla del repositorio no basta porque queda en el historial.

---

AIS86 Arquitectura de Software · UNAMBA · Laboratorio S14
