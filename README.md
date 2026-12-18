# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio de Cibersegurança da **DIO**, documentando a configuração de um laboratório isolado, a execução controlada de testes de autenticação (força bruta e *password spraying*) e a análise de medidas de mitigação defensiva.

> **Aviso Legal:** Todos os testes descritos neste repositório foram executados exclusivamente em ambiente virtualizado e isolado (rede *Host-Only*), sem qualquer interação com sistemas externos ou de terceiros, estritamente para fins educacionais e de auditoria defensiva.

---

## 🎯 Objetivos de Aprendizagem

- Compreender o funcionamento de ataques de força bruta e *password spraying* em diferentes protocolos (FTP, HTTP e SMB).
- Configurar um laboratório seguro e isolado com **Kali Linux** e **Metasploitable 2** no VirtualBox.
- Utilizar o **Nmap** e o **Medusa** para reconhecimento e auditoria controlada de credenciais.
- Reconhecer vulnerabilidades comuns de autenticação e propor contramedidas práticas (Hardening).
- Documentar processos técnicos e evidências em portfólio no GitHub.

---

## 🏗️ Arquitetura do Laboratório

| Componente | Especificação |
| :--- | :--- |
| **Virtualizador** | Oracle VirtualBox (Rede Interna / Host-Only `192.168.56.0/24`) |
| **Máquina Atacante** | Kali Linux (`nmap`, `medusa`, `enum4linux`, `smbclient`) |
| **Máquina Alvo** | Metasploitable 2 (`192.168.56.102`) — `vsftpd`, `Samba` e `DVWA` |

---

## 📁 Estrutura do Repositório

```text
dio-cybersecurity-medusa-bruteforce/
├── images/
│   ├── 01-nmap-recon.png
│   ├── 02-ftp-bruteforce.png
│   ├── 03-smb-spraying.png
│   └── 04-dvwa-webform.png
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
├── scripts/
├── .gitignore
└── README.md

```

## ⚠️ Limitações do Ambiente

- Os testes utilizaram **wordlists reduzidas**, voltadas exclusivamente para validação de conceito.
- O alvo (`Metasploitable 2`) é intencionalmente vulnerável e não representa ambientes de produção modernos com WAF, *rate limiting* ou MFA ativos.
---

## 👤 Autor

**Anderson Lemos Ribeiro** — [@handerlr](https://github.com/handerlr)