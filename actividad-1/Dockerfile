FROM ubuntu:latest

ENV DEBIAN_FRONTEND=noninteractive

# Instalar SSH + Python (requisito de Ansible)
RUN apt-get update && \
    apt-get install -y --no-install-recommends openssh-server python3 sudo && \
    rm -rf /var/lib/apt/lists/*

# Crear usuario de Ansible con contraseña y da permisos de administrador
RUN useradd -m -s /bin/bash ansible && echo "ansible:ansible" | chpasswd && \
    usermod -aG sudo ansible

# Habilitar autenticación por contraseña (para el boletín ok aunque no es recomendable en producción)
RUN mkdir -p /var/run/sshd && \
    sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config && \
    sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config

# Generar host keys (necesarias para que SSH arranque)
RUN ssh-keygen -A

EXPOSE 22

CMD ["/usr/sbin/sshd","-D","-e"]
