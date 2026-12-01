# Virtualizacao com Oracle VM VirtualBox (Debian 13)

Laboratorio pratico da disciplina de Sistemas Distribuidos (Analise e Desenvolvimento de Sistemas), focado na criacao de ambientes isolados de teste por meio de virtualizacao com Oracle VM VirtualBox e sistema operacional Debian 13.

---

## Contexto e Configuracao do Ambiente

A virtualizacao permite executar um sistema operacional dentro de outro sem necessidade de hardware adicional, facilitando testes controlados e seguros.

* Hospedeiro (Host): Windows 11
* Ferramenta de virtualizacao: Oracle VM VirtualBox (versao 7.2.20), instalada via CMD como Administrador usando winget
* Convidado (Guest): Debian 13 Trixie (64-bit)
* Recursos alocados: 2048 MB de memoria RAM e 20 GB de armazenamento virtual (VDI)

---

## Comando de Instalacao Utilizado

# Instalacao do Oracle VM VirtualBox via Prompt de Comando (Administrador)
winget install Oracle.VirtualBox

---

## Evidencia de Execucao

### Maquina virtual Debian 13 configurada e em execucao no VirtualBox
![Maquina virtual Debian 13 no VirtualBox](<Captura de tela 2026-10-06 080951.png>)

---

## Tecnologias e Conceitos

* Virtualizacao de sistemas operacionais e alocacao de recursos (RAM e disco)
* Oracle VM VirtualBox
* Debian 13 Trixie (64-bit)
* Windows 11 e CMD (winget)
