# Práctica 2do Parcial - Ansible

## Objetivo

Crear un laboratorio con dos servidores Ubuntu utilizando Docker y administrarlos mediante Ansible.

## Iniciar los contenedores

```bash
docker compose up -d
```

## Ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Captura de la ejecución

Agregar aquí una captura donde se muestre el PLAY RECAP con:

- server1
- server2
- failed=0
