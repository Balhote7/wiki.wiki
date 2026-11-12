# Configuração de Rede no VirtualBox

## 1. Introdução

O VirtualBox permite configurar a ligação de rede das máquinas virtuais, possibilitando o acesso à Internet e a comunicação com outros computadores.

## 2. Modos de rede

**NAT**

Permite à máquina virtual aceder à Internet através da ligação do computador principal.

**Bridged Adapter**

Permite que a máquina virtual apareça na rede física como se fosse outro computador.

**Host-only Adapter**

Permite a comunicação entre o computador principal e a máquina virtual.

**Internal Network**

Permite a comunicação entre máquinas virtuais ligadas à mesma rede interna.

## 3. Alterar a configuração

1. Abrir o VirtualBox.
2. Selecionar a máquina virtual.
3. Clicar em Settings.
4. Escolher Network.
5. Selecionar Adapter 1.
6. Ativar Enable Network Adapter.
7. Escolher o modo de rede pretendido.
8. Guardar as alterações.

## Conclusão

A configuração de rede permite adaptar as máquinas virtuais às necessidades de cada utilização.