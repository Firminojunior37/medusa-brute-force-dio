# 🔐 Simulação de Ataque de Força Bruta com Medusa e Kali Linux

> Desafio de Projeto da DIO — Documentação prática de auditoria de segurança em ambiente controlado.

## 📌 Sobre o Projeto
Este repositório documenta a implementação de um laboratório de cibersegurança para simular ataques de força bruta e *password spraying* utilizando a ferramenta **Medusa** no **Kali Linux**. O alvo dos testes é a máquina vulnerável **Metasploitable 2** e a aplicação **DVWA** (Damn Vulnerable Web App).

O objetivo é compreender o funcionamento dos principais tipos de ataques de senha, a importância de wordlists e a aplicação de medidas de mitigação.

## 🧰 Ambiente do Laboratório
- **Hipervisor:** VirtualBox
- **Máquina Atacante:** Kali Linux (IP: `192.168.56.101`)
- **Máquina Alvo:** Metasploitable 2 (IP: `192.168.56.102`)
- **Rede:** Host-Only (isolada para segurança)

### Ferramentas Utilizadas
- `Medusa` (Ataques de força bruta)
- `Nmap` (Reconhecimento)
- `enum4linux` (Enumeração SMB)
- `smbclient` (Validação de acesso)

---

## 📖 Principais Tipos de Ataques
| Ataque | Descrição |
| :--- | :--- |
| **Password Spraying** | Testa uma única senha comum contra vários usuários para evitar bloqueio de conta. |
| **Credential Stuffing** | Usa combinações de e-mail/senha vazadas de outras brechas. |
| **Força Bruta** | Tenta todas as combinações possíveis de senhas para um usuário específico. |

---

## 🚀 Execução dos Testes (Passo a Passo)

### 1. Reconhecimento com Nmap
Descobrindo os serviços ativos no alvo:
```bash
nmap -sV -p 21,22,80,139,445 192.168.56.102
