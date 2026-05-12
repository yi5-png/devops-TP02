# TP02 — Gestión de usuarios y permisos

Usuario creado:

devops-deploy

Grupo:

deploy-team

Resultado del comando id:

uid=1001(devops-deploy) gid=1001(devops-deploy) groups=1001(devops-deploy),1002(deploy-team)


## Resultado de auditoría

[OK] Usuario 'devops-deploy' existe
[OK] Grupo 'deploy-team' existe
[OK] /opt/deploy-app/scripts → 750
[OK] /opt/deploy-app/logs → 770
[OK] /opt/deploy-app/config → 750
[OK] Puede LEER config
[OK] No puede ESCRIBIR config
[OK] Puede ESCRIBIR logs
[OK] Sin privilegios sudo
