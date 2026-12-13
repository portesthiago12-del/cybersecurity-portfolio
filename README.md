# cybersecurity-portfolio
Análise de ameaças pessoais, Cyber Kill Chain e plano de mitigação com foco em SOC / Blue Team.
# 🔍 Personal Security Audit Report (Auditoria de Segurança Pessoal)

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)
![Metodologia](https://img.shields.io/badge/Metodologia-Scope%20%3E%20Intelligence%20%3E%20Exposure%20%3E%20Severity%20%3E%20Remediation-blue)
![Foco](https://img.shields.io/badge/Foco-Blue%20Team%20%2F%20SOC%20%2F%20OPSEC-informational)

**Auditor:** Thiago Miranda Portes  
**Data da Auditoria:** 08/06/2026  
**Tipo de Avaliação:** *Personal Digital Security Assessment*  
**Metodologia:** `Scope > Intelligence > Exposure > Severity > Remediation`

> **Nota de OPSEC e Portfólio:** Este relatório faz parte de um portfólio prático voltado à área de cibersegurança (*Blue Team* / SOC). Por questões de segurança operacional (*OPSEC*) e privacidade, endereços de e-mail pessoais, identificadores de rede doméstica e nomes específicos de dispositivos foram sanitizados e substituídos por placeholders representativos.

---

## 📋 Índice
1. [Escopo da Auditoria](#1-escopo-da-auditoria)
2. [Resumo Executivo](#2-resumo-executivo)
3. [Achados e Classificação de Severidade](#3-achados-e-classificação-de-severidade)
4. [Ações Executadas Durante a Auditoria](#4-ações-executadas-durante-a-auditoria)
5. [Plano de Remediação](#5-plano-de-remediação)
6. [Visão SOC: Conexão com a Rotina Defensiva](#6-visão-soc-conexão-com-a-rotina-defensiva)

---

## 1. Escopo da Auditoria

* **E-mail principal avaliado:** `usuario.principal@exemplo.com`
* **Contas-chave:** Google, LinkedIn
* **Dispositivos principais:** Smartphone Android (linha A) e Notebook pessoal/estudos
* **Rede avaliada:** Rede Wi-Fi doméstica (`Home-WiFi-Lab`)

---

## 2. Resumo Executivo

A avaliação não identificou credenciais expostas ou vazamentos públicos associados ao e-mail testado no momento da verificação. A postura geral de segurança da conta principal apresentou base sólida, sendo recomendada a manutenção preventiva de configurações locais, autenticação multifator (MFA), higiene de sessões/aplicativos conectados e revisão periódica de senhas.

---

## 3. Achados e Classificação de Severidade

> *Nota:* Os itens abaixo consolidam a matriz de severidade aplicada durante a auditoria para classificar riscos em contas e dispositivos de uso pessoal.

### 🔴 CRITICAL (Crítico)
* `[ ]` Conta de e-mail principal sem autenticação em duas etapas (2FA/MFA) habilitada.
* `[ ]` Reutilização da mesma senha em múltiplas contas, especialmente contas financeiras ou de recuperação.

### 🟠 HIGH (Alto)
* `[ ]` E-mail ou *hash* de senha presente em vazamentos públicos conhecidos (*data breaches*), exigindo troca imediata e rotação de credenciais.
* `[ ]` Sessão ativa desconhecida ou com geolocalização/IP atípico em conta principal.

### 🟡 MEDIUM (Médio)
* `[ ]` Aplicativos de terceiros (conexões OAuth) com acesso concedido há mais de 12 meses sem uso ou auditoria.
* `[ ]` Exposição do endereço de e-mail em serviços antigos ou fontes públicas via reconhecimento passivo (OSINT).

### 🔵 LOW (Baixo)
* `[ ]` Contas antigas ou inativas vinculadas a e-mails anteriores que ainda permanecem ativas.
* `[ ]` Ajustes de privacidade ou alertas de notificação que podem ser refinados para maior visibilidade.

---

## 4. Ações Executadas Durante a Auditoria

* `[x]` Verificação de exposição inicial do e-mail principal em bases públicas de vazamentos.
* `[x]` Revisão da postura geral de segurança das contas-chave (Google e LinkedIn) e dispositivos do escopo.
* `[ ]` Validação de autenticador 2FA em todas as contas críticas (revisão contínua).
* `[ ]` Encerramento de sessões não reconhecidas e revogação de acessos OAuth antigos (revisão contínua).

---

## 5. Plano de Remediação

### Esta Semana (Curto Prazo)
* `[ ]` Confirmar se a verificação em duas etapas (2FA) está ativa e configurada com método seguro na conta de e-mail principal.
* `[ ]` Revisar se a senha da conta principal é forte, única e não é reutilizada em outros serviços.

### Este Mês (Médio Prazo)
* `[ ]` Verificar outros e-mails antigos ou secundários em bases de vazamentos conhecidos (ex.: *Have I Been Pwned*).
* `[ ]` Auditar configurações da conta e remover aplicativos/permissões de terceiros que não são mais necessários.

---

## 6. Visão SOC: Conexão com a Rotina Defensiva

Na atuação de um **Analista de SOC Júnior**, auditorias de exposição e higiene de contas seguem a mesma lógica de **redução de superfície de ataque** e **triagem baseada em risco**:
* **Priorização:** Falhas de autenticação em contas críticas têm precedência sobre ajustes em contas secundárias ou inativas.
* **Rastreabilidade:** Registrar escopo, data, método, achados e remediação mantém o processo auditável.
* **Revisão Contínua:** A higiene de acessos, sessões e credenciais exige checagens recorrentes.
