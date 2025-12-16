# 📑 Índice Completo de Documentação - PayJA-Nedbank USSD

Índice estruturado e navegável de toda documentação.

## 🎯 Por Tipo de Documento

### 📖 Documentos Gerais
- **[README.md](README.md)** - Guia de início rápido e instalação
- **[COMECE_AQUI.md](COMECE_AQUI.md)** - Ponto de entrada com navegação
- **[DOCUMENTACAO.md](DOCUMENTACAO.md)** - Documentação completa e índices
- **[MAPA_DOCUMENTACAO.md](MAPA_DOCUMENTACAO.md)** - Visualização gráfica
- **[RESUMO_FINAL.md](RESUMO_FINAL.md)** - Resumo executivo
- **[CONCLUSAO.md](CONCLUSAO.md)** - Checklist e próximos passos

### 🏗️ Documentos Técnicos
- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** - Arquitetura de sistema
- **[docs/API_REFERENCE.md](docs/API_REFERENCE.md)** - Referência de APIs
- **[docs/DATA_FLOW.md](docs/DATA_FLOW.md)** - Fluxos de dados
- **[docs/SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md)** - Guia de scripts

### 🔌 Documentos de Fluxo USSD
- **[docs/USSD_FLOW.md](docs/USSD_FLOW.md)** - Fluxo padrão USSD
- **[docs/USSD_FLOW_NEDBANK.md](docs/USSD_FLOW_NEDBANK.md)** - Fluxo Nedbank
- **[docs/NEDBANK_DESIGN.md](docs/NEDBANK_DESIGN.md)** - Design USSD
- **[docs/NEDBANK_EXAMPLES.md](docs/NEDBANK_EXAMPLES.md)** - Exemplos práticos
- **[docs/NEDBANK_MIGRATION.md](docs/NEDBANK_MIGRATION.md)** - Guia de migração

### 📋 Documentos de Referência
- **[docs/apis-ussd-mapa.md](docs/apis-ussd-mapa.md)** - Mapa antigo de APIs

---

## 🔍 Por Tópico de Conteúdo

### Sistema e Arquitetura

#### Visão Geral
- [README.md](README.md) - Introdução completa
- [ARCHITECTURE.md](docs/ARCHITECTURE.md) - Componentes e design
- [RESUMO_FINAL.md](RESUMO_FINAL.md) - Resumo executivo

#### 4 Componentes Principais
1. **USSD Simulator**
   - Express + SQLite
   - Referência: [ARCHITECTURE.md](docs/ARCHITECTURE.md#ussd-simulator)
   - APIs: [API_REFERENCE.md](docs/API_REFERENCE.md#ussd-simulator)
   - Exemplos: [NEDBANK_EXAMPLES.md](docs/NEDBANK_EXAMPLES.md)

2. **PayJA Backend**
   - NestJS + PostgreSQL
   - Referência: [ARCHITECTURE.md](docs/ARCHITECTURE.md#payja-backend)
   - APIs: [API_REFERENCE.md](docs/API_REFERENCE.md#payja-backend)
   - Fluxos: [DATA_FLOW.md](docs/DATA_FLOW.md)

3. **Banco Mock**
   - Express + JSON
   - Referência: [ARCHITECTURE.md](docs/ARCHITECTURE.md#banco-mock)
   - APIs: [API_REFERENCE.md](docs/API_REFERENCE.md#banco-mock)

4. **Desktop App**
   - Electron + React
   - Referência: [ARCHITECTURE.md](docs/ARCHITECTURE.md#desktop-app)

---

### APIs e Endpoints (23 total)

#### USSD Simulator (10 endpoints)
1. `POST /api/ussd/session` - Iniciar sessão USSD
2. `POST /api/ussd/continue` - Continuar sessão
3. `GET /api/ussd/session/:id` - Obter sessão
4. `DELETE /api/ussd/session/:id` - Finalizar sessão
5. `POST /api/customers` - Registrar cliente
6. `GET /api/customers` - Listar clientes
7. `GET /api/customers/:id` - Obter cliente
8. `GET /api/loans` - Listar empréstimos
9. `GET /api/loans/:id` - Obter empréstimo
10. `PATCH /api/loans/:id/status` - Atualizar status

📖 Detalhes: [API_REFERENCE.md](docs/API_REFERENCE.md#ussd-simulator)

#### PayJA Backend (5 endpoints)
1. `POST /api/v1/integrations/ussd/sync-new-customers` - Sincronizar clientes
2. `GET /api/v1/integrations/ussd/loans` - Listar empréstimos
3. `PATCH /api/v1/integrations/ussd/loans/:id/disburse` - Desembolsar
4. `GET /api/v1/integrations/ussd/sync-status` - Status de sincronização
5. `POST /api/v1/integrations/ussd/webhook` - Webhook de notificações

📖 Detalhes: [API_REFERENCE.md](docs/API_REFERENCE.md#payja-backend)

#### Banco Mock (8 endpoints)
1. `GET /api/clientes` - Listar clientes
2. `POST /api/clientes` - Criar cliente
3. `GET /api/clientes/:id` - Obter cliente
4. `GET /api/payja-loans` - Listar empréstimos
5. `POST /api/payja-loans/sync` - Sincronizar empréstimos
6. `GET /api/payja-loans/:id` - Obter empréstimo
7. `PATCH /api/payja-loans/:id/status` - Atualizar status
8. `POST /api/payja-loans/:id/disburse` - Efetuar desembolso

📖 Detalhes: [API_REFERENCE.md](docs/API_REFERENCE.md#banco-mock)

---

### Fluxos de Negócio

#### Fluxo 1: Registro de Cliente
```
Cliente USSD → Cria conta → PayJA sincroniza → BD atualiza
```
- Documentação: [DATA_FLOW.md](docs/DATA_FLOW.md#fluxo-1-registro)
- Exemplos: [NEDBANK_EXAMPLES.md](docs/NEDBANK_EXAMPLES.md#registro)
- Sequência de APIs: [API_REFERENCE.md](docs/API_REFERENCE.md)

#### Fluxo 2: Solicitação de Crédito
```
Cliente USSD → Solicita crédito → PayJA valida → Score calculado
```
- Documentação: [DATA_FLOW.md](docs/DATA_FLOW.md#fluxo-2-credito)
- Exemplos: [NEDBANK_EXAMPLES.md](docs/NEDBANK_EXAMPLES.md#credito)
- Validações: [USSD_FLOW_NEDBANK.md](docs/USSD_FLOW_NEDBANK.md)

#### Fluxo 3: Desembolso de Empréstimo
```
PayJA aprova → Banco recebe → Desembolsa → Cliente notificado
```
- Documentação: [DATA_FLOW.md](docs/DATA_FLOW.md#fluxo-3-desembolso)
- Exemplos: [NEDBANK_EXAMPLES.md](docs/NEDBANK_EXAMPLES.md#desembolso)
- Finalization: [CONCLUSAO.md](CONCLUSAO.md)

---

### USSD Nedbank

#### Fluxo Visual e UX
- Design: [NEDBANK_DESIGN.md](docs/NEDBANK_DESIGN.md)
- Fluxo: [USSD_FLOW_NEDBANK.md](docs/USSD_FLOW_NEDBANK.md)

#### Estados e Transições
- Referência: [USSD_FLOW_NEDBANK.md](docs/USSD_FLOW_NEDBANK.md#estados)
- Implementação: [NEDBANK_EXAMPLES.md](docs/NEDBANK_EXAMPLES.md)

#### Validações Específicas
- Regras: [USSD_FLOW_NEDBANK.md](docs/USSD_FLOW_NEDBANK.md#validacoes)
- Exemplos: [NEDBANK_EXAMPLES.md](docs/NEDBANK_EXAMPLES.md)

#### Migração para Nedbank
- Guia: [NEDBANK_MIGRATION.md](docs/NEDBANK_MIGRATION.md)
- Scripts: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md)

---

### Scripts e Manutenção

#### Database Management
- Seed de dados: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#seed)
- Migrations: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#migrations)
- Cleanup: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#cleanup)

#### Data Operations
- Listar dados: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#list)
- Importar/Exportar: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#import-export)
- Transformações: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#transform)

#### Testing
- Teste de APIs: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#test-apis)
- Integração: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#integration)

#### Troubleshooting
- Erros comuns: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#troubleshooting)
- Debug: [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md#debug)

---

## 🎓 Por Nível de Conhecimento

### Iniciante 👶
Comece por:
1. [README.md](README.md)
2. [COMECE_AQUI.md](COMECE_AQUI.md)
3. [ARCHITECTURE.md](docs/ARCHITECTURE.md)

Depois leia:
4. [USSD_FLOW.md](docs/USSD_FLOW.md)
5. [API_REFERENCE.md](docs/API_REFERENCE.md) - primeiros 3 endpoints

### Intermediário 👤
Comece por:
1. [ARCHITECTURE.md](docs/ARCHITECTURE.md)
2. [API_REFERENCE.md](docs/API_REFERENCE.md)
3. [DATA_FLOW.md](docs/DATA_FLOW.md)

Depois leia:
4. [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md)
5. [NEDBANK_EXAMPLES.md](docs/NEDBANK_EXAMPLES.md)

### Avançado 🚀
Acesso direto:
1. [DATA_FLOW.md](docs/DATA_FLOW.md) - fluxos completos
2. [NEDBANK_MIGRATION.md](docs/NEDBANK_MIGRATION.md) - implementação
3. [API_REFERENCE.md](docs/API_REFERENCE.md) - schemas completos

---

## 📊 Estatísticas da Documentação

| Métrica | Quantidade |
|---------|-----------|
| Total de documentos | 15 |
| Documentos de guia | 6 |
| Documentos técnicos | 9 |
| Endpoints documentados | 23 |
| Fluxos completos | 3 |
| Scripts documentados | 15+ |
| Exemplos cURL | 30+ |
| Diagramas | 10+ |
| Linhas de documentação | 4000+ |

---

## 🔗 Índices Especiais

### Por Objetivo
- **Aprender:** [ARCHITECTURE.md](docs/ARCHITECTURE.md) → [USSD_FLOW.md](docs/USSD_FLOW.md)
- **Integrar:** [API_REFERENCE.md](docs/API_REFERENCE.md) → [NEDBANK_EXAMPLES.md](docs/NEDBANK_EXAMPLES.md)
- **Implementar:** [DATA_FLOW.md](docs/DATA_FLOW.md) → [NEDBANK_MIGRATION.md](docs/NEDBANK_MIGRATION.md)
- **Manter:** [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md) → [CONCLUSAO.md](CONCLUSAO.md)

### Por Tecnologia
- **USSD:** [USSD_FLOW.md](docs/USSD_FLOW.md) + [USSD_FLOW_NEDBANK.md](docs/USSD_FLOW_NEDBANK.md)
- **APIs:** [API_REFERENCE.md](docs/API_REFERENCE.md) + [DATA_FLOW.md](docs/DATA_FLOW.md)
- **Database:** [SCRIPTS_GUIDE.md](docs/SCRIPTS_GUIDE.md) + [NEDBANK_MIGRATION.md](docs/NEDBANK_MIGRATION.md)
- **Desktop:** [ARCHITECTURE.md](docs/ARCHITECTURE.md#desktop-app)

---

## ✅ Usando este Índice

1. **Procure o tópico** na lista acima
2. **Clique no link** direto para o documento
3. **Use as seções do documento** para navegar
4. **Volte aqui** para explorar tópicos relacionados

---

📅 **Atualizado:** Dezembro 2025  
👤 **Autor:** Bucuanadev  
🎯 **Objetivo:** Índice completo de documentação
