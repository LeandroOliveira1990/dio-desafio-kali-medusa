# Projeto DIO: Simulação de Ataques de Força Bruta com Kali Linux

Este repositório documenta a execução do Desafio de Projeto "Entendendo o Desafio" da [Digital Innovation One](https://www.dio.me/). O objetivo foi aplicar conceitos de segurança ofensiva, especificamente ataques de força bruta, utilizando ferramentas do Kali Linux (como o Medusa) contra ambientes vulneráveis controlados (Metasploitable 2 e DVWA).

## 🎯 Objetivo do Desafio

O propósito deste projeto prático foi implementar, documentar e compartilhar uma simulação de cenários de ataque de força bruta. A execução envolveu a configuração de um laboratório virtual, o uso do Medusa contra diferentes serviços (FTP, Web Forms, SMB) e a documentação dos comandos, resultados e, o mais importante, as medidas de mitigação recomendadas.

## 🔧 Ferramentas e Ambiente

Para a realização deste desafio, o seguinte ambiente de laboratório foi configurado:

* **Virtualizador:** VirtualBox
* **Sistema Atacante:** Kali Linux (VM)
* **Sistemas-Alvo:**
    * Metasploitable 2 (VM)
    * DVWA (Damn Vulnerable Web Application) - *[Seja dentro do Metasploitable ou em outra VM]*
* **Ferramenta Principal:** Medusa (para os ataques de força bruta)
* **Rede:** Configuração em modo "Rede Apenas de Hospedeiro" (Host-Only) para isolar o laboratório.

## 🚀 Execução e Resultados

A seguir, detalho os cenários de ataque simulados, os comandos utilizados e os resultados obtidos.

---

### Cenário 1: Ataque de Força Bruta em Serviço FTP (Metasploitable 2)

O primeiro teste teve como alvo o serviço FTP (ProFTPD) rodando na máquina Metasploitable 2.

**1. Reconhecimento (Opcional):**
Antes do ataque, foi verificado se o serviço estava ativo na porta 21.
```bash
nmap -sV -p 21 [IP_DO_METASPLOITABLE]
