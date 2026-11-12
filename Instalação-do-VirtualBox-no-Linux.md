# Instalação do VirtualBox no Linux

Neste exemplo será utilizada a distribuição Ubuntu.

## 1. Atualizar o sistema

Abrir o terminal e executar os seguintes comandos:

```bash
sudo apt update
sudo apt upgrade -y
```

## 2. Instalar o VirtualBox

Executar o seguinte comando:

```bash
sudo apt install virtualbox -y
```

## 3. Verificar a instalação

Executar:

```bash
virtualbox
```

Também é possível abrir a aplicação através do menu de aplicações do Ubuntu.

## 4. Consultar a versão

Para consultar a versão instalada:

```bash
VBoxManage --version
```

## Conclusão

O VirtualBox fica instalado no Ubuntu e pode ser utilizado para criar e executar máquinas virtuais.