# 📚 Guia de Estudos: Assistente de Delivery Inteligente com AWS Step Functions e Amazon Bedrock

Seja muito bem-vindo ao **Guia de Informática e Estudos Aplicados**! Este e-book técnico foi elaborado para ensinar, de forma didática, visual e aprofundada, como arquitetar e implementar uma solução completa de atendimento automatizado para delivery utilizando os serviços serverless e de Inteligência Artificial Generativa da **Amazon Web Services (AWS)**.

---

## 📑 Sumário

1. [Apresentação e Visão Geral da Arquitetura](#1-apresentação-e-visão-geral-da-arquitetura)
2. [Explicação Conceitual e Detalhamento dos Componentes](#2-explicação-conceitual-e-detalhamento-dos-componentes)
3. [Exemplos Práticos e Cenários de Aplicação](#3-exemplos-práticos-e-cenários-de-aplicação)
4. [Passo a Passo de Implementação no Console AWS](#4-passo-a-passo-de-implementação-no-console-aws)
5. [Especificação ASL (JSON da Máquina de Estados)](#5-especificação-asl-json-da-máquina-de-estados)
6. [Resumo Geral do E-book](#6-resumo-geral-do-e-book)
7. [Exercícios de Fixação com Gabarito Comentado](#7-exercícios-de-fixação-com-gabarito-comentado)
8. [Glossário de Termos Técnicos de Informática e Nuvem](#8-glossário-de-termos-técnicos-de-informática-e-nuvem)

---

## 1. Apresentação e Visão Geral da Arquitetura

No cenário atual da computação em nuvem e inteligência artificial, o desenvolvimento de assistentes virtuais transacionais evoluiu da simples correspondência de palavras-chave para a compreensão profunda de contexto por meio de **Grandes Modelos de Linguagem (LLMs)**.

Entretanto, utilizar apenas um modelo de IA sem controle de fluxo gera inconsistências em sistemas de e-commerce e delivery, onde regras rígidas de negócio (como cálculo de frete, disponibilidade de estoque e confirmação de pagamento) precisam coexistir com a flexibilidade da linguagem natural.

### Arquitetura da Solução

```
+------------------+      JSON      +-------------------------------+
|  Cliente / App   | ------------>  |       AWS Step Functions      |
| (WhatsApp/Web)   |                |  (Orquestrador Serverless)    |
+------------------+                +---------------+---------------+
                                                    |
                         +--------------------------+--------------------------+
                         |                                                     |
                         v                                                     v
          +-----------------------------+                       +-----------------------------+
          |       Amazon Bedrock        |                       |   Serviços Transacionais    |
          |  (Claude 3 / Titan Express) |                       | (DynamoDB / Lambda / SNS)   |
          |  * Extração de Itens        |                       |  * Salvar Pedido            |
          |  * Sugestões Personalizadas |                       |  * Confirmar Pagamento      |
          +-----------------------------+                       +-----------------------------+
```

A combinação do **AWS Step Functions** com o **Amazon Bedrock** oferece o equilíbrio perfeito:
- **AWS Step Functions:** Mantém a máquina de estados, controlando bifurcações, retentativas automáticas e integrações diretas.
- **Amazon Bedrock:** Processa o texto livre enviado pelo cliente, extraindo entidades estruturadas (sabores, tamanhos, quantidades e observações).

---

## 2. Explicação Conceitual e Detalhamento dos Componentes

### O que é o AWS Step Functions?
O **AWS Step Functions** é um serviço de orquestração visual serverless baseado em *Máquinas de Estados Finitos* (FSM). Ele permite decompor uma aplicação em etapas sequenciais, paralelas ou condicionais, com suporte nativo a controle de erros (`Retry`/`Catch`) e manipulação de payloads via JSONPath.

### O que é o Amazon Bedrock?
O **Amazon Bedrock** é um serviço totalmente gerenciado que disponibiliza Modelos de Base (Foundation Models) líderes de mercado (como Anthropic Claude, Meta Llama, AI21 Labs e Amazon Titan) através de uma API unificada, garantindo privacidade de dados corporativos e alta performance sem necessidade de provisionamento de GPUs.

### Por que Integrar Diretamente (Direct SDK Integration)?
Tradicionalmente, desenvolvedores utilizavam funções intermediárias no **AWS Lambda** para chamar APIs de IA. A integração nativa do Step Functions (`arn:aws:states:::bedrock:invokeModel`) elimina código *boilerplate*, reduz a latência e barateia o custo total da solução.

---

## 3. Exemplos Práticos e Cenários de Aplicação

### Cenário 1: Pedido Completo e Estruturado
* **Mensagem do Cliente:** *"Boa noite! Gostaria de pedir uma pizza meio quatro queijos e meio calabresa, massa fina, e um refrigerante guaraná 2L. Entregar na Rua das Flores, 123."*
* **Atuação do Bedrock:** O modelo identifica os sabores compostos, o tamanho padrão, a bebida e o endereço de entrega, gerando uma saída JSON padronizada.
* **Atuação do Step Functions:** O fluxo recebe o JSON, valida a área de entrega e encaminha para o estado de precificação.

### Cenário 2: Ambiguidade ou Itens Faltantes
* **Mensagem do Cliente:** *"Quero uma pizza."*
* **Atuação do Bedrock:** A IA detecta ausência de sabor, tamanho e endereço.
* **Atuação do Step Functions:** O estado `Choice` direciona o fluxo para a rota `SolicitarEsclarecimento`, retornando ao cliente uma mensagem educada com as opções do cardápio.

---

## 4. Passo a Passo de Implementação no Console AWS

Siga as etapas abaixo para configurar o assistente em sua conta AWS:

```
[Etapa 1: Permissões IAM]
       │
       ▼
[Etapa 2: Acesso aos Modelos no Bedrock]
       │
       ▼
[Etapa 3: Criação da State Machine no Step Functions]
       │
       ▼
[Etapa 4: Teste e Validação do Fluxo]
```

### Etapa 1: Configurar a Role no AWS IAM
1. Acesse o console do **IAM** e crie uma nova Role para o serviço `states.amazonaws.com`.
2. Adicione a seguinte política inline para permitir a chamada ao Bedrock:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "bedrock:InvokeModel"
         ],
         "Resource": "arn:aws:bedrock:*:*:model/anthropic.claude-3-haiku-*"
       }
     ]
   }
   ```

### Etapa 2: Solicitar Acesso ao Modelo no Amazon Bedrock
1. No console do **Amazon Bedrock**, vá até o menu lateral **Model access**.
2. Clique em **Modify model access**, selecione **Anthropic > Claude 3 Haiku** (ou outro modelo de sua preferência) e confirme a solicitação.

### Etapa 3: Criar a Máquina de Estados
1. Abra o **AWS Step Functions**, clique em **Create state machine**.
2. Selecione a opção **Write your workflow in code** (ou use o Workflow Studio).
3. Cole a especificação ASL fornecida na seção seguinte e vincule à Role IAM criada na Etapa 1.

### Etapa 4: Executar e Monitorar
1. Clique em **Start execution**.
2. Insira o payload de teste contendo o pedido do cliente e acompanhe o gráfico de transição de estados em tempo real.

---

## 5. Especificação ASL (JSON da Máquina de Estados)

Abaixo está o arquivo de configuração completo em **Amazon States Language (ASL)** para o assistente de delivery:

```json
{
  "Comment": "Assistente de Delivery Inteligente orquestrado com AWS Step Functions e Amazon Bedrock",
  "StartAt": "AnalisarPedidoComBedrock",
  "States": {
    "AnalisarPedidoComBedrock": {
      "Type": "Task",
      "Resource": "arn:aws:states:::bedrock:invokeModel",
      "Parameters": {
        "ModelId": "anthropic.claude-3-haiku-20240307-v1:0",
        "Body": {
          "anthropic_version": "bedrock-2023-05-31",
          "max_tokens": 600,
          "system": "Você é o assistente virtual de uma pizzaria e delivery. Sua tarefa é analisar o pedido do cliente, identificar os itens solicitados, verificar se há dados faltantes (como endereço ou sabor) e fornecer uma resposta cordial com o resumo do pedido e valor estimado. Responda em Português.",
          "messages": [
            {
              "role": "user",
              "content.$": "States.Format('Analise o seguinte pedido enviado pelo cliente: "{}"', $.mensagemCliente)"
            }
          ]
        }
      },
      "ResultSelector": {
        "respostaIA.$": "$.Body.content[0].text"
      },
      "ResultPath": "$.resultadoProcessamento",
      "Next": "VerificarResposta"
    },
    "VerificarResposta": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.resultadoProcessamento.respostaIA",
          "IsPresent": true,
          "Next": "FormatarSaidaSucesso"
        }
      ],
      "Default": "TratarErroProcessamento"
    },
    "FormatarSaidaSucesso": {
      "Type": "Pass",
      "Parameters": {
        "status": "SUCESSO",
        "codigoStatus": 200,
        "mensagemFinal.$": "$.resultadoProcessamento.respostaIA",
        "timestamp.$": "$$.Execution.StartTime"
      },
      "End": true
    },
    "TratarErroProcessamento": {
      "Type": "Fail",
      "Error": "ErroNaAnaliseDoBedrock",
      "Cause": "A resposta do modelo de IA não pôde ser obtida ou retornou vazia."
    }
  }
}
```

---

## 6. Resumo Geral do E-book

| Pilar | Descrição |
|---|---|
| **Arquitetura Serverless** | Elimina a sobrecarga operacional de gerenciar servidores e garante escalabilidade automática sob demanda. |
| **Orquestração Declarativa** | O Step Functions gerencia o ciclo de vida da transação com clareza visual, auditoria integrada e tratamento robusto de falhas. |
| **IA Generativa Especializada** | O Amazon Bedrock oferece compreensão contextual de pedidos complexos em linguagem natural com isolamento de segurança empresarial. |
| **Eficiência de Custos** | Paga-se estritamente pelas transições de estado executadas e pelos tokens processados pela IA, sem custos ociosos. |

---

## 7. Exercícios de Fixação com Gabarito Comentado

### Questão 1 (Múltipla Escolha)
Qual é a principal vantagem de utilizar a integração de serviço otimizada (*Optimized Service Integration*) do AWS Step Functions com o Amazon Bedrock em vez de intermediar as requisições por meio de uma função AWS Lambda?
- **A)** Permitir a execução de modelos de IA locais sem conexão com a internet.
- **B)** Eliminar código intermediário desnecessário, simplificar o tratamento de erros e reduzir latência e custos de execução.
- **C)** Aumentar o limite de tokens dos modelos de base no Bedrock.
- **D)** Substituir o formato JSON por XML nas requisições da aplicação.

---

### Questão 2 (Múltipla Escolha)
Na linguagem ASL (*Amazon States Language*), qual é a finalidade do campo `ResultSelector` em um estado do tipo `Task`?
- **A)** Escolher aleatoriamente qual modelo de linguagem será executado.
- **B)** Definir as credenciais de autenticação da conta AWS.
- **C)** Filtrar e reestruturar a carga útil de resposta bruta do serviço antes de inseri-la no estado da máquina.
- **D)** Impedir que o Step Functions avance para o próximo estado caso ocorra timeout.

---

### Questão 3 (Discursiva)
*Explique como o estado `Choice` contribui para a robustez de um assistente de atendimento automatizado.*

---

### 📝 Gabarito e Comentários

* **Gabarito Questão 1: B**
  * *Comentário:* A integração nativa do Step Functions executa a chamada direta da API do Bedrock (`bedrock:invokeModel`), removendo custos computacionais de funções Lambda auxiliares e aproveitando os mecanismos nativos de *Retry/Catch* da máquina de estados.
* **Gabarito Questão 2: C**
  * *Comentário:* O `ResultSelector` permite selecionar apenas as partes relevantes do JSON retornado pela API (por exemplo, extrair diretamente `$.Body.content[0].text`), evitando carregar metadados pesados de cabeçalho na memória do fluxo.
* **Gabarito Questão 3:**
  * *Comentário Esperado:* O estado `Choice` permite implementar lógica condicional e tomada de decisão determinística no fluxo. Ele avalia variáveis do payload (como a presença de dados obrigatórios ou intenções identificadas pela IA) e direciona a execução para rotas adequadas (como confirmação do pedido, solicitação de endereço ou fallback em caso de erro), garantindo previsibilidade operacional.

---

## 8. Glossário de Termos Técnicos de Informática e Nuvem

| Termo Técnico | Significado e Aplicação |
|---|---|
| **API (Interface de Programação de Aplicações)** | Conjunto de rotinas, protocolos e ferramentas que estabelece a comunicação padronizada entre diferentes sistemas de software. |
| **ASL (Amazon States Language)** | Linguagem declarativa baseada em JSON utilizada para estruturar os estados, tarefas, condições e fluxos de trabalho no AWS Step Functions. |
| **AWS IAM (Identity and Access Management)** | Serviço de controle de acesso que gerencia de forma segura o acesso a recursos e serviços da AWS por meio de políticas, usuários e papéis (*Roles*). |
| **Boilerplate Code** | Blocos de código repetitivos que precisam ser incluídos em muitos lugares com pouca ou nenhuma alteração para permitir o funcionamento de um sistema. |
| **FSM (Finite State Machine / Máquina de Estados Finitos)** | Modelo computacional composto por um número finito de estados, transições e ações, utilizado para projetar sistemas de controle e fluxos lógicos determinísticos. |
| **JSON (JavaScript Object Notation)** | Formato leve e aberto de intercâmbio de dados estruturados em texto, legível tanto por humanos quanto por máquinas. |
| **JSONPath** | Linguagem de consulta para extrair e filtrar elementos específicos de documentos e estruturas de dados em JSON. |
| **LLM (Large Language Model / Grande Modelo de Linguagem)** | Algoritmo de Inteligência Artificial de aprendizado profundo treinado em grandes volumes de texto para sintetizar, traduzir e gerar linguagem natural. |
| **Payload** | Conjunto principal de dados trafegado em uma mensagem, requisição ou resposta de rede, excluindo os cabeçalhos de controle e metadados. |
| **Prompt Engineering (Engenharia de Prompt)** | Prática de estruturar e otimizar instruções de texto fornecidas a modelos de IA para obter respostas precisas e desejadas. |
| **Serverless (Computação sem Servidor)** | Modelo de arquitetura em nuvem onde o provedor gerencia automaticamente a infraestrutura, alocação de servidores e escalabilidade, cobrando apenas pelo uso efetivo. |
| **Token** | Unidade básica de texto (como uma palavra ou fragmento de caractere) processada por modelos de linguagem durante a inferência. |
