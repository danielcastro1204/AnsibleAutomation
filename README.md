# Configuration automation with Ansible on a virtual machine in Azure

## Daniel Alejandro Castro Escobar - A00398005

### Infrastructure deployed with Terraform

Before starting automation with Ansible, a Linux virtual machine is deployed in Azure using Terraform. As part of this deployment, a network security group is configured to allow SSH traffic (through port 22) and port 8787 to access the application. The network definition in Terraform includes the security rules shown below:

![Network module in Terraform with SSH and RStudio rules](images/image2.png)

The resulting virtual machine has a public IP (`20.122.154.65`), the user `danielcastro`, and the password `Password123*`. These credentials will be used by Ansible to connect and provision the software.

### 1. Cloning the Ansible training repository

The first step is to obtain the playbooks and roles necessary for automation. The `git clone` command is used to download the `training-ansible` repository, and then the cloned directory is accessed.

```bash
git clone https://github.com/ChristianFlor/training-ansible.git
cd training-ansible
````

![Repository cloning](images/image1.png)

### 2. Configuring the Ansible inventory

Ansible needs to know the IP address, username, and password of the remote machine. To do this, the `inventory/hosts.ini` file is edited to define a group called `[azure_vm]` with the connection details.

```bash
sudo vim inventory/hosts.ini
```

![Editing the inventory file](images/image3.png)

The final content of the file is:

```ini
[azure_vm]
20.122.154.65 ansible_user=danielcastro ansible_ssh_pass=Password123*
```

![Inventory content](images/image4.png)

### 3. Installing sshpass

When specifying a plaintext password using `ansible_ssh_pass`, Ansible requires the `sshpass` tool to handle password-based authentication over SSH. For this reason, `sshpass` is installed on the control system.

```bash
sudo apt update
sudo apt install sshpass -y
```

![sshpass installation](images/image5.png)

The installation results in downloading the `sshpass` package in version 1.09-1.

### 4. Connectivity verification with the ping module

Before running complex playbooks, it is verified that Ansible can successfully connect to the remote VM using the `ping` module. This module does not perform an ICMP ping, but instead tests the SSH connection and the availability of Python on the remote side for automation.

```bash
ansible all -i inventory/hosts.ini -m ping
```

The result is successful:

```
20.122.154.65 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

![Successful ping result](images/image6.png)

The `"pong"` confirms that Ansible can authenticate and execute commands on the remote machine.

### 5. Installing Docker using a playbook

The repository contains a playbook called `install_docker.yml` that automates Docker installation on the VM. This playbook is responsible for updating the package cache, installing necessary dependencies, adding Docker’s official GPG key, adding the Docker repository, installing the Docker engine and starting and enabling the Docker service.

It is executed with elevated privileges to install packages and modify system services.

```bash
ansible-playbook -i inventory/hosts.ini playbooks/install_docker.yml --become
```

The execution is successful. All tasks finish with `ok` or `changed`, indicating that Docker was installed and is running correctly.

![Successful install\_docker.yml result](images/image7.png)

### 6. Running the Mario Bros container

Once Docker is installed, the second playbook (`run_container.yml`) is responsible for downloading a Docker image that contains a Mario Bros game and running a container from it.

```bash
ansible-playbook -i inventory/hosts.ini playbooks/run_container.yml --become
```

During execution, the following tasks are observed:

* `Gathering Facts`: Collects information from the remote system.
* `docker_container : Ejecutar Mario Bros`: Creates and runs the container with the game image.

The container task changes the system state (`changed=1`), indicating that the container was created and started.

![Execution of run\_container.yml playbook](images/image8.png)

At the end, the playbook shows the execution summary:

```
PLAY RECAP
20.122.154.65 : ok=2 changed=1 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

### 7. Final verification

To verify that the lab has been successfully completed, we navigate to the address `http://20.122.154.65:8787/`. At this address, the full Mario Bros game can be found.

![Mario Bros game running](images/image9.png)

This result confirms that the SSH connection with Ansible is successful, Docker was correctly installed on the remote VM, the container with the application was downloaded and executed without errors, and the full automation worked as expected.

### Conclusion

This lab demonstrates a fundamental practice of configuration automation using Ansible, complementing the infrastructure provisioning phase with Terraform. Together, both tools enable building complete deployment and configuration pipelines, which are frequently used in professional DevOps environments.