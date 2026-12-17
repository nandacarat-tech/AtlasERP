# Memória do Projeto: NandaTech / Fernanda Caratanasov

Este documento é a fonte única de verdade compartilhada entre todas as conversas e sessões deste projeto no Antigravity.

---

## 1. Visão Geral e Objetivo
- **Nome do Projeto:** NandaTech / Portfólio & Landing Page Corporativa
- **Objetivo Principal:** Apresentar a NandaTech como hub de engenharia de software corporativa, automação inteligente e DevOps, com destaque principal para o **Atlas ERP** em produção e direcionamento de novos negócios e parcerias técnicas.
- **Público / Stakeholders:** Clientes corporativos B2B, gestores de tecnologia, recrutadores tech e parceiros de negócios.

---

## 2. Decisões Acordadas e Diretrizes Fixadas
- **Domínio Principal:** `nandatech.com.br` -> Landing Page Institucional e Vitrine Técnica da NandaTech.
- **Subdomínio do ERP:** `erpatlas.nandatech.com.br` -> Atlas ERP em produção com SSL no Firebase Hosting conectado ao Cloud Run (`southamerica-east1`).
- **Padrões de Design:** Identidade visual oficial NandaTech definida com logotipo Minimalista Executivo (monograma N angular em azul marinho e detalhe ascendente em ciano platina).
- **Visão de Negócios:** Estrutura escalável para múltiplos ERPs verticais MEI sob a marca NandaTech (`erpatlas`, `erpbeauty`, etc.).
- **Botão de Live Demo:** Destaque de conversão na Landing Page direcionando para `erpatlas.nandatech.com.br`.

---

## 3. Log de Conversas e Sessões

### Sessão Inicial (2026-11-02)
- **Tópico:** Inicialização da memória contínua do projeto.
- **O que foi realizado:** Estruturação do repositório de memória compartilhada.

### Sessão de Blindagem de Segurança e Pré-Produção do Atlas ERP (2026-11-11)
- **Tópico:** Resolução dos apontamentos da auditoria de pré-produção do Atlas ERP.
- **O que foi realizado:**
  - Imutabilidade da tabela `audit_logs` no ORM e Engine SQL.
  - Rota `/logout` estritamente POST (405 para GET).
  - ProxyFix configurado (`x_for=1, x_proto=1`) contra IP spoofing.
  - Implementação de `EmergencyAdminIdentity` com escopo restrito.
  - Remoção de verificação de senhas em texto plano; política de senhas fortes.
  - Suíte unificada de 162 testes executada com 100% de sucesso.

### Sessão de Implantação e Produção (2026-11-19)
- **Tópico:** Deploy definitivo no GCP Cloud Run (`southamerica-east1`) + Cloud SQL MySQL 8.4 LTS, povoamento de 500 clientes e frota, registro do domínio `nandatech.com.br`.
- **O que foi realizado:**
  - Produção ativa em `https://atlas-erp-534057493749.southamerica-east1.run.app`.
  - Povoamento massivo de dados reais (clientes, frotas, rotas, NF-e, vendas, compras).
  - Repositório sincronizado em `https://github.com/nandacarat-tech/AtlasERP`.
  - Registro de `nandatech.com.br` no Registro.br.

### Sessão Atual — Identidade Visual, Landing Page e Apontamentos DNS (2026-11-19)
- **Tópico:** Criação do Logotipo Oficial NandaTech, implementação e publicação da nova Landing Page corporativa, apontamento DNS no Registro.br e vinculação ao Firebase Hosting.
- **O que foi realizado:**
  - **Identidade Visual:** Criado e aprovado o Logotipo Oficial NandaTech (Minimalista Executivo & Linear), vetorizado em SVG na Navbar e salvo em alta definição (`nandatech_logo.jpg`).
  - **Landing Page NandaTech:** Desenvolvida e publicada em `nandatech.com.br` via GitHub Pages (`nandacarat-tech/portfolio`) com design B2B premium, vitrine especial do Atlas ERP, alternador Dark/Light e responsividade completa. Testada em `http://localhost:3000`.
  - **DNS no Registro.br:** Configurada a Zona DNS em Modo Avançado com entradas validadas e respondendo ativamente:
    - CNAME `erpatlas` -> `atlas-erp-73956.web.app` (Atlas ERP).
    - Registros A (4 IPs) e CNAME `www` -> GitHub Pages (Landing Page).
  - **Firebase Hosting:** Domínio personalizado `erpatlas.nandatech.com.br` verificado com sucesso pelo Google com emissão automática de certificado SSL gratuito.
  - **Atlas ERP:** Logotipo oficial NandaTech integrado na tela de login e cabeçalho, com commit e push em `nandacarat-tech/AtlasERP`.
  - **Configuração de Proxy:** Criados `firebase.json` e `.firebaserc` com rewrite determinístico para o Cloud Run `atlas-erp` na região `southamerica-east1`.

### Sessão de Otimização de Custos & Migração de Banco (2026-12-15 a 2026-12-17)
- **Motivo:** A instância Cloud SQL MySQL 8.4 (`atlaserp-db` no projeto `atlas-erp-prod-2026`, região `southamerica-east1`) estava gerando cobrança fixa de ~R\$ 16,50/dia (previsão de R\$ 523/mês), representando 99,7% da fatura do Google Cloud.
- **O que foi realizado:**
  1. **Parada imediata do Cloud SQL (15/12):** Instância `atlaserp-db` parada (`activationPolicy: NEVER`) para estancar a cobrança diária de CPU/memória.
  2. **Novo banco MySQL gratuito (17/12):** Criada instância **TiDB Cloud Starter / Serverless** (`$0,00/mês`, limite de gasto travado em `$0.00`, sem cartão de crédito) na região **São Paulo (`sa-east-1`)**, host `gateway01.sa-east-1.prod.aws.tidbcloud.com:4000`, banco `test`.
  3. **Migração no Google Cloud Run (`atlas-erp`):**
     - Atualizado o segredo `atlaserp_database_url` no Secret Manager (versão 3) apontando para o TiDB Cloud via `mysql+pymysql://...` com TLS (`?ssl_verify_cert=false`).
     - Removida a vinculação com o Cloud SQL (`--clear-cloudsql-instances`).
     - Nova revisão **`atlas-erp-00019-n6k`** publicada em 100% do tráfego e validada funcionando na URL direta `https://atlas-erp-534057493749.southamerica-east1.run.app`.
- **Pendências imediatas:**
  1. ~~Excluir definitivamente a instância antiga `atlaserp-db` no projeto `atlas-erp-prod-2026`~~ (**Concluído em 17/12:** `deletion-protection` desativada e instância excluída; custo residual de Cloud SQL zerado).
  2. ~~Corrigir o acesso via `erpatlas.nandatech.com.br`~~ (**Concluído em 17/12:** `CNAME erpatlas -> atlas-erp-73956.web.app` recriado na Cloudflare com DNS Only; validado respondendo `HTTP 200` com SSL em `https://erpatlas.nandatech.com.br/login`).
  3. ~~*(Opcional)* Conferir/rodar seed de dados de demonstração no novo banco TiDB Cloud, se necessário.~~ (**Concluído em 17/12:** `atlaserp-seed-data` executado sem Cloud SQL; 500 clientes, 30 veículos, 25 rotas, 60 vendas e DRE populados no TiDB Cloud).

---

