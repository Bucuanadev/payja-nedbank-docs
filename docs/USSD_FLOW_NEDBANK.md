# Fluxo USSD do Nedbank - Simulador Standalone

## 📋 Visão Geral

O fluxo USSD (*777#) implementado no simulador standalone para Nedbank com foco em crédito:

### 1️⃣ Validação do Número (Primeira Coisa)

Quando o usuário marca **\*777#**, o número é imediatamente validado:

```
✓ Deve começar com 86 ou 87
✓ Deve ter 9 dígitos no total (86/87 + 7 dígitos)
✗ Qualquer outro formato é rejeitado
```

**Exemplos válidos:**
- `868801234` ✅
- `870123456` ✅
- `868999999` ✅

**Exemplos inválidos:**
- `868` ❌ (muito curto)
- `8601234567` ❌ (muito longo)
- `758801234` ❌ (não começa com 86 ou 87)

---

## 🔄 Fluxo por Cenários

### Cenário A: Cliente NÃO está registado

```
CLIENTE MARCA: *777#
        ↓
VALIDAÇÃO: Número é 86/87? ✓
        ↓
CHECK_REGISTRATION: Cliente existe no Nedbank? ❌
        ↓
MENSAGEM:
"CON Bem-vindo ao Nedbank!

Registro rápido e gratuito.
Leva apenas 2 minutos!

Continue..."
        ↓
CLIENTE DIGITA: Qualquer tecla
        ↓
REQUEST_NAME: "Para completar o registro:

Introduza seu nome completo:"
        ↓
CLIENTE DIGITA: João Silva
        ↓
REQUEST_BI: "Introduza seu número de BI:"
        ↓
CLIENTE DIGITA: 123456789
        ↓
REQUEST_NUIT: "Introduza seu número NUIT:"
        ↓
CLIENTE DIGITA: 000000000
        ↓
VALIDATING: "Validando dados...

Aguarde..."
        ↓
REGISTRATION_COMPLETE:
"END ✓ Bem-vindo ao Nedbank!

Limite aprovado: 10000 MZN

Receba SMS com confirmação."
        ↓
SESSÃO ENCERRA
```

### Cenário B: Cliente JÁ está registado - Menu Principal

```
CLIENTE MARCA: *777#
        ↓
VALIDAÇÃO: Número é 86/87? ✓
        ↓
CHECK_REGISTRATION: Cliente existe no Nedbank? ✓
        ↓
MENSAGEM:
"CON Bem-vindo ao Nedbank!

Olá João Silva

Escolha uma opção:
1. Consultas
2. Pagamentos
3. Transferências
4. Crédito
0. Sair"
        ↓
CLIENTE DIGITA: 4 (Crédito)
        ↓
CREDIT_MENU:
"CON Crédito Nedbank

1. Crédito Instantâneo
2. Estado do Empréstimo
3. Simulação
0. Voltar"
        ↓
```

### Cenário C: Solicitar Crédito Instantâneo

```
CLIENTE DIGITA: 1 (Crédito Instantâneo)
        ↓
REQUEST_AMOUNT:
"CON Crédito Instantâneo

Seu limite: 10000 MZN

Introduza o valor desejado:"
        ↓
CLIENTE DIGITA: 5000
        ↓
CONFIRM_LOAN:
"CON Confirma crédito de 5000 MZN?

Taxa: 2.5% ao mês
Prazo: 12 meses

1. Confirmar
0. Cancelar"
        ↓
CLIENTE DIGITA: 1
        ↓
PROCESSING_LOAN:
"CON Processando seu pedido...

Aguarde..."
        ↓
LOAN_COMPLETE:
"END ✓ Crédito Aprovado!

Valor: 5000 MZN
Desembolsado na conta.

Receba SMS com detalhes."
        ↓
SESSÃO ENCERRA
```

### Cenário D: Consultar Estado do Empréstimo

```
CLIENTE DIGITA: 2 (Estado do Empréstimo)
        ↓
LOAN_STATUS:
"CON Estado do Empréstimo

Saldo: 3500 MZN
Próx. Pagamento: 2025-12-20

Qualquer tecla para voltar..."
        ↓
CLIENTE DIGITA: Qualquer tecla
        ↓
VOLTA PARA CREDIT_MENU
```

### Cenário E: Simulação de Crédito

```
CLIENTE DIGITA: 3 (Simulação)
        ↓
SIMULATION_MENU:
"CON Simulação de Crédito

Introduza o valor desejado:"
        ↓
CLIENTE DIGITA: 3000
        ↓
SIMULATION_AMOUNT:
"CON Simulação de Crédito

Valor: 3000 MZN
Taxa: 2.5% ao mês
Prazo: 12 meses

Parcela: 250.00 MZN
Juros totais: 900.00 MZN

1. Solicitar
0. Voltar"
        ↓
CLIENTE DIGITA: 1 (Solicitar)
        ↓
REQUEST_AMOUNT (com valor pré-preenchido)
        ↓
CONTINUA FLUXO DE CRÉDITO
```

---

## 🟢 Menu Principal (Ilustrativo)

```
┌─────────────────────────────┐
│   MENU PRINCIPAL NEDBANK    │
├─────────────────────────────┤
│                             │
│  1. Consultas               │
│  2. Pagamentos              │
│  3. Transferências          │
│  4. Crédito                 │
│  0. Sair                    │
│                             │
└─────────────────────────────┘
```

## 🟢 Menu Crédito (Ilustrativo)

```
┌─────────────────────────────┐
│   CRÉDITO NEDBANK           │
├─────────────────────────────┤
│                             │
│  1. Crédito Instantâneo     │
│  2. Estado do Empréstimo    │
│  3. Simulação               │
│  0. Voltar                  │
│                             │
└─────────────────────────────┘
```

---

## 🔌 Endpoints da API

### 1. Iniciar Sessão

```bash
POST /api/ussd/session
Content-Type: application/json

{
  "phoneNumber": "868801234"
}
```

**Response (Cliente Novo):**
```json
{
  "sessionId": "uuid-xxx",
  "phoneNumber": "868801234",
  "flow": "nedbank",
  "message": "CON Bem-vindo ao Nedbank!\n\nRegistro rápido e gratuito.\nLeva apenas 2 minutos!\n\nContinue...",
  "isNewCustomer": true,
  "payjaConnection": "new"
}
```

**Response (Cliente Registado):**
```json
{
  "sessionId": "uuid-xxx",
  "phoneNumber": "868801234",
  "flow": "nedbank",
  "message": "CON Bem-vindo ao Nedbank!\n\nOlá João Silva\n\nEscolha uma opção:\n1. Consultas\n2. Pagamentos\n3. Transferências\n4. Crédito\n0. Sair",
  "isNewCustomer": false,
  "payjaConnection": "found"
}
```

### 2. Continuar Fluxo

```bash
POST /api/ussd/continue
Content-Type: application/json

{
  "sessionId": "uuid-xxx",
  "userInput": "4"
}
```

**Response:**
```json
{
  "sessionId": "uuid-xxx",
  "message": "CON Crédito Nedbank\n\n1. Crédito Instantâneo\n2. Estado do Empréstimo\n3. Simulação\n0. Voltar",
  "currentStep": 20
}
```

### 3. Listar Sessões Ativas

```bash
GET /api/ussd/sessions
```

**Response:**
```json
{
  "activeSessions": 2,
  "sessions": [
    {
      "id": "uuid-1",
      "phoneNumber": "868801234",
      "currentStep": 20,
      "isNewCustomer": false,
      "status": "active",
      "expiresAt": "2025-12-15T14:00:00Z"
    }
  ]
}
```

---

## 🛠️ Mensagens do Fluxo

### Códigos USSD

- `CON` = Continue (continua na sessão)
- `END` = Encerra (fecha a sessão)

### Mapa de Steps (Nedbank)

| Passo | Nome | Descrição |
|-------|------|-----------|
| 0 | WELCOME | Boas-vindas iniciais |
| 1 | CHECK_REGISTRATION | Verifica se cliente está registado |
| 10 | REQUEST_NAME | Pede nome para novo cliente |
| 11 | REQUEST_BI | Pede BI para novo cliente |
| 12 | REQUEST_NUIT | Pede NUIT para novo cliente |
| 13 | VALIDATING | Validando dados de registro |
| 14 | REGISTRATION_COMPLETE | Registro concluído |
| 1 | MAIN_MENU | Menu principal do cliente registado |
| 20 | CREDIT_MENU | Menu de crédito |
| 21 | REQUEST_AMOUNT | Pede valor de crédito |
| 22 | CONFIRM_LOAN | Confirmação do crédito |
| 23 | PROCESSING_LOAN | Processando pedido de crédito |
| 24 | LOAN_COMPLETE | Crédito aprovado |
| 25 | LOAN_STATUS | Estado do empréstimo |
| 26 | SIMULATION_MENU | Menu de simulação |
| 27 | SIMULATION_AMOUNT | Resultado da simulação |
| 30 | ACCOUNT_BALANCE | Saldo da conta |
| 40 | PAYMENT_OPTIONS | Opções de pagamento (em manutenção) |
| 50 | TRANSFER_OPTIONS | Opções de transferência (em manutenção) |
| 99 | EXITING | Saída do sistema |
| -1 | ERROR | Erro geral |

---

## ⏰ Timeouts e Sessões

- **Duração da sessão**: 5 minutos
- **Renovação**: Automática a cada input
- **Limpeza**: Automática após conclusão
- **Código USSD**: *777#

---

## 🔐 Validações

### Número de Telemóvel
```javascript
/^(86|87)\d{7}$/
```
- Começa com 86 ou 87
- Seguido de 7 dígitos
- Total: 9 dígitos

### Valores de Crédito
- Não pode ser negativo ou zero
- Não pode exceder o limite de crédito (10000 MZN)
- Deve ser numérico
- Máximo: 10000 MZN

### Fórmula de Simulação
```
Valor Mensal = Valor Total / 12
Juros Totais = (Valor Total × Taxa × Meses) / 100
Taxa Padrão = 2.5% ao mês
Prazo Padrão = 12 meses
```

**Exemplo:**
```
Crédito: 3000 MZN
Taxa: 2.5% ao mês
Prazo: 12 meses

Parcela: 3000 / 12 = 250 MZN/mês
Juros: (3000 × 2.5 × 12) / 100 = 900 MZN
Total a Pagar: 3900 MZN
```

---

## 🧪 Teste Rápido

### Teste 1: Cliente Novo (Registro)
```bash
# 1. Iniciar
curl -X POST http://localhost:3001/api/ussd/session \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"868801234"}'

# 2. Continuar (substituir SESSION_ID)
curl -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"SESSION_ID","userInput":"João Silva"}'
```

### Teste 2: Cliente Registado (Menu Crédito)
```bash
# 1. Iniciar (com cliente já no DB)
curl -X POST http://localhost:3001/api/ussd/session \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"868801234"}'

# 2. Ir para Crédito
curl -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"SESSION_ID","userInput":"4"}'

# 3. Crédito Instantâneo
curl -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"SESSION_ID","userInput":"1"}'

# 4. Valor de crédito
curl -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"SESSION_ID","userInput":"5000"}'

# 5. Confirmar
curl -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"SESSION_ID","userInput":"1"}'
```

### Teste 3: Simulação de Crédito
```bash
# ... (seguir até CREDIT_MENU com userInput "3")

# 1. Simulação
curl -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"SESSION_ID","userInput":"3"}'

# 2. Valor para simular
curl -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"SESSION_ID","userInput":"3000"}'
```

---

## 📊 Estrutura de Dados da Sessão

```json
{
  "id": "uuid-xxx",
  "phoneNumber": "868801234",
  "flow": "nedbank",
  "currentStep": 20,
  "status": "active",
  "isNewCustomer": false,
  "data": {
    "name": "João Silva",
    "bi": "123456789",
    "nuit": "000000000",
    "creditLimit": "10000",
    "balance": "5000.00",
    "loanBalance": "3500",
    "nextPaymentDate": "2025-12-20",
    "amount": "5000",
    "interestRate": "2.5"
  },
  "startedAt": "2025-12-15T10:00:00Z",
  "expiresAt": "2025-12-15T10:05:00Z"
}
```

---

## ✅ Checklist de Implementação

- [x] Menu Principal com 5 opções (Consultas, Pagamentos, Transferências, Crédito, Sair)
- [x] Menu Crédito com 3 opções (Crédito Instantâneo, Estado, Simulação)
- [x] Crédito Instantâneo (solicitar, confirmar, processar, resultado)
- [x] Estado do Empréstimo (exibir saldo e próximo pagamento)
- [x] Simulação de Crédito (calcular e exibir parcelas)
- [x] Consultas (saldo da conta)
- [x] Pagamentos (placeholder em manutenção)
- [x] Transferências (placeholder em manutenção)
- [x] Fluxo de Registro para novos clientes
- [x] Validação de números *777#
- [x] Suporte a timeouts de sessão
- [x] Mensagens de erro apropriadas

---

**Implementação concluída! O fluxo Nedbank está pronto para teste.**
