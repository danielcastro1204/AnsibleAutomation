# Automatización de configuración con Ansible sobre máquina virtual en Azure

## Daniel Alejandro Castro Escobar - A00398005

### Infraestructura desplegada con Terraform

Antes de iniciar la automatización con Ansible, se despliega una máquina virtual Linux en Azure utilizando Terraform. Como parte de ese despliegue, se configura un grupo de seguridad de red que permite el tráfico SSH (a través del puerto 22) y el puerto 8787 para acceder a la aplicación. La definición de la red en Terraform incluye las reglas de seguridad mostradas a continuación:

![Módulo de red en Terraform con reglas SSH y RStudio](images/Image2.png)

La máquina virtual resultante tiene una IP pública (`20.122.154.65`), el usuario `danielcastro` y la contraseña `Password123*`. Estos datos serán utilizados por Ansible para conectarse y aprovisionar el software.

### 1. Clonación del repositorio de entrenamiento de Ansible

El primer paso consiste en obtener los playbooks y roles necesarios para la automatización. Se utiliza `git clone` para descargar el repositorio `training-ansible` y luego se ingresa al directorio clonado.

```bash
git clone https://github.com/ChristianFlor/training-ansible.git
cd training-ansible
```

![Clonación del repositorio](images/Image1.png)

### 2. Configuración del inventario de Ansible

Ansible necesita conocer la dirección IP, el usuario y la contraseña de la máquina remota. Para esto, se edita el archivo `inventory/hosts.ini` para definir un grupo llamado `[azure_vm]` con los datos de conexión.

```bash
sudo vim inventory/hosts.ini
```

![Edición del archivo de inventario](images/Image3.png)

El contenido final del archivo es:

```ini
[azure_vm]
20.122.154.65 ansible_user=danielcastro ansible_ssh_pass=Password123*
```

![Contenido del inventario](images/Image4.png)

### 3. Instalación de sshpass

Al momento de especificar una contraseña en texto plano mediante `ansible_ssh_pass`, Ansible requiere la herramienta `sshpass` para manejar la autenticación por contraseña a través de SSH. Por esta razón, se instala `sshpass` en el sistema de control.

```bash
sudo apt update
sudo apt install sshpass -y
```

![Instalación de sshpass](images/Image5.png)

La instalación resulta en que se descarga el paquete `sshpass` en su versión 1.09-1.

### 4. Verificación de conectividad con el módulo ping

Antes de ejecutar playbooks complejos, se comprueba que Ansible pueda conectarse correctamente a la VM remota mediante el módulo `ping`. Este módulo no realiza un ping ICMP, sino que prueba la conexión SSH y la disponibilidad de Python en el lado remoto para la automatización.

```bash
ansible all -i inventory/hosts.ini -m ping
```

El resultado es exitoso:

```
20.122.154.65 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

![Resultado del ping exitoso](images/Image6.png)

El `"pong"` confirma que Ansible puede autenticarse y ejecutar comandos en la máquina remota.

### 5. Instalación de Docker mediante playbook

El repositorio contiene un playbook llamado `install_docker.yml` que automatiza la instalación de Docker en la VM. Este playbook se encarga de:
- Actualizar la caché de paquetes.
- Instalar dependencias necesarias.
- Agregar la clave GPG oficial de Docker.
- Agregar el repositorio de Docker.
- Instalar el motor de Docker.
- Iniciar y habilitar el servicio Docker.

Se ejecuta con privilegios elevados para poder instalar paquetes y modificar servicios del sistema.

```bash
ansible-playbook -i inventory/hosts.ini playbooks/install_docker.yml --become
```

La ejecución es exitosa. Todas las tareas finalizan con `ok` o `changed`, indicando que Docker quedó instalado y funcionando correctamente.

![Resultado exitoso de install_docker.yml](images/Image7.png)

### 6. Ejecución del contenedor Mario Bros

Una vez instalado Docker, el segundo playbook (`run_container.yml`) se encarga de descargar una imagen de Docker que contiene un juego de Mario Bros y ejecutar un contenedor a partir de ella.

```bash
ansible-playbook -i inventory/hosts.ini playbooks/run_container.yml --become
```

Durante la ejecución, se observan las tareas:
- `Gathering Facts`: Esta recopila información del sistema remoto.
- `docker_container : Ejecutar Mario Bros`: Crea y ejecuta el contenedor con la imagen del juego.

La tarea del contenedor cambia el estado del sistema (`changed=1`), indicando que el contenedor fue creado y puesto en marcha.

![Ejecución del playbook run_container.yml](images/Image8.png)

Al finalizar, el playbook muestra el resumen de la ejecución:

```
PLAY RECAP
20.122.154.65 : ok=2 changed=1 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

### 7. Verificación final

Para comprobar que se ha desarrollado el laboratorio satisfactoriamente, nos dirigimos a la dirección `http://20.122.154.65:8787/`. En esta dirección se puede encontrar el juego completato de Mario Bros.

![Juego Mario Bros ejecutándose](images/Image9.png)

Este resultado confirma que la conexión SSH con Ansible es exitosa, que Docker se instaló correctamente en la VM remota, el contenedor con la aplicación se descargó y ejecutó sin errores, y que la automatización completa funcionó según lo esperado.

### Conclusión

Este laboratorio muestra una práctica fundamental de automatización de configuración utilizando Ansible, complementando la fase de aprovisonamiento de infraestructura con Terraform. Juntas, ambas herramientas permiten construir pipelines completos de despliegue y configuración, que son utilizados con frecuencia en entornos DevOps profesionales.