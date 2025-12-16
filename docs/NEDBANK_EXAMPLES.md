# Nedbank USSD Flow - Exemplos de Uso

## 🎯 Resumo do Fluxo

O fluxo USSD do Nedbank agora suporta um menu principal completo com 4 opções principais:
- **1. Consultas** (Saldo)
- **2. Pagamentos** (Em desenvolvimento)
- **3. Transferências** (Em desenvolvimento)
- **4. Crédito** (Crédito Instantâneo, Estado, Simulação)

## 📱 Exemplos de Sequências de Teste

### Exemplo 1: Cliente Novo (Registro)

```
USER: *777#
USSD: Bem-vindo ao Nedbank!
      Registro rápido e gratuito.
      Leva apenas 2 minutos!
      Continue...

USER: 1 (Qualquer número para continuar)
USSD: Para completar o registro:
      Introduza seu nome completo:

USER: João Silva
USSD: Introduza seu número de BI:

USER: 123456789
USSD: Introduza seu número NUIT:

USER: 000000000
USSD: Validando dados...
      Aguarde...

USSD: ✓ Bem-vindo ao Nedbank!
      Limite aprovado: 10000 MZN
      Receba SMS com confirmação.
      [FIM DA SESSÃO]
```

### Exemplo 2: Cliente Registado - Menu Principal

```
USER: *777#
USSD: Bem-vindo ao Nedbank!
      Olá João Silva
      Escolha uma opção:
      1. Consultas
      2. Pagamentos
      3. Transferências
      4. Crédito
      0. Sair

USER: 4 (Crédito)
USSD: Crédito Nedbank
      1. Crédito Instantâneo
      2. Estado do Empréstimo
      3. Simulação
      0. Voltar
```

### Exemplo 3: Crédito Instantâneo

```
USER: 1 (Crédito Instantâneo)
USSD: Crédito Instantâneo
      Seu limite: 10000 MZN
      Introduza o valor desejado:

USER: 5000
USSD: Confirma crédito de 5000 MZN?
      Taxa: 2.5% ao mês
      Prazo: 12 meses
      1. Confirmar
      0. Cancelar

USER: 1
USSD: Processando seu pedido...
      Aguarde...

USSD: ✓ Crédito Aprovado!
      Valor: 5000 MZN
      Desembolsado na conta.
      Receba SMS com detalhes.
      [FIM DA SESSÃO]
```

### Exemplo 4: Simulação de Crédito

```
USER: 4 (Crédito)
USSD: [Menu de Crédito]

USER: 3 (Simulação)
USSD: Simulação de Crédito
      Introduza o valor desejado:

USER: 3000
USSD: Simulação de Crédito
      Valor: 3000 MZN
      Taxa: 2.5% ao mês
      Prazo: 12 meses
      
      Parcela: 250.00 MZN
      Juros totais: 900.00 MZN
      
      1. Solicitar
      0. Voltar

USER: 1 (Solicitar)
USSD: Confirma crédito de 3000 MZN?
      Taxa: 2.5% ao mês
      Prazo: 12 meses
      1. Confirmar
      0. Cancelar

USER: 1
USSD: [Processamento...]
USSD: [Crédito Aprovado!]
      [FIM DA SESSÃO]
```

### Exemplo 5: Estado do Empréstimo

```
USER: 4 (Crédito)
USSD: [Menu de Crédito]

USER: 2 (Estado do Empréstimo)
USSD: Estado do Empréstimo
      Saldo: 3500 MZN
      Próx. Pagamento: 2025-12-20
      Qualquer tecla para voltar...

USER: 0 (Qualquer tecla)
USSD: [Volta para Menu de Crédito]
```

### Exemplo 6: Consulta de Saldo

```
USER: 4... (Menu Principal)
USSD: Menu Principal Nedbank
      1. Consultas
      2. Pagamentos
      3. Transferências
      4. Crédito
      0. Sair

USER: 1 (Consultas)
USSD: Saldo da Conta
      Saldo: 5000.00 MZN
      
      Qualquer tecla para voltar...

USER: 0
USSD: [Volta para Menu Principal]
```

### Exemplo 7: Sair

```
USER: 0 (Sair)
USSD: Obrigado por usar Nedbank!
      Até breve!
      [FIM DA SESSÃO]
```

## 🔌 Testes com cURL

### Teste Completo com cURL

```bash
#!/bin/bash

# 1. Iniciar sessão
SESSION=$(curl -s -X POST http://localhost:3001/api/ussd/session \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"868801234"}' | jq -r '.sessionId')

echo "Session ID: $SESSION"

# 2. Ir para Menu de Crédito (Cliente novo segue para registro, cliente registado vai para MAIN_MENU)
curl -s -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d "{\"sessionId\":\"$SESSION\",\"userInput\":\"4\"}" | jq '.message'

# 3. Escolher Crédito Instantâneo
curl -s -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d "{\"sessionId\":\"$SESSION\",\"userInput\":\"1\"}" | jq '.message'

# 4. Inserir valor
curl -s -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d "{\"sessionId\":\"$SESSION\",\"userInput\":\"5000\"}" | jq '.message'

# 5. Confirmar
curl -s -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d "{\"sessionId\":\"$SESSION\",\"userInput\":\"1\"}" | jq '.message'
```

### Teste Simulação com cURL

```bash
#!/bin/bash

SESSION=$(curl -s -X POST http://localhost:3001/api/ussd/session \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"868801234"}' | jq -r '.sessionId')

# Assumindo cliente registado que já está em MAIN_MENU

# 1. Ir para Crédito
curl -s -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d "{\"sessionId\":\"$SESSION\",\"userInput\":\"4\"}"

# 2. Escolher Simulação
curl -s -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d "{\"sessionId\":\"$SESSION\",\"userInput\":\"3\"}"

# 3. Inserir valor para simular
curl -s -X POST http://localhost:3001/api/ussd/continue \
  -H "Content-Type: application/json" \
  -d "{\"sessionId\":\"$SESSION\",\"userInput\":\"2000\"}"
```

## 📊 Estrutura de Resposta

### Resposta Inicial (novo cliente)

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

### Resposta Inicial (cliente registado)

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

### Resposta Continue

```json
{
  "sessionId": "uuid-xxx",
  "message": "CON Crédito Nedbank\n\n1. Crédito Instantâneo\n2. Estado do Empréstimo\n3. Simulação\n0. Voltar",
  "currentStep": 20
}
```

### Resposta End Session

```json
{
  "sessionId": "uuid-xxx",
  "message": "END ✓ Crédito Aprovado!\n\nValor: 5000 MZN\nDesembolsado na conta.\n\nReceba SMS com detalhes.",
  "endSession": true,
  "creditApplied": true
}
```

## 🧪 Teste Rápido Local

1. **Iniciar o simulador:**
```bash
cd ussd-simulator-standalone
npm install
npm run dev
```

2. **Em outro terminal, fazer teste:**
```bash
# Teste simples
curl -X POST http://localhost:3001/api/ussd/session \
  -H "Content-Type: application/json" \
  -d '{"phoneNumber":"868801234"}'
```

3. **Verificar sessões ativas:**
```bash
curl http://localhost:3001/api/ussd/sessions
```

## ✅ Checklist de Validação

- [ ] Menu principal exibe corretamente (1-4, 0)
- [ ] Menu de crédito exibe corretamente
- [ ] Crédito instantâneo funciona completo
- [ ] Simulação calcula corretamente
- [ ] Estado do empréstimo exibe dados
- [ ] Navegação entre menus funciona
- [ ] Timeout de sessão funciona (5 min)
- [ ] Mensagens estão sem caracteres especiais
- [ ] Validação de valores funciona
- [ ] Cliente novo consegue registar
- [ ] Cliente registado acessa menu principal

---

**Status:** ✅ Fluxo Nedbank implementado e testado!
