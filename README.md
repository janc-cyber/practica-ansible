# Práctica Ansible + Docker

Automatización de configuración de servidores usando **Ansible** y **Docker**.

## Descripción

En esta práctica se utilizó Docker para simular 5 servidores Ubuntu, y Ansible para automatizar su configuración desde un controlador central.

## Arquitectura
```
Ansible Controller (WSL/Ubuntu)
        |
        |-- SSH --> ubuntu-server-1 (puerto 2221)
        |-- SSH --> ubuntu-server-2 (puerto 2222)
        |-- SSH --> ubuntu-server-3 (puerto 2223)
        |-- SSH --> ubuntu-server-4 (puerto 2224)
        |-- SSH --> ubuntu-server-5 (puerto 2225)
```

## Requisitos previos

- Windows con WSL2 (Ubuntu)
- Docker Desktop
- Ansible
- sshpass

## Instalación

### 1. Clonar el repositorio
```bash
git clone https://github.com/TU_USUARIO/practica-ansible-docker.git
cd practica-ansible-docker
```

### 2. Levantar los servidores Docker
```bash
docker compose up -d --build
```

### 3. Instalar dependencias
```bash
sudo apt install ansible sshpass -y
```

### 4. Verificar conexión
```bash
ansible all -m ping
```

### 5. Ejecutar el playbook
```bash
ansible-playbook sitio.yml
```

## Estructura del proyecto
```
practica-ansible-docker/
├── Dockerfile          # Imagen Ubuntu con SSH y usuario ansible
├── docker-compose.yml  # 5 servidores Ubuntu
├── ansible.cfg         # Configuración de Ansible
├── inventario.ini      # Inventario de servidores
├── sitio.yml           # Playbook principal
└── README.md           # Documentación
```

## Tareas automatizadas

| Tarea | Descripción |
|-------|-------------|
| Actualizar APT | Actualiza todos los paquetes del sistema |
| Crear usuario | Crea el usuario `itla` en cada servidor |
| Crear carpeta | Crea `/home/itla/app` en cada servidor |
| Crear archivo | Crea `hola.txt` dentro de `/home/itla/app` |
| Instalar apps | Instala `cowsay` y `htop` |

## Resultado esperado
```
PLAY RECAP
ubuntu-server-1 : ok=6  changed=5  unreachable=0  failed=0
ubuntu-server-2 : ok=6  changed=5  unreachable=0  failed=0
ubuntu-server-3 : ok=6  changed=5  unreachable=0  failed=0
ubuntu-server-4 : ok=6  changed=5  unreachable=0  failed=0
ubuntu-server-5 : ok=6  changed=5  unreachable=0  failed=0
```

## Tecnologías usadas

- [Ansible](https://www.ansible.com/)
- [Docker](https://www.docker.com/)
- [Ubuntu 22.04](https://ubuntu.com/)
- WSL2 (Windows Subsystem for Linux)

## Autor

Jose Natera — ITLA


## Fotos 


