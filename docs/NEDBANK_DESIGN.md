# 🏦 Nedbank USSD - Design Visual do Fluxo

## 📱 Estrutura Completa dos Menus

### 🟢 MENU PRINCIPAL
```
┌────────────────────────────────┐
│   Bem-vindo ao Nedbank!        │
│                                │
│   Olá João Silva               │
│                                │
│   Escolha uma opção:           │
│   1. Consultas                 │
│   2. Pagamentos                │
│   3. Transferências            │
│   4. Crédito                   │
│   0. Sair                      │
└────────────────────────────────┘
```

### 🟢 MENU CRÉDITO
```
┌────────────────────────────────┐
│   Crédito Nedbank              │
│                                │
│   1. Crédito Instantâneo       │
│   2. Estado do Empréstimo      │
│   3. Simulação                 │
│   0. Voltar                    │
└────────────────────────────────┘
```

### 💰 CRÉDITO INSTANTÂNEO
```
┌────────────────────────────────┐
│   Crédito Instantâneo          │
│                                │
│   Seu limite: 10000 MZN        │
│                                │
│   Introduza o valor desejado:  │
│   [AGUARDANDO INPUT]           │
└────────────────────────────────┘

┌────────────────────────────────┐
│   Confirma crédito de          │
│   5000 MZN?                    │
│                                │
│   Taxa: 2.5% ao mês            │
│   Prazo: 12 meses              │
│                                │
│   1. Confirmar                 │
│   0. Cancelar                  │
└────────────────────────────────┘

┌────────────────────────────────┐
│   Processando seu pedido...    │
│                                │
│   Aguarde...                   │
└────────────────────────────────┘

┌────────────────────────────────┐
│   ✓ Crédito Aprovado!          │
│                                │
│   Valor: 5000 MZN              │
│   Desembolsado na conta.       │
│                                │
│   Receba SMS com detalhes.     │
│   [FIM DA SESSÃO]              │
└────────────────────────────────┘
```

### 📊 SIMULAÇÃO
```
┌────────────────────────────────┐
│   Simulação de Crédito         │
│                                │
│   Introduza o valor desejado:  │
│   [AGUARDANDO INPUT]           │
└────────────────────────────────┘

┌────────────────────────────────┐
│   Simulação de Crédito         │
│                                │
│   Valor: 3000 MZN              │
│   Taxa: 2.5% ao mês            │
│   Prazo: 12 meses              │
│                                │
│   Parcela: 250.00 MZN          │
│   Juros totais: 900.00 MZN     │
│                                │
│   1. Solicitar                 │
│   0. Voltar                    │
└────────────────────────────────┘
```

### 📋 ESTADO DO EMPRÉSTIMO
```
┌────────────────────────────────┐
│   Estado do Empréstimo         │
│                                │
│   Saldo: 3500 MZN              │
│   Próx. Pagamento: 2025-12-20  │
│                                │
│   Qualquer tecla para voltar..│
└────────────────────────────────┘
```

### 💳 CONSULTAS (Saldo)
```
┌────────────────────────────────┐
│   Saldo da Conta               │
│                                │
│   Saldo: 5000.00 MZN           │
│                                │
│   Qualquer tecla para voltar..│
└────────────────────────────────┘
```

### 💾 PAGAMENTOS
```
┌────────────────────────────────┐
│   Serviço em Manutenção        │
│                                │
│   Volte em breve!              │
│                                │
│   0. Sair                      │
└────────────────────────────────┘
```

### 💸 TRANSFERÊNCIAS
```
┌────────────────────────────────┐
│   Serviço em Manutenção        │
│                                │
│   Volte em breve!              │
│                                │
│   0. Sair                      │
└────────────────────────────────┘
```

### 👤 REGISTRO (Cliente Novo)
```
┌────────────────────────────────┐
│   Bem-vindo ao Nedbank!        │
│                                │
│   Registro rápido e gratuito.  │
│   Leva apenas 2 minutos!       │
│                                │
│   Continue...                  │
└────────────────────────────────┘

┌────────────────────────────────┐
│   Para completar o registro:   │
│                                │
│   Introduza seu nome completo: │
│   [AGUARDANDO INPUT]           │
└────────────────────────────────┘

┌────────────────────────────────┐
│   Introduza seu número de BI:  │
│   [AGUARDANDO INPUT]           │
└────────────────────────────────┘

┌────────────────────────────────┐
│   Introduza seu número NUIT:   │
│   [AGUARDANDO INPUT]           │
└────────────────────────────────┘

┌────────────────────────────────┐
│   Validando dados...           │
│                                │
│   Aguarde...                   │
└────────────────────────────────┘

┌────────────────────────────────┐
│   ✓ Bem-vindo ao Nedbank!      │
│                                │
│   Limite aprovado: 10000 MZN   │
│                                │
│   Receba SMS com confirmação.  │
│   [FIM DA SESSÃO]              │
└────────────────────────────────┘
```

## 🔄 Fluxograma Completo

```
                         *777#
                           ↓
                    ┌─────────────┐
                    │  Validação  │
                    └─────────────┘
                           ↓
                ┌──────────────────────┐
                │ Cliente existe?      │
                └──────────────────────┘
                     ↙              ↘
              NÃO (Novo)          SIM (Registado)
                ↓                     ↓
          ┌──────────┐         ┌────────────────┐
          │ Registro │         │  MAIN_MENU     │
          └──────────┘         │ (1/2/3/4/0)    │
             ↓                 └────────────────┘
          [5 passos]           ↓  ↓  ↓  ↓  ↓
             ↓              1  2  3  4  0
         [Limite]          │  │  │  │  │
             ↓             ↓  ↓  ↓  ↓  ↓
           FIM         CONS PAG TRF CRED EXIT
                        │        │    │    │
                        ↓        ↓    ↓    ↓
                      SAL      [Maint]  CREDIT_MENU
                        │              (1/2/3/0)
                        ↓              ↓ ↓ ↓ ↓
                      MAIN         1  2 3  0
                                    │  │ │  │
                                    ↓  ↓ ↓  ↓
                                 INSTANT STATUS SIM MAIN
                                    │              │
                                    ↓              ↓
                                 [valor]        [valor]
                                    │              │
                                    ↓              ↓
                                 [confirm]    [resultado]
                                    │              │
                                    ↓              ↓
                                [process]     [1=req/0=back]
                                    │              │
                                    ↓              ↓
                                  [FIM]         [confirm]
                                               or MAIN
```

## 🎯 Estados e Transições

### Estados Possíveis

| Estado | Código | Descrição | Próximo Estado(s) |
|--------|--------|-----------|-------------------|
| CHECK_REGISTRATION | 1 | Verifica novo ou registado | REQUEST_NAME ou MAIN_MENU |
| MAIN_MENU | 1 | Menu principal | ACCOUNT_BALANCE, PAYMENT_OPTIONS, TRANSFER_OPTIONS, CREDIT_MENU, EXITING |
| ACCOUNT_BALANCE | 30 | Consulta saldo | MAIN_MENU |
| PAYMENT_OPTIONS | 40 | Pagamentos (manutenção) | MAIN_MENU |
| TRANSFER_OPTIONS | 50 | Transferências (manutenção) | MAIN_MENU |
| CREDIT_MENU | 20 | Menu de crédito | REQUEST_AMOUNT, LOAN_STATUS, SIMULATION_MENU, MAIN_MENU |
| REQUEST_AMOUNT | 21 | Pedir valor de crédito | CONFIRM_LOAN |
| CONFIRM_LOAN | 22 | Confirmar crédito | PROCESSING_LOAN, CREDIT_MENU |
| PROCESSING_LOAN | 23 | Processando | LOAN_COMPLETE |
| LOAN_COMPLETE | 24 | Crédito aprovado | [FIM] |
| LOAN_STATUS | 25 | Estado do empréstimo | CREDIT_MENU |
| SIMULATION_MENU | 26 | Pedir valor simulação | SIMULATION_AMOUNT |
| SIMULATION_AMOUNT | 27 | Mostrar resultado | CONFIRM_LOAN, CREDIT_MENU |
| REQUEST_NAME | 10 | Nome (novo) | REQUEST_BI |
| REQUEST_BI | 11 | BI (novo) | REQUEST_NUIT |
| REQUEST_NUIT | 12 | NUIT (novo) | VALIDATING |
| VALIDATING | 13 | Validação (novo) | REGISTRATION_COMPLETE |
| REGISTRATION_COMPLETE | 14 | Registro completo | [FIM] |
| EXITING | 99 | Saída | [FIM] |

## 🔐 Validações Implementadas

### Número de Telemóvel
- ✅ Começar com 86 ou 87
- ✅ Ter exatamente 9 dígitos
- ✅ Ser numérico

### Valores de Crédito
- ✅ Ser maior que 0
- ✅ Não exceder limite (10000 MZN)
- ✅ Ser numérico

### Opções de Menu
- ✅ Validar contra opções disponíveis
- ✅ Retornar mensagem de erro se inválido
- ✅ Permitir re-entrada

## 📞 Código USSD

**`*777#`** - Nedbank (Novo, baseado em SmartPJ original para *898#)

## ⏱️ Limites de Tempo

- **Duração da sessão:** 5 minutos
- **Renovação:** Automática a cada input
- **Timeout:** Encerra automaticamente após expiração

## 💡 Caracteres Especiais Suportados

- ✓ Cedilha (ç)
- ✓ Trema (ä, ö, ü)
- ✓ Acentos (á, é, í, ó, ú, ã, õ)
- ✓ Símbolo de moeda (MZN)
- ✓ Símbolos (✓, -, •, etc.)

## 🚀 Próximas Melhorias

- [ ] Integração com sistema de pagamentos (Pagamentos)
- [ ] Integração com sistema de transferências (Transferências)
- [ ] Histórico de transações
- [ ] Notificações em tempo real
- [ ] Suporte multi-idioma
- [ ] Rate limiting
- [ ] Logging avançado

---

**Versão:** 1.0  
**Última atualização:** 2025-12-15  
**Status:** ✅ Implementado e pronto para teste
