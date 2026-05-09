<div align="center">

<img src="https://img.shields.io/badge/OWASP-Top%2010-red?style=for-the-badge&logo=owasp&logoColor=white" alt="OWASP"/>
<img src="https://img.shields.io/badge/2026-Edition-orange?style=for-the-badge" alt="2026"/>
<img src="https://img.shields.io/badge/Focus-80%25%20Prática-green?style=for-the-badge" alt="Prático"/>
<img src="https://img.shields.io/badge/Idioma-Português-blue?style=for-the-badge" alt="PT-BR"/>

# 🛡️ OWASP Top 10 — Guia Prático 2026

### O guia mais completo em português sobre as 10 principais vulnerabilidades web  
### com teoria objetiva e código real para exploração **e** defesa.

<br/>

[![Stars](https://img.shields.io/github/stars/Deepaudit/owasp-top10-pratico?style=social)](https://github.com/SEU_USER/owasp-top10-pratico)
[![Forks](https://img.shields.io/github/forks/Deepaudit/owasp-top10-pratico?style=social)](https://github.com/SEU_USER/owasp-top10-pratico)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

---

## ⚠️ Aviso Legal / Disclaimer

> **Este repositório é EXCLUSIVAMENTE para fins educacionais.**
> 
> Todo o conteúdo destina-se a profissionais de segurança, desenvolvedores e estudantes que desejam **entender e prevenir** vulnerabilidades em sistemas que **possuem autorização para testar**.
>
> O uso destas técnicas em sistemas sem autorização expressa é **crime** (Lei 12.737/2012 — Lei Carolina Dieckmann, e Lei 14.155/2021 no Brasil). O autor não se responsabiliza pelo uso indevido deste conteúdo.

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [OWASP Top 10 — 2026](#-owasp-top-10--2026)
- [Como Usar os Labs](#-como-usar-os-labs)
- [Ferramentas Necessárias](#-ferramentas-necessárias)
- [Roadmap de Estudos](#-roadmap-de-estudos)
- [Contribuindo](#-contribuindo)
- [Recursos Adicionais](#-recursos-adicionais)
- [Autor](#-autor)

---

## 🎯 Sobre o Projeto

Este repositório nasceu de uma necessidade clara: a maioria dos conteúdos sobre OWASP Top 10 em português é **excessivamente teórico** ou usa exemplos genéricos que não refletem cenários reais.

**Nossa abordagem é diferente:**

```
📖 Teoria    ████░░░░░░░░░░░░░░░░  20%   — Conceitos essenciais, sem enrolação
💻 Prática   ████████████████░░░░  80%   — Código real, comandos, exploração e defesa
```

Cada vulnerabilidade contém:
- ✅ **Código vulnerável** comentado (com a explicação do por quê é inseguro)
- ✅ **Como explorar** (payloads, ferramentas, comandos reais)
- ✅ **Código seguro** com a correção aplicada
- ✅ **Lab Docker** para praticar sem riscos
- ✅ **Checklist de prevenção** direto ao ponto

---

## 📁 Estrutura do Repositório

```
owasp-top10-pratico/
│
├── 📂 vulnerabilities/
│   ├── 01-broken-access-control/      # A01 — Quebra de Controle de Acesso
│   ├── 02-cryptographic-failures/     # A02 — Falhas Criptográficas
│   ├── 03-injection/                  # A03 — Injeção (SQL, XSS, Command, Prompt)
│   ├── 04-insecure-design/            # A04 — Design Inseguro
│   ├── 05-security-misconfiguration/  # A05 — Configuração Incorreta
│   ├── 06-vulnerable-components/      # A06 — Componentes Vulneráveis
│   ├── 07-auth-failures/              # A07 — Falhas de Autenticação
│   ├── 08-software-data-integrity/    # A08 — Integridade de Software e Dados
│   └── 09-10-logging-ssrf/            # A09 + A10 — Logging & SSRF
│
├── 📂 labs/
│   ├── docker-compose.yml             # Ambiente completo de laboratório
│   └── sql/init.sql                   # Banco de dados para labs de SQLi
│
├── 📂 tools/
│   └── ARSENAL.md                     # Guia completo de ferramentas
│
└── README.md                          # Este arquivo
```

---

## 🔟 OWASP Top 10 — 2026

| # | Vulnerabilidade | Risco | Arquivo |
|---|----------------|-------|---------|
| 🔓 A01 | **Quebra de Controle de Acesso** | 🔴 Crítico | [Ver →](vulnerabilities/01-broken-access-control/README.md) |
| 🔐 A02 | **Falhas Criptográficas** | 🔴 Crítico | [Ver →](vulnerabilities/02-cryptographic-failures/README.md) |
| 💉 A03 | **Injeção** (SQL, XSS, Command, Prompt) | 🔴 Crítico | [Ver →](vulnerabilities/03-injection/README.md) |
| 🏗️ A04 | **Design Inseguro** | 🟠 Alto | [Ver →](vulnerabilities/04-insecure-design/README.md) |
| ⚙️ A05 | **Configuração Incorreta de Segurança** | 🟠 Alto | [Ver →](vulnerabilities/05-security-misconfiguration/README.md) |
| 📦 A06 | **Componentes Vulneráveis e Desatualizados** | 🟠 Alto | [Ver →](vulnerabilities/06-vulnerable-components/README.md) |
| 🔑 A07 | **Falhas de Identificação e Autenticação** | 🟠 Alto | [Ver →](vulnerabilities/07-auth-failures/README.md) |
| 🔏 A08 | **Falhas de Integridade de Software e Dados** | 🟡 Médio | [Ver →](vulnerabilities/08-software-data-integrity/README.md) |
| 📊 A09 | **Falhas de Monitoramento e Registro** | 🟡 Médio | [Ver →](vulnerabilities/09-10-logging-ssrf/README.md) |
| 🌐 A10 | **Server-Side Request Forgery (SSRF)** | 🟡 Médio | [Ver →](vulnerabilities/09-10-logging-ssrf/README.md) |

---

## 🧪 Como Usar os Labs

### Pré-requisitos

```bash
# Docker e Docker Compose
docker --version    # >= 24.0
docker compose version  # >= 2.0

# Git
git clone https://github.com/SEU_USER/owasp-top10-pratico.git
cd owasp-top10-pratico
```

### Subindo o Ambiente de Lab

```bash
# Iniciar todos os serviços vulneráveis
cd labs/
docker compose up -d

# Verificar se está tudo rodando
docker compose ps
```

### URLs do Laboratório

| Serviço | URL | Propósito |
|---------|-----|-----------|
| 🐐 WebGoat | http://localhost:8080/WebGoat | OWASP Top 10 interativo |
| 🧃 Juice Shop | http://localhost:3000 | CTF estilo e-commerce |
| 🦆 DVWA | http://localhost:8081 | Clássico, todas as vulns |
| 🟢 NodeGoat | http://localhost:4000 | Node.js vulnerável |
| 📊 Kibana | http://localhost:5601 | Dashboard de segurança |
| 🕷️ ZAP | http://localhost:8082 | Proxy de interceptação |

### Workflow de Estudo Recomendado

```
1. 📖 Leia a teoria (README da vulnerabilidade)
      ↓
2. 🔴 Analise o código vulnerável
      ↓
3. 💥 Reproduza o exploit no lab Docker
      ↓
4. 🟢 Estude e implemente a correção
      ↓
5. ✅ Confira o checklist de prevenção
      ↓
6. 🎯 Pratique no Juice Shop / WebGoat
```

---

## 🛠️ Ferramentas Necessárias

### Essenciais (gratuitas)
```bash
# Burp Suite Community Edition
# Download: https://portswigger.net/burp/communitydownload

# OWASP ZAP
brew install zaproxy  # macOS
sudo apt install zaproxy  # Ubuntu

# SQLMap
pip install sqlmap

# Nuclei
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest

# Ffuf (fuzzing)
go install github.com/ffuf/ffuf/v2@latest
```

### Script de instalação completa
> Ver [tools/ARSENAL.md](tools/ARSENAL.md) para instalação completa de todas as ferramentas.

---

## 🗺️ Roadmap de Estudos

### 🟢 Iniciante (2-4 semanas)
- [ ] A03 — SQL Injection (base de tudo)
- [ ] A03 — XSS Refletido e Armazenado
- [ ] A05 — Configurações padrão e headers de segurança
- [ ] A07 — Autenticação básica e sessões
- [ ] Praticar no DVWA com dificuldade "Low"

### 🟡 Intermediário (4-8 semanas)
- [ ] A01 — IDOR e escalada de privilégio
- [ ] A02 — Criptografia e hashing de senhas
- [ ] A04 — Rate limiting e lógica de negócio
- [ ] A07 — JWT attacks e MFA
- [ ] A10 — SSRF básico e metadata de cloud
- [ ] Praticar no OWASP Juice Shop

### 🔴 Avançado (2-3 meses)
- [ ] A08 — Supply chain e deserialização
- [ ] A09 — SIEM e detecção de anomalias
- [ ] A10 — SSRF + pivoting interno
- [ ] A06 — Análise de CVEs e exploração de componentes
- [ ] Resolver máquinas no HackTheBox / TryHackMe
- [ ] Participar de programas de Bug Bounty

---

## 📊 Cobertura de Conteúdo

```
A01 Broken Access Control    ████████████████████ 100%
A02 Cryptographic Failures   ████████████████████ 100%
A03 Injection                ████████████████████ 100%
A04 Insecure Design          ████████████████████ 100%
A05 Security Misconfiguration ███████████████████ 100%
A06 Vulnerable Components    ████████████████████ 100%
A07 Auth Failures            ████████████████████ 100%
A08 Software Integrity       ████████████████████ 100%
A09 Logging & Monitoring     ████████████████████ 100%
A10 SSRF                     ████████████████████ 100%
```

---

## 🤝 Contribuindo

Contribuições são muito bem-vindas! Este projeto vive da comunidade.

```bash
# 1. Fork o repositório
# 2. Crie sua branch
git checkout -b feature/nova-vulnerabilidade

# 3. Faça suas mudanças seguindo o padrão:
#    - 20% teoria, 80% código/prática
#    - Código vulnerável + exploração + código seguro
#    - Checklist de prevenção

# 4. Commit com mensagem descritiva
git commit -m "feat: adiciona lab de HTTP Request Smuggling"

# 5. Push e abra um Pull Request
git push origin feature/nova-vulnerabilidade
```

### Ideias para contribuição
- 🐛 Reportar erros ou informações desatualizadas
- 🌐 Novos exemplos em outras linguagens (Go, Rust, Java)
- 🧪 Novos labs Docker
- 📝 Melhorias na documentação
- 🔧 Scripts de automação para os labs

---

## 📚 Recursos Adicionais

### Documentação Oficial
- 📗 [OWASP Top 10 Oficial](https://owasp.org/Top10/)
- 📘 [OWASP Testing Guide v4.2](https://owasp.org/www-project-web-security-testing-guide/)
- 📙 [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

### Plataformas de Prática
| Plataforma | Nível | Custo | Foco |
|-----------|-------|-------|------|
| [PortSwigger Academy](https://portswigger.net/web-security) | Todos | Gratuito | Web |
| [TryHackMe](https://tryhackme.com) | Iniciante+ | Freemium | Geral |
| [HackTheBox](https://hackthebox.com) | Intermediário+ | Freemium | Geral |
| [PentesterLab](https://pentesterlab.com) | Todos | Freemium | Web |
| [VulnHub](https://vulnhub.com) | Intermediário+ | Gratuito | Máquinas |

### Referências por Vulnerabilidade
- [CWE Top 25](https://cwe.mitre.org/top25/)
- [NVD — CVE Database](https://nvd.nist.gov/)
- [Exploit-DB](https://exploit-db.com)
- [HackerOne Hacktivity](https://hackerone.com/hacktivity)

---

## 📄 Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE) para mais informações.

```
Você pode:
✅ Usar para fins educacionais
✅ Modificar e distribuir
✅ Usar em treinamentos corporativos (com atribuição)

Você NÃO pode:
❌ Usar para atacar sistemas sem autorização
❌ Remover os avisos de uso responsável
```

---

## 👤 Autor

<div align="center">

**Desenvolvido com 🛡️ para a comunidade de segurança brasileira**

Se este repositório te ajudou, considere dar uma ⭐ — isso ajuda outros desenvolvedores a encontrarem o conteúdo!

[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=for-the-badge&logo=github)](https://github.com/Deepaudit)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/Pablocyber)

</div>

---

<div align="center">
  <sub>
    Feito com ❤️ no Brasil 🇧🇷 | 
    <a href="https://owasp.org">OWASP Foundation</a> | 
    Conteúdo educacional — Use com responsabilidade
  </sub>
</div>
