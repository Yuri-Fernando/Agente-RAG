# 📚 Agente-RAG — agente RAG multicanal em n8n, de documentos no Google Drive a respostas contextuais no Telegram

### n8n · OpenAI (GPT-4o-mini, Embeddings, Whisper) · Supabase Vector Store · Telegram · Google Drive · Google Calendar

![plataforma](https://img.shields.io/badge/plataforma-n8n-4a5563) ![license](https://img.shields.io/badge/license-MIT-4a5563)

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada**

Projeto desenvolvido como parte de uma linha contínua de **Pesquisa e Desenvolvimento em n8n, RAG, IA generativa, automação e arquitetura de soluções SaaS**.

O projeto explora a construção de um agente inteligente capaz de integrar **documentos, memória, canais de comunicação, busca semântica e automação de agenda** em um único workflow.

A arquitetura foi desenvolvida para investigar como workflows em n8n podem evoluir de automações isoladas para **sistemas reutilizáveis de IA, agentes multimodais e componentes aplicáveis a produtos SaaS**.

---

## Descrição / Contexto

O **Agente-RAG** implementa um agente baseado em **Retrieval-Augmented Generation (RAG)** utilizando n8n como camada de orquestração, Google Drive como fonte documental, Supabase como armazenamento vetorial e Telegram como canal de interação.

O sistema também integra OpenAI para geração de embeddings, processamento de linguagem, transcrição de áudio e análise de imagens.

Além das consultas sobre documentos, o agente possui integração com **Google Calendar**, permitindo consultar disponibilidade e gerenciar eventos por meio de conversação.

```mermaid
flowchart TB
    n1["Google Drive"]
    n2["Ingestão"]
    n3["Extração de conteúdo"]
    n4["Embeddings"]
    n5["Supabase Vector Store"]
    n6["RAG Agent"]
    n7["Telegram / API / Chat"]
    n8["Resposta contextual"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7 --> n8
```

---

## 🎯 Objetivo

O projeto foi desenvolvido para investigar aplicações de:

- Retrieval-Augmented Generation;
- Agentes conversacionais;
- Automação com n8n;
- Busca semântica;
- Integração entre múltiplas APIs;
- Processamento multimodal;
- Automação de documentos;
- Automação de agenda;
- Arquiteturas reutilizáveis para SaaS;
- IA aplicada a workflows e processos.

---

## ⚙️ Funcionalidades

#### 1. Ingestão e Indexação de Documentos

O workflow monitora uma pasta do **Google Drive** para identificar arquivos novos ou atualizados.

Processo:

```mermaid
flowchart TB
    n1["Google Drive"]
    n2["Detectar novo / atualizado"]
    n3["Remover versão anterior"]
    n4["Download"]
    n5["Extração do conteúdo"]
    n6["Geração de embeddings"]
    n7["Supabase Vector Store"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7
```

#### Recursos

- Monitoramento de arquivos;
- Atualização de documentos;
- Remoção de versões antigas;
- Download automático;
- Extração de conteúdo;
- Geração de embeddings com OpenAI;
- Armazenamento vetorial no Supabase;
- Busca semântica.

O objetivo é manter a base documental atualizada e disponível para recuperação contextual pelo agente.

---

#### 2. Agente de IA com RAG

O agente utiliza **GPT-4o-mini** integrado ao Supabase Vector Store.

O fluxo combina:

- Prompt;
- Memória de conversação;
- Busca semântica;
- Contexto dos documentos;
- Geração de respostas.

```mermaid
flowchart TB
    n1["Pergunta"]
    n2["Retriever"]
    n3["Supabase Vector Store"]
    n4["Documentos relevantes"]
    n5["Contexto"]
    n6["GPT-4o-mini"]
    n7["Resposta"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7
```

O agente pode ser acessado por:

- Webhook/API;
- Chat;
- Telegram.

---

#### 3. Interação Multicanal no Telegram

O bot suporta diferentes formatos de entrada.

##### Texto

Consulta diretamente o agente RAG.

##### Áudio

```mermaid
flowchart LR
    n1["Áudio"]
    n2["OpenAI Whisper"]
    n3["Transcrição"]
    n4["RAG Agent"]
    n5["Resposta"]
    n1 --> n2 --> n3 --> n4 --> n5
```

##### Imagem

```mermaid
flowchart LR
    n1["Imagem"]
    n2["GPT-4o-mini Vision"]
    n3["Análise"]
    n4["Agente"]
    n5["Resposta"]
    n1 --> n2 --> n3 --> n4 --> n5
```

##### Fallback

Mensagens não reconhecidas recebem uma resposta apropriada ao contexto do workflow.

---

#### 4. Memória Conversacional

O agente utiliza memória para manter o contexto das interações realizadas durante a conversa.

A memória permite que perguntas relacionadas possam ser interpretadas considerando o histórico anterior.

```mermaid
flowchart LR
    n1["Mensagem Atual"]
    n2["Memória"]
    n3["Contexto da Conversa"]
    n4["RAG"]
    n5["Resposta"]
    n1 --> n2 --> n3 --> n4 --> n5
```

---

#### 5. Integração com Google Calendar

Além da recuperação de conhecimento, o agente pode executar operações relacionadas à agenda.

#### Operações disponíveis

- Buscar compromissos;
- Verificar disponibilidade;
- Criar eventos;
- Atualizar eventos existentes;
- Solicitar informações faltantes;
- Trabalhar com `eventID` para atualização.

Exemplo de fluxo:

```mermaid
flowchart TB
    n1["Usuário:<br/>'Agende uma reunião amanhã às 15h'"]
    n2["Agente"]
    n3["Verifica informações"]
    n4["Google Calendar"]
    n5["Verifica disponibilidade"]
    n6["Cria evento"]
    n7["Confirmação pelo Telegram"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7
```

Quando faltam informações, o agente pode solicitar dados como:

- Nome;
- Data;
- Horário;
- Descrição.

---

## 🏗️ Arquitetura

```mermaid
flowchart TB
    drive["Google Drive<br/>Document Sources"] --> n8n["n8n<br/>Ingestion Flow"]
    n8n --> emb["Embeddings OpenAI"]
    emb --> vs["Supabase Vector Store"]
    vs --> agent["RAG Agent<br/>GPT-4o-mini"]
    subgraph canais["Canais e ferramentas"]
        tg["Telegram Channel"]
        api["Webhook / API"]
        cal["Google Calendar"]
    end
    agent --> tg
    agent --> api
    agent --> cal
```

---

## ⚙️ Funcionamento — Fluxo Geral

```mermaid
flowchart TB
    n1["1. Documento é criado ou atualizado no Google Drive"]
    n2["2. n8n detecta a alteração"]
    n3["3. Documento é baixado"]
    n4["4. Conteúdo é extraído"]
    n5["5. Embeddings são gerados"]
    n6["6. Vetores são armazenados no Supabase"]
    n7["7. Usuário envia mensagem"]
    n8["8. Telegram / API recebe a solicitação"]
    n9["9. Agente interpreta a entrada"]
    n10["10. Busca semântica recupera documentos relevantes"]
    n11["11. GPT-4o-mini gera a resposta"]
    n12["12. Quando necessário, Google Calendar executa ações"]
    n13["13. Resposta retorna ao usuário"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7 --> n8 --> n9 --> n10 --> n11 --> n12 --> n13
```

---

## 🛠️ Tecnologias

| Categoria | Tecnologias |
|---|---|
| Orquestração | **n8n** |
| LLM | **OpenAI GPT-4o-mini** |
| Embeddings | **OpenAI Embeddings** |
| Speech-to-Text | **OpenAI Whisper** |
| Vision | **GPT-4o-mini Vision** |
| Vector Store | **Supabase** |
| Documentos | **Google Drive API** |
| Chat | **Telegram Bot API** |
| Agenda | **Google Calendar API** |
| Integração | **Webhook / REST API** |

---

## Arquitetura RAG

O pipeline segue a estrutura clássica de Retrieval-Augmented Generation:

```mermaid
flowchart TB
    n1["Documents"]
    n2["Chunking / Processing"]
    n3["Embeddings"]
    n4["Vector Store"]
    n5["Semantic Retrieval"]
    n6["Relevant Context"]
    n7["LLM"]
    n8["Generated Answer"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7 --> n8
```

A diferença é que o fluxo utiliza o **n8n como camada de orquestração**, conectando as etapas de ingestão, armazenamento, recuperação e interação.

---

## Integração com Google Drive

O Google Drive atua como fonte documental do sistema.

O workflow pode:

- Monitorar uma pasta;
- Detectar arquivos novos;
- Detectar alterações;
- Remover versões anteriores;
- Atualizar embeddings;
- Manter a base vetorial sincronizada.

Isso permite utilizar uma coleção documental dinâmica como fonte de conhecimento para o agente.

---

## Integração com Supabase

O Supabase atua como camada de armazenamento vetorial.

Responsabilidades:

- Armazenamento dos embeddings;
- Persistência dos documentos processados;
- Busca semântica;
- Manutenção da base de conhecimento.

```mermaid
flowchart LR
    n1["Documento"]
    n2["Embedding"]
    n3["Supabase"]
    n4["Semantic Search"]
    n5["Context"]
    n1 --> n2 --> n3 --> n4 --> n5
```

---

## Integração com Telegram

O Telegram funciona como principal interface conversacional.

O agente suporta:

- Texto;
- Áudio;
- Imagem;
- Conversas contextualizadas;
- Consultas RAG;
- Operações de agenda.

---

## 🚀 Aplicações — Casos de Uso

#### FAQ Inteligente

Criar uma base de perguntas e respostas utilizando documentos armazenados no Google Drive.

#### Consulta Documental

Permitir consultas sobre:

- Relatórios;
- Contratos;
- Documentos;
- Procedimentos;
- Materiais internos.

#### Assistente Multimodal

Permitir que usuários enviem:

- Texto;
- Áudio;
- Imagens.

#### Agendamento Inteligente

Permitir criar e consultar compromissos pelo Telegram.

#### Knowledge Assistant

Utilizar documentos como fonte de conhecimento para um agente conversacional.

#### SaaS

A arquitetura pode servir como base experimental para produtos SaaS de:

- Assistentes corporativos;
- Knowledge Bases;
- Atendimento automatizado;
- Document Intelligence;
- Consultas internas;
- Agentes especializados.

---

## 🔬 Linha de Pesquisa — n8n, RAG e SaaS

Este projeto faz parte da mesma linha de **Pesquisa e Desenvolvimento em automação inteligente** utilizada em outros experimentos com n8n.

A investigação busca combinar:

```text
n8n
 +
RAG
 +
LLMs
 +
Memória
 +
APIs
 +
Automação
 +
SaaS
```

A intenção é construir componentes reutilizáveis que possam ser incorporados em diferentes agentes e produtos baseados em IA.

O projeto explora especialmente como o n8n pode funcionar como uma camada de **orquestração de agentes**, conectando dados, ferramentas, canais e serviços externos sem acoplar toda a solução a uma única aplicação.

---

## O que este projeto demonstra

- Implementação de RAG;
- Engenharia de workflows com n8n;
- Integração de LLMs;
- Embeddings;
- Busca semântica;
- Vector Stores;
- Memória conversacional;
- Processamento multimodal;
- Speech-to-Text;
- Vision;
- Integração com Google Drive;
- Integração com Telegram;
- Integração com Google Calendar;
- Integração com APIs REST;
- Automação orientada a eventos;
- Construção de agentes de IA;
- Arquitetura reutilizável para SaaS;
- Pesquisa aplicada em Agentic AI.

---

## ▶️ Como rodar localmente

### 1. Clonar o repositório

```bash
git clone https://github.com/Yuri-Fernando/Agente-RAG.git
cd Agente-RAG
```

### 2. Configurar o n8n

Disponibilize uma instância do n8n e configure as credenciais necessárias.

### 3. Configurar integrações

Configure:

- Google Drive;
- Google Calendar;
- Supabase;
- OpenAI;
- Telegram Bot.

### 4. Importar o workflow

Importe o arquivo:

```text
AGENTE_RAG.json
```

para o n8n ([`AGENTE_RAG.json`](AGENTE_RAG.json)).

### 5. Configurar credenciais

Associe as credenciais aos respectivos nodes do workflow.

### 6. Ativar o workflow

Após a configuração das integrações, ative o workflow e utilize o Telegram para interagir com o agente.

---

## 🔐 Segurança e Configuração

Nunca publique:

- API Keys;
- Tokens;
- Credenciais de bots;
- Credenciais do Google;
- Chaves do Supabase;
- Secrets de Webhooks.

Utilize variáveis de ambiente e as credenciais internas do n8n.

---

## 📁 Estrutura do repositório

```text
Agente-RAG/
├── AGENTE_RAG.json             # workflow exportado do n8n (ingestão, agente RAG, Telegram, Calendar)
├── PROMPT AGENTE TELEGRAM.rtf  # prompt do agente usado no Telegram
├── Planilha clientes.xlsx      # planilha de exemplo usada nos testes do workflow
├── Reuniões com clientes.docx  # documento de exemplo para a base documental
└── README.md
```

| Arquivo | Conteúdo |
|---|---|
| [`AGENTE_RAG.json`](AGENTE_RAG.json) | workflow do n8n para importar |
| [`PROMPT AGENTE TELEGRAM.rtf`](PROMPT%20AGENTE%20TELEGRAM.rtf) | prompt do agente |
| [`Planilha clientes.xlsx`](Planilha%20clientes.xlsx) | dados de exemplo |
| [`Reuniões com clientes.docx`](Reuni%C3%B5es%20com%20clientes.docx) | documento de exemplo |

---

## ⚠️ Limitações

- O sistema depende dos serviços externos utilizados;
- A qualidade do RAG depende da qualidade e atualização dos documentos;
- A qualidade das respostas depende do modelo LLM;
- Processamento de áudio depende da qualidade da transcrição;
- Análise de imagens depende das capacidades do modelo utilizado;
- A arquitetura depende da disponibilidade do n8n e das APIs integradas;
- A versão atual é uma aplicação de pesquisa e portfólio, não uma plataforma SaaS comercial completa.

---

## 🗺️ Roadmap

**F0 — Workflow RAG multimodal** ✅ Concluída — ingestão do Google Drive, Supabase Vector Store, agente GPT-4o-mini, Telegram (texto, áudio, imagem) e Google Calendar em `AGENTE_RAG.json`.

**F1 — Melhorias futuras** ⏳ Planejada — itens abaixo, nenhum implementado nesta versão.

### 🔮 Melhorias Futuras

- Interface web própria;
- Multi-tenant;
- Autenticação de usuários;
- Dashboard de utilização;
- Analytics de consultas;
- Avaliação automática de respostas;
- Reranking de documentos;
- Hybrid Search;
- RAG multimodal mais avançado;
- Memória de longo prazo;
- Agent routing;
- Integração com Slack;
- Integração com Notion;
- Integração com Microsoft Teams;
- API própria;
- Containerização;
- Observabilidade;
- Versionamento da base de conhecimento;
- Painel SaaS para gerenciamento de agentes.

---

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada**

O projeto está concluído em sua versão atual e documentado como uma implementação funcional de **RAG multimodal com n8n**, integrando documentos, busca semântica, LLMs, memória, Telegram e Google Calendar.

Ele faz parte de uma linha contínua de pesquisa aplicada em **n8n, Agentic AI, RAG, automação, marketing e SaaS**, servindo como base para novos experimentos e componentes reutilizáveis em futuras soluções de IA.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
