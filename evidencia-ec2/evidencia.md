# Evidencia: rol de IAM para que EC2 lea un bucket de S3

**Autor:** Guillermo De Leon Rojano
**Bucket:** `reportes-guillermo-1806`
**Rol:** `ec2-lector-s3`
**Perfil de instancia:** `ec2-lector-s3`
**Política de permisos (en línea):** `leer-reportes`

> No se usó ninguna llave de acceso: el rol entrega credenciales temporales a la instancia.

---

## Archivos de políticas

### `confianza.json` (política de confianza)

Define **quién puede asumir el rol**: solo el servicio EC2.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### `permisos.json` (política de permisos)

Define **qué puede hacer el rol** una vez asumido: solo leer objetos de su propio bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::reportes-guillermo-1806/*"
    }
  ]
}
```

---

## Evidencia por paso

### Paso 7: error al crear el rol sin política de confianza

```bash
aws iam create-role --role-name ec2-lector-s3
```

![Paso 7: error por falta de --assume-role-policy-document](img/paso-07.png)

Error provocado a propósito: `create-role` exige `--assume-role-policy-document`. Un rol no puede existir sin decir quién puede asumirlo.

### Paso 9: crear el rol con la política de confianza

```bash
aws iam create-role --role-name ec2-lector-s3 --assume-role-policy-document file://confianza.json
```

![Paso 9: rol creado](img/paso-09.png)

El rol quedó creado y su `AssumeRolePolicyDocument` permite `sts:AssumeRole` solo al servicio `ec2.amazonaws.com`.

### Paso 13: política de permisos adjunta al rol

```bash
aws iam get-role-policy --role-name ec2-lector-s3 --policy-name leer-reportes
```

![Paso 13: política leer-reportes](img/paso-13.png)

La política `leer-reportes` solo permite `s3:GetObject` sobre `arn:aws:s3:::reportes-guillermo-1806/*`.

### Paso 16: descripción y etiqueta del rol

```bash
aws iam get-role --role-name ec2-lector-s3
```

![Paso 16: rol con descripción y etiquetas](img/paso-16.png)

El rol tiene la descripción "Rol para que EC2 lea reportes." y la sección `Tags`.

### Paso 19: el perfil de instancia contiene el rol

```bash
aws iam get-instance-profile --instance-profile-name ec2-lector-s3
```

![Paso 19: perfil de instancia con el rol](img/paso-19.png)

El perfil de instancia `ec2-lector-s3` tiene dentro el rol `ec2-lector-s3`. El perfil es el "contenedor" que permite conectar el rol a una instancia EC2.

### Paso 20: error al borrar el rol

```bash
aws iam delete-role --role-name ec2-lector-s3
```

![Paso 20: error DeleteConflict](img/paso-20.png)

Error provocado a propósito: `DeleteConflict - Cannot delete entity, must remove roles from instance profile first.` El rol sigue dentro del perfil de instancia, así que no se puede borrar. No se borró nada: el bucket, el rol y el perfil quedan creados para la práctica de EC2.

---

## Preguntas de reflexión

**1. ¿Qué diferencia hay entre la política de confianza y la política de permisos? ¿Qué pasaría si el rol tuviera solo una de las dos?**
La política de confianza responde "¿quién puede asumir este rol?" (aquí, el servicio EC2). La política de permisos responde "¿qué puede hacer quien lo asuma?" (aquí, leer objetos del bucket). Si el rol tuviera solo la de confianza, EC2 podría asumirlo pero no tendría permiso para hacer nada en S3, y todo daría `AccessDenied`. Si tuviera solo la de permisos, nadie podría asumirlo, así que los permisos no servirían; de hecho AWS ni siquiera deja crear el rol sin la de confianza, como se vio en el paso 7.

**2. ¿Por qué es más seguro que la instancia use un rol en vez de guardar una llave de acceso con `aws configure`?**
Porque con el rol no hay ninguna clave guardada en la máquina. La instancia recibe credenciales temporales que AWS rota solas, así que si alguien entra a la instancia o copia un archivo, esas credenciales caducan. Una llave de acceso es permanente hasta que alguien la borre, queda escrita en `~/.aws/credentials`, se puede filtrar (por ejemplo subiéndola por error a GitHub) y hay que rotarla a mano.

**3. Con la política `leer-reportes`, ¿la instancia podrá listar el contenido del bucket? ¿Y borrar `reporte.txt`? Explica por qué.**
No podrá hacer ninguna de las dos. La política solo permite `s3:GetObject`, que sirve para leer un objeto cuando se conoce su nombre. Listar el bucket necesita `s3:ListBucket` sobre el bucket mismo (sin `/*`), y borrar necesita `s3:DeleteObject`. Como en IAM todo lo que no está permitido explícitamente queda denegado, ambas darían `AccessDenied`.

**4. En el error del paso 20, ¿qué le falta por hacer antes de poder borrar el rol?**
Sacar el rol del perfil de instancia, porque mientras esté dentro no se puede borrar:

```bash
aws iam remove-role-from-instance-profile --instance-profile-name ec2-lector-s3 --role-name ec2-lector-s3
```

Además, como el rol tiene una política en línea, también habría que borrarla con `aws iam delete-role-policy` antes del `delete-role`. Después se puede borrar el perfil de instancia y el rol.

**5. Si mañana la instancia también necesita subir archivos al bucket, ¿qué cambiarías y en cuál de los dos archivos?**
Cambiaría `permisos.json` (la política de permisos), no `confianza.json`. Agregaría la acción `s3:PutObject` junto a `s3:GetObject`, con el mismo `Resource` del bucket:

```json
"Action": ["s3:GetObject", "s3:PutObject"]
```

La de confianza no cambia porque quien asume el rol sigue siendo el mismo servicio, EC2. Solo cambia lo que el rol puede hacer. Después habría que volver a aplicar la política con `aws iam put-role-policy`.

---

## Criterios de evaluación

| Criterio | Cumple |
|---|---|
| La política de confianza permite asumir el rol solo al servicio EC2 | Sí (`confianza.json` y paso 9) |
| La política de permisos solo permite `s3:GetObject` sobre su propio bucket | Sí (`permisos.json` y paso 13) |
| El rol tiene descripción y etiqueta | Sí (paso 16) |
| El perfil de instancia contiene el rol | Sí (paso 19) |
| Se evidencian los dos errores provocados (pasos 7 y 20) | Sí |
| El bucket, el rol y el perfil quedaron creados para la práctica de EC2 | Sí (bucket `reportes-guillermo-1806`, rol y perfil `ec2-lector-s3`) |
| Las preguntas están respondidas con sus propias palabras | Sí |
