# Requisitos Funcionais e Não Funcionais

> Ordenados por prioridade (Alta → Média → Baixa).

---

## RF01 — Cadastro de perfil do idoso

| Campo | Valor |
|---|---|
| **Identificador** | RF01 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN01 · HU01 |

**Descrição:** O sistema deve permitir que o familiar responsável cadastre o perfil do idoso com nome, data de nascimento e informações básicas de saúde.

**Critério de aceitação:**

```gherkin
Funcionalidade: Cadastro de idoso
  Cenário: Familiar cadastra idoso com sucesso
    Dado que o familiar está autenticado no sistema
    Quando preenche nome, data de nascimento e confirma o cadastro
    Então o perfil do idoso é criado e o familiar é definido como responsável principal
```

---

## RF02 — Agendamento de consulta ou exame

| Campo | Valor |
|---|---|
| **Identificador** | RF02 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN02 · RN03 · HU03 · HU04 |

**Descrição:** O sistema deve permitir que qualquer familiar vinculado registre um agendamento com data, horário, tipo (consulta ou exame), especialidade e local de atendimento.

**Critérios de aceitação:**

```gherkin
Funcionalidade: Agendamento
  Cenário: Agendamento criado sem conflito de horário
    Dado que o familiar está autenticado e o idoso tem perfil ativo
    Quando informa data, horário, tipo e local sem conflito
    Então o agendamento é salvo com status Pendente e os demais familiares são notificados

  Cenário: Conflito de horário detectado
    Dado que já existe um agendamento no mesmo horário para o idoso
    Quando o familiar tenta agendar no mesmo horário
    Então o sistema exibe um alerta de conflito e impede o cadastro
```

---

## RF03 — Notificação automática de lembretes

| Campo | Valor |
|---|---|
| **Identificador** | RF03 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN02 · RN04 · HU05 |

**Descrição:** O sistema deve enviar notificações automáticas aos familiares vinculados quando um agendamento for confirmado pelo prestador e quando a data do compromisso estiver próxima.

**Critério de aceitação:**

```gherkin
Funcionalidade: Lembretes
  Cenário: Notificação enviada após confirmação
    Dado que um agendamento está com status Pendente
    Quando o prestador confirma o atendimento no painel administrativo
    Então todos os familiares vinculados recebem uma notificação com os detalhes do agendamento
```

---

## RF04 — Painel administrativo do prestador

| Campo | Valor |
|---|---|
| **Identificador** | RF04 |
| **Classificação** | Funcional |
| **Prioridade** | Alta |
| **Referências** | RN04 · HU08 |

**Descrição:** O sistema deve oferecer um front end de gerenciamento para que clínicas e consultórios visualizem, confirmem ou recusem agendamentos recebidos via API.

**Critério de aceitação:**

```gherkin
Funcionalidade: Painel do prestador
  Cenário: Prestador confirma agendamento
    Dado que o administrador está autenticado no painel de gerenciamento
    Quando seleciona um agendamento com status Pendente e clica em confirmar
    Então o status é alterado para Confirmado e as notificações são disparadas aos familiares
```

---

## RNF01 — Segurança e autenticação

| Campo | Valor |
|---|---|
| **Identificador** | RNF01 |
| **Classificação** | Não Funcional |
| **Prioridade** | Alta |
| **Referências** | RN07 · HU09 |

**Descrição:** O sistema deve autenticar usuários com credenciais seguras e garantir que somente familiares vinculados acessem os dados do idoso, protegendo informações sensíveis de saúde.

**Critério de aceitação:**

```gherkin
Funcionalidade: Autenticação
  Cenário: Acesso negado a usuário não vinculado
    Dado que um usuário autenticado não possui vínculo com o perfil do idoso
    Quando tenta acessar os agendamentos desse idoso diretamente via URL
    Então o sistema retorna erro 403 e exibe mensagem de acesso não autorizado
```

---

## RF05 — Vinculação e gerenciamento de familiares

| Campo | Valor |
|---|---|
| **Identificador** | RF05 |
| **Classificação** | Funcional |
| **Prioridade** | Média |
| **Referências** | RN01 · RN07 · HU02 · HU09 |

**Descrição:** O sistema deve permitir que o familiar responsável convide outros usuários para o perfil do idoso e remova acessos previamente concedidos.

**Critério de aceitação:**

```gherkin
Funcionalidade: Controle de acesso familiar
  Cenário: Familiar responsável remove acesso de outro familiar
    Dado que o familiar responsável está autenticado
    Quando remove o vínculo de um familiar cadastrado
    Então o familiar removido perde o acesso imediatamente ao perfil do idoso e aos agendamentos
```

---

## RF06 — Cancelamento de agendamento

| Campo | Valor |
|---|---|
| **Identificador** | RF06 |
| **Classificação** | Funcional |
| **Prioridade** | Média |
| **Referências** | RN06 · HU07 |

**Descrição:** O sistema deve permitir que familiares vinculados cancelem agendamentos com antecedência mínima de 24 horas, bloqueando o cancelamento fora desse prazo.

**Critérios de aceitação:**

```gherkin
Funcionalidade: Cancelamento
  Cenário: Cancelamento dentro do prazo
    Dado que o agendamento ocorrerá em mais de 24 horas
    Quando o familiar solicita o cancelamento
    Então o sistema cancela o compromisso e notifica os demais familiares e o prestador

  Cenário: Cancelamento fora do prazo bloqueado
    Dado que o agendamento ocorrerá em menos de 24 horas
    Quando o familiar tenta cancelar
    Então o sistema exibe mensagem orientando contato direto com o prestador
```

---

## RF07 — Histórico de consultas e exames

| Campo | Valor |
|---|---|
| **Identificador** | RF07 |
| **Classificação** | Funcional |
| **Prioridade** | Média |
| **Referências** | RN05 · HU06 |

**Descrição:** O sistema deve mover automaticamente agendamentos passados para um histórico somente leitura, acessível a todos os familiares vinculados.

**Critério de aceitação:**

```gherkin
Funcionalidade: Histórico
  Cenário: Consulta exibida no histórico após data passada
    Dado que a data de um agendamento já passou
    Quando o familiar acessa a seção de histórico
    Então o sistema exibe o registro sem opções de edição ou cancelamento
```

---

## RNF02 — Usabilidade para público sênior

| Campo | Valor |
|---|---|
| **Identificador** | RNF02 |
| **Classificação** | Não Funcional |
| **Prioridade** | Baixa |
| **Referências** | HU03 · HU05 · HU06 |

**Descrição:** O front end do usuário deve adotar fontes legíveis, botões de tamanho adequado e linguagem simples, considerando que familiares idosos também podem ser usuários do sistema.

**Critério de aceitação:**

```gherkin
Funcionalidade: Acessibilidade
  Cenário: Interface acessível em dispositivo móvel
    Dado que o familiar acessa o sistema em um smartphone
    Quando visualiza a lista de agendamentos
    Então todos os elementos interativos têm tamanho mínimo de 44px e o texto é legível sem zoom
```
