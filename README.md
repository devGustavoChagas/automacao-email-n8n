<div align="center">

# 🗓️ Automa

**Pipeline de Event-Driven Orchestration & Processing de E-mails com LLM, Node.js e n8n**

[![n8n Workflow](https://img.shields.io/badge/Orchestrator-n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![JavaScript](https://img.shields.io/badge/Engine-Node.js_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Gmail API](https://img.shields.io/badge/API-Gmail_REST-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](https://developers.google.com/gmail/api)
[![LLM Integration](https://img.shields.io/badge/AI-JSON_Structured_Output-412991?style=for-the-badge&logo=openai&logoColor=white)](https://platform.openai.com)
[![Status](https://img.shields.io/badge/Production-Ready-00C853?style=for-the-badge)]()

<p align="center">
  Sistema de alta resiliência para captura, sanitização, estruturação via linguagem natural e validação determinística de agendamentos recebidos por e-mail.
</p>

</div>

---

## 📌 Visão Geral

O **Automa** resolve o problema crítico do parsing não estruturado de e-mails em operações de atendimento. E-mails de clientes chegam com formatos imprevisíveis, assinaturas visuais, tags HTML ruidosas e headers inconsistentes via API.

Esta arquitetura combina **orquestração assíncrona orientada a eventos**, **algoritmos customizados de busca recursiva profunda em Node.js** e **extração de entidades por LLM com schema JSON estrito**. 

O resultado é um pipeline à prova de alucinações, com score de confiança, desambiguação de duplicidade e roteamento dinâmico de exceções.

---

## 🏛️ Arquitetura do Pipeline

[ Gmail Trigger ] ──► [ Thread Retrieval ] ──► [ Sanitização & Deep Search ]
│
▼
[ DB Audit / Sync ] ◄── [ Engine de Antiduplicidade ] ◄── [ Validação & Scoring ] ◄── [ LLM Structuring ]


### 🔹 Etapas de Processamento

1. **Ingestão Event-Driven:** Monitoramento ativo da caixa de entrada via Gmail API e reconstrução do histórico completo da conversa (`threadId`).
2. **Deep-Search Metadata Extraction:** Algoritmo recursivo em JavaScript que realiza a varredura profunda no payload das mensagens para resolver divergências de cabeçalhos RFC-5322 e isolar o remetente real (`senderEmail`).
3. **Sanitização de Contexto para LLMs:** Remoção de ruídos visuais, seletores CSS, scripts, elementos de resposta citada (`Em ... escreveu:`) e normalização de quebras de linha para otimização do consumo de tokens.
4. **Structured Output Extraction:** Inferência por LLM para conversão do texto livre em um contrato de dados JSON contendo as entidades de agendamento (`nome`, `data`, `horario`, `procedimento`, `profissional`).
5. **Validação Determinística & Scoring:** 
   * Verificação de nulidade em atributos mandatórios.
   * Parsing determinístico do dia da semana (`America/Sao_Paulo`) a partir da data de agendamento.
   * Atribuição do status de decisão (`APROVADO` vs. `REVISAO`) com base em *threshold* de confiança ($\ge 0.75$).
6. **Desambiguação Estrita de Duplicidade:** Filtro contra registros do banco de dados que elimina falsos positivos causados por payloads vazios (`{}`) ou consultas nulas.

---

## 🛠️ Stack Tecnológica

* **Orquestrador de Fluxo:** `n8n`
* **Linguagem de Execução:** `JavaScript` (Node.js ES6+ Async Runtime)
* **API de E-mail:** `Gmail REST API` (Threads & Payload Entities)
* **Modelos de Linguagem:** `OpenAI GPT-4o / Claude 3.5 Sonnet`
* **Formatação e Validação:** `JSON Schema`, `Regex (RFC-5322 compliance)`

---

## ⚙️ Funcionalidades de Engenharia

### 1. Robustez na Extração de Remetente (Deep Search)
A extração de metadados não depende de posições fixas no array de cabeçalhos. O sistema aplica varredura recursiva e regex de alta precisão para resolver endereços do tipo `Nome Cliente <cliente@email.com>` ou objetos aninhados.

### 2. Validação Antiduplicidade à Prova de Falhas
Diferente de abordagens ingênuas baseadas no tamanho de listas, a checagem de conflitos valida explicitamente a presença de dados reais (combinações de `profissional + data + horário` ou `threadId` idêntico), ignorando retornos nulos gerados por conectores de dados.

### 3. Circuit Breaker para Revisão Humana
Requisições que apresentem ambiguidades, falta de atributos obrigatórios ou baixa pontuação de confiança pela IA são automaticamente rotuladas como `REVISAO`, impedindo a gravação de dados inconsistentes na agenda principal.

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
* Instância do **n8n** (Self-hosted ou Cloud)
* Credenciais OAuth2 configuradas para a **Gmail API**
* Chave de API configurada para o provedor de LLM (OpenAI / Anthropic)

### Passo a Passo

1. **Clone este repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/email-booking-automation-engine.git](https://github.com/seu-usuario/email-booking-automation-engine.git)
   cd email-booking-automation-engine
Importação no n8n:

Abra o painel do seu n8n.

Acesse Workflows > Import from File.

Selecione o arquivo workflow.json localizado na raiz deste repositório.

Configuração de Conectores:

Associe suas credenciais da Gmail API ao nó de entrada/recuperação.

Vincule suas credenciais do nó de LLM/AI.

Ajuste o nó de persistência de dados conforme o banco utilizado (Google Sheets, PostgreSQL, Supabase, Airtable, etc.).

Ativação:

Alterne o status do workflow para Active.

📁 Estrutura do Repositório
Plaintext
├── workflow.json       # Definição completa do fluxo exportado do n8n
├── README.md           # Documentação técnica da arquitetura
└── assets/             # Diagramas e prints do fluxo de execução



Desenvolvido por **Gustavo Chagas**
