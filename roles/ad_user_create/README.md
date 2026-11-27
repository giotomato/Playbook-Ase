# AD User Create Role

## Descripción

Rol de Ansible para la creación automatizada de usuarios en Active Directory mediante AWX.

El rol valida la información recibida desde la Survey, verifica la existencia de objetos relacionados en Active Directory, evita duplicados, crea el usuario, replica membresías desde un usuario de referencia y valida el resultado final.

En caso de error durante la creación o validaciones posteriores, se ejecuta un rollback automático para eliminar el usuario creado durante la ejecución.

---

# Flujo de ejecución

```text
normalize.yml
      ↓
validation.yml
      ↓
reference_user.yml
      ↓
duplicate_checks.yml
      ↓
manager.yml
      ↓
create_user.yml
      ↓
rollback.yml (solo en caso de error)
```

---

# Variables de entrada (Survey AWX)

- given_names
- surnames
- sam_account_name
- upn_domain
- email_address
- temporary_password
- change_password_at_logon
- password_never_expires
- description
- office
- job_title
- department
- company
- manager_username
- employee_id
- reference_user
- request_ticket

---

# Ejemplo de variables AWX

```yaml
given_names: Juan Carlos
surnames: Rivera Lopez
sam_account_name: jrivera
upn_domain: ase.com
email_address: jrivera@ase.com
temporary_password: Temp#2026Seguro
change_password_at_logon: true
password_never_expires: false
description: Analista de Infraestructura
office: San Salvador
job_title: Infrastructure Analyst
department: TI
company: Ase
manager_username: privera
employee_id: EMP001234
reference_user: usuario_plantilla
request_ticket: REQ123456
```

---

# Ejemplo de ejecución desde AWX

```yaml
---
- name: Crear usuario AD
  hosts: Windows
  gather_facts: false

  collections:
    - microsoft.ad
    - ansible.windows

  roles:
    - ad_user_create
```

---

# Estructura del rol

```text
ad_user_create/
│
├── defaults/
│   └── main.yml
│
├── tasks/
│   ├── main.yml
│   ├── normalize.yml
│   ├── validation.yml
│   ├── reference_user.yml
│   ├── duplicate_checks.yml
│   ├── manager.yml
│   ├── create_user.yml
│   └── rollback.yml
│
├── handlers/
│   └── main.yml
│
└── README.md
```

---

# Variables generadas

## normalize.yml

```yaml
display_name
user_principal_name
final_email_address
normalized_given_names
normalized_surnames
normalized_sam_account_name
```

## reference_user.yml

```yaml
reference_user_object
destination_ou
reference_user_groups
```

## manager.yml

```yaml
manager_distinguished_name
```

## create_user.yml

```yaml
user_creation_result
final_user_result
```

---

# Validaciones implementadas

- Campos obligatorios
- Formato de nombres y apellidos
- Formato de correo electrónico
- Formato de sAMAccountName
- Formato de EmployeeID
- Dominio UPN autorizado
- Usuario plantilla existente
- Usuario plantilla habilitado
- Usuario nuevo diferente al usuario plantilla
- Manager existente
- Manager habilitado
- Manager diferente al usuario
- Duplicidad de usuario
- Duplicidad de correo
- Duplicidad de UPN
- Duplicidad de EmployeeID
- Complejidad mínima de contraseña
- Contraseña diferente al usuario

---

# Dependencias

```yaml
collections:
  - microsoft.ad
  - ansible.windows
```

---

# Credenciales requeridas

```yaml
ad_domain_server
ad_domain_username
ad_domain_password
```

Se recomienda administrarlas mediante credenciales de AWX y no dentro del repositorio.

---

# Rollback

El rollback se ejecuta únicamente si:

```yaml
rollback_on_failure: true
user_created_in_current_run: true
```

Si la creación falla, el rol elimina automáticamente el usuario creado durante esa ejecución y marca el Job como Failed.

---

# Resultado final

Al finalizar correctamente, el rol muestra:

- Ticket
- Nombre completo
- Usuario
- UPN
- Correo
- EmployeeID
- OU destino
- Manager
- Usuario plantilla
- Cantidad de grupos copiados
