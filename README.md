# 🔐 Kali Linux + Medusa Bruteforce Lab

Projeto prático utilizando Kali Linux e a ferramenta Medusa para simulação de ataques de força bruta em ambientes vulneráveis.

---

## 🎯 Objetivo

Simular ataques de força bruta em serviços como FTP, aplicações web (DVWA) e SMB, com o objetivo de compreender vulnerabilidades e aplicar medidas de mitigação.

---

## 🖥️ Ambiente

- Kali Linux (máquina atacante)
- Metasploitable 2 (máquina vulnerável)
- VirtualBox
- Rede: Host-only (isolada)

---

## 🛠️ Ferramentas

- Medusa
- DVWA
- FTP
- SMB
- Wordlists personalizadas

---

## ⚔️ Cenários de Ataque

### 🔹 1. Força Bruta em FTP

```bash
🔹 2. Ataque em Aplicação Web (DVWA)
Simulação de múltiplas tentativas de login
Identificação de credenciais fracas

📌 Resultado: Sistema vulnerável a ataques automatizados.

3. Password Spraying (SMB)
medusa -h 192.168.56.101 -U usuarios.txt -p 123456 -M smbnt
📌 Resultado: Usuários com senha fraca identificados.

📂 Wordlists
usuarios.txt

admin
user
test
msfadmin

senhas.txt

123456
admin
password
msfadmin

⚠️ Vulnerabilidades Identificadas
Senhas fracas
Falta de limitação de tentativas
Serviços expostos
🔒 Medidas de Mitigação
Uso de senhas fortes
Implementação de bloqueio por tentativas
Monitoramento de acessos
Restrição de serviços
Autenticação em dois fatores (2FA)

📚 Aprendizado

Este projeto permitiu compreender na prática como ataques de força bruta funcionam e a importância da segurança em sistemas.


medusa -h 192.168.56.101 -u msfadmin -P senhas.txt -M ftp
