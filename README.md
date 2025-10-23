# Projeto DIO: Simulação de Ataques de Força Bruta com Kali Linux

Este repositório documenta a execução do Desafio de Projeto "Entendendo o Desafio" da [Digital Innovation One](https://www.dio.me/). O objetivo foi aplicar conceitos de segurança ofensiva, especificamente ataques de força bruta, utilizando ferramentas do Kali Linux (como o Medusa) contra ambientes vulneráveis controlados (Metasploitable 2 e DVWA).

## 🎯 Objetivo do Desafio

O propósito deste projeto prático foi implementar, documentar e compartilhar uma simulação de cenários de ataque de força bruta. A execução envolveu a configuração de um laboratório virtual, o uso do Medusa contra diferentes serviços (FTP, Web Forms, SMB) e a documentação dos comandos, resultados e, o mais importante, as medidas de mitigação recomendadas.

## 🔧 Ferramentas e Ambiente

Para a realização deste desafio, o seguinte ambiente de laboratório foi configurado:

* **Virtualizador:** VirtualBox
* **Sistema Atacante:** Kali Linux (VM)
* **Sistemas-Alvo:**
    * Metasploitable 2 (VM) rodando no IP `192.168.55.35`
    * DVWA (Damn Vulnerable Web Application) rodando no IP `192.168.55.35`
* **Ferramenta Principal:** Medusa (para os ataques de força bruta)
* **Rede:** Configuração em modo "Rede Apenas de Hospedeiro" (Host-Only) para isolar o laboratório.

## 🚀 Execução e Resultados

A seguir, detalho os cenários de ataque simulados, os comandos utilizados e os resultados obtidos.

---

### Cenário 1: Ataque de Força Bruta em Serviço FTP (Metasploitable 2)

O primeiro teste teve como alvo o serviço FTP (ProFTPD) rodando na máquina Metasploitable 2 (`192.168.55.35`).

**1. Reconhecimento:**
Antes do ataque, foi verificado se o serviço estava ativo na porta 21.

nmap -sV -p 21 192.168.55.35

**2. Wordlists:**
Para este teste, utilizei listas de usuários e senhas simples:
* `usuarios.txt`: [Ex: root, admin, user, msfadmin]
* `senhas.txt`: [Ex: root, admin, password, 12345, msfadmin]

**3. Execução do Ataque (Medusa):**
O comando a seguir foi usado para testar múltiplas combinações de usuário e senha.
medusa -h 192.168.55.35 -U usuarios.txt -P senhas.txt -M ftp
*(Se você encontrou um usuário válido primeiro, como `msfadmin`, e só queria quebrar a senha, o comando seria:)*
medusa -h 192.168.55.35 -u msfadmin -P senhas.txt -M ftp

**4. Resultados:**
O Medusa identificou com sucesso as seguintes credenciais:
* **Usuário:** `msfadmin`
* **Senha:** `msfadmin`

### Cenário 2: Ataque em Formulário Web (DVWA)

O segundo cenário focou em um ataque de força bruta contra o formulário de login do DVWA (Nível Low), hospedado em `192.168.55.35`.

**1. Análise do Formulário:**
Foi necessário analisar o tráfego de login (usando o "Inspecionar Elemento" do navegador ou o Burp Suite) para identificar os parâmetros do formulário.

**2. Execução do Ataque (Medusa):**
O Medusa foi configurado para o módulo `web-form`. O desafio aqui foi identificar o "sinal de falha" (a mensagem que a página retorna quando o login falha).

Exemplo de comando para o DVWA
medusa -h 192.168.55.35 -u admin -P /usr/share/wordlists/rockyou.txt.gz -M web-form

-m FORM:"/dvwa/vulnerabilities/brute/"

-m PARAMS:"username=%USER%&password=%PASS%&Login=Login"

-m DENY-SIGNAL:"Username and/or password incorrect."

**4. Resultados:**
O ataque foi bem-sucedido, identificando a senha para o usuário `admin`:
* **Usuário:** `admin`
* **Senha:** `password`


### Cenário 3: Password Spraying em SMB (Metasploitable 2)

O último cenário simulou um ataque de "Password Spraying" contra o serviço SMB em `192.168.55.35`.

**1. Enumeração de Usuários (Opcional):**
Primeiro, enumerei possíveis usuários no alvo.

Exemplo com enum4linux (se disponível) ou nmap script
nmap --script smb-enum-users.nse -p 445 192.168.55.35

**2. Execução do Ataque (Medusa):**
Com uma lista de usuários (`usuarios_smb.txt`) e uma única senha comum (Ex: `123456` ou `Password123`), o Medusa foi executado.

medusa -h 192.168.55.35 -U usuarios_smb.txt -p '123456' -M smbnt

**4. Resultados:**
*O ataque encontrou 2 usuários com a senha '123456', demonstrando um grave risco.*


## 🛡️ Recomendações e Medidas de Mitigação

A execução desses ataques, mesmo em ambiente controlado, ressalta a importância de medidas de segurança robustas. Com base nos cenários, as seguintes mitigações são recomendadas:

1.  **Políticas de Senhas Fortes:** Exigir senhas complexas (combinação de maiúsculas, minúsculas, números e símbolos) e um comprimento mínimo (ex: 12-16 caracteres).
2.  **Bloqueio de Contas (Account Lockout):** Implementar uma política que bloqueie temporariamente uma conta após um número específico de tentativas de login falhas (ex: 5 tentativas).
3.  **CAPTCHA e Rate Limiting:** Em formulários web (como o DVWA), implementar CAPTCHA para distinguir humanos de bots e limitar a taxa de tentativas de login por IP.
4.  **Autenticação Multifator (MFA):** Sempre que possível, habilitar o MFA. Isso adiciona uma camada de segurança que, mesmo que a senha seja descoberta, impede o acesso não autorizado.
5.  **Monitoramento e Alertas:** Configurar logs para monitorar falhas de login excessivas e gerar alertas para a equipe de segurança.
6.  **Desabilitar Serviços Desnecessários:** Se o FTP ou SMB não são estritamente necessários, devem ser desabilitados para reduzir a superfície de ataque.

## 💡 Reflexões e Aprendizados

Este desafio foi uma excelente oportunidade para colocar em prática os conceitos teóricos de segurança.

Concluo este projeto com um entendimento muito mais tangível sobre os riscos dos ataques de força bruta e, principalmente, sobre a responsabilidade que temos em implementar defesas adequadas.

## ✍️ Autor

**Leandro de Oliveira Silva**

* LinkedIn: https://www.linkedin.com/in/leandro-oliveira-ti/ 
* GitHub: https://github.com/LeandroOliveira1990 

