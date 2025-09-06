# TabNews RAG Chatbot 🤖

Um sistema de chatbot inteligente que utiliza **RAG (Retrieval-Augmented Generation)** para responder perguntas baseadas em artigos do **TabNews**. O projeto combina web scraping automatizado, banco de dados vetorial e uma interface conversacional moderna.

## 🚀 Tecnologias Principais

### Backend (server/)
- **[Mastra](https://mastra.ai/)**: Framework para orquestração de agentes IA
- **[Firecrawl](https://firecrawl.dev/)**: Web scraping avançado de conteúdo
- **PostgreSQL + pgvector**: Banco de dados vetorial para embeddings
- **OpenAI GPT-4o-mini**: Modelo de linguagem para geração de respostas
- **OpenAI text-embedding-3-small**: Modelo para criação de embeddings

### Frontend (client/)
- **[React Router 7](https://reactrouter.com/)**: Framework React moderno
- **[CopilotKit](https://copilotkit.ai/)**: Interface de chat IA integrada
- **TailwindCSS**: Estilização moderna e responsiva
- **TypeScript**: Tipagem estática para maior confiabilidade

## 🏗️ Arquitetura do Sistema

```mermaid
graph TD
    A["👤 Usuário"] --> B["🌐 React Router 7<br/>Frontend (Port 5173)"]
    B --> C["💬 CopilotKit<br/>Chat Interface"]
    C --> D["🔌 HTTP API<br/>/copilotkit"]
    D --> E["🤖 Mastra Framework<br/>Backend (Port 4111)"]
    E --> F["🧠 TabNews Agent<br/>GPT-4o-mini"]
    F --> G["🔍 Vector Query Tool<br/>Semantic Search"]
    G --> H["🗄️ PostgreSQL + pgvector<br/>Embeddings Database"]
    
    I["🕷️ Firecrawl<br/>Web Scraper"] --> J["📰 TabNews Articles<br/>40+ URLs"]
    J --> K["📝 Markdown Content<br/>Extraction"]
    K --> L["✂️ Text Chunking<br/>512 chars, 51 overlap"]
    L --> M["🔢 OpenAI Embeddings<br/>text-embedding-3-small"]
    M --> H
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#f3e5f5
    style E fill:#e8f5e8
    style F fill:#e8f5e8
    style H fill:#fff3e0
    style I fill:#fce4ec
    style J fill:#fce4ec
```

## 🧠 Como Funciona

### 1. **Scraping e Indexação**
O sistema utiliza o **Firecrawl** para extrair conteúdo de artigos específicos do TabNews em formato markdown. O script `store.ts` processa uma lista curada de URLs, incluindo artigos sobre:
- Desenvolvimento de SaaS e empreendedorismo
- Programação e tecnologia
- Projetos pessoais e micro negócios
- Dicas de carreira e mercado de trabalho

### 2. **Processamento Vetorial**
- Cada artigo é dividido em chunks de 512 caracteres com overlap de 51
- Os chunks são convertidos em embeddings usando o modelo OpenAI
- Os embeddings são armazenados no PostgreSQL com pgvector para busca semântica

### 3. **Agente Conversacional**
O `tabsnewsAgent` é configurado com:
- **Instruções específicas** para responder apenas com base no conteúdo indexado
- **Ferramenta de consulta vetorial** para buscar informações relevantes
- **Contexto especializado** no ecossistema TabNews

### 4. **Interface do Usuário**
- Chat popup integrado via CopilotKit
- Interface limpa e moderna com React Router 7
- Conexão em tempo real com o backend via API

## 📋 Configuração e Instalação

### Pré-requisitos
- **Node.js 18+**
- **PostgreSQL 12+ com extensão pgvector**
- **Chaves de API**: OpenAI e Firecrawl

### Configuração do PostgreSQL
1. **Instalar a extensão pgvector:**
   ```sql
   CREATE EXTENSION IF NOT EXISTS vector;
   ```

2. **Criar banco de dados:**
   ```sql
   CREATE DATABASE tabnews_rag;
   ```

3. **Configurar string de conexão:**
   ```
   postgresql://username:password@localhost:5432/tabnews_rag
   ```

### Backend (Servidor)
```bash
cd server/
npm install
```

**Variáveis de ambiente necessárias (criar arquivo `.env`):**
```env
# Configuração do Banco de Dados PostgreSQL com pgvector
POSTGRES_CONNECTION_STRING=postgresql://username:password@localhost:5432/database_name

# Chave da API OpenAI para embeddings e chat
OPENAI_API_KEY=sk-your-openai-api-key-here

# Chave da API Firecrawl para web scraping  
FIRECRAWL_API_KEY=fc-your-firecrawl-api-key-here
```

**Para o cliente (opcional - criar arquivo `.env`):**
```env
# URL do servidor backend (padrão: http://localhost:4111)
VITE_SERVER_URL=http://localhost:4111

# Ambiente de desenvolvimento
NODE_ENV=development
```

**Inicializar o banco vetorial:**
```bash
npm run dev
# Execute o script store.ts para indexar os artigos
```

**Executar o servidor:**
```bash
npm run dev
# Servidor disponível em http://localhost:4111
```

### Frontend (Cliente)
```bash
cd client/
npm install
npm run dev
# Aplicação disponível em http://localhost:5173
```

## 📊 Exemplos de Uso

### Perguntas que o chatbot pode responder:
- *"Como validar uma ideia de SaaS?"*
- *"Quais são as estratégias de marketing para micro SaaS?"*
- *"Como precificar um projeto de desenvolvimento?"*
- *"Que tecnologias estão em alta no mercado brasileiro?"*
- *"Como conseguir os primeiros clientes para um produto digital?"*

### Processo de resposta:
1. **Usuário faz pergunta** na interface
2. **Sistema busca semanticamente** nos embeddings armazenados
3. **Contexto relevante é recuperado** dos artigos do TabNews
4. **GPT-4o-mini gera resposta** baseada apenas no conteúdo encontrado
5. **Resposta é exibida** com fontes e contexto

## 🛠 Estrutura do Projeto

```
├── client/                 # Frontend React Router 7
│   ├── app/
│   │   ├── root.tsx       # Configuração CopilotKit
│   │   ├── routes/        # Páginas da aplicação
│   │   └── welcome/       # Componentes da landing
│   └── package.json       # Dependências frontend
│
├── server/                # Backend Mastra
│   ├── src/
│   │   ├── mastra/
│   │   │   ├── index.ts          # Configuração principal
│   │   │   └── agents/
│   │   │       └── tabsnewsAgent.ts  # Agente especializado
│   │   └── store.ts              # Script de indexação
│   └── package.json              # Dependências backend
```

## 🔧 Personalização

### Adicionar novos artigos:
Edite o array `urls` em `server/src/store.ts` e execute o script novamente.

### Modificar comportamento do agente:
Ajuste as `instructions` em `server/src/mastra/agents/tabsnewsAgent.ts`.

### Customizar interface:
Modifique os componentes em `client/app/` usando TailwindCSS.

## 🚦 Status do Projeto

- ✅ **Scraping automatizado** de artigos TabNews
- ✅ **Indexação vetorial** com PostgreSQL
- ✅ **Agente conversacional** especializado
- ✅ **Interface moderna** com CopilotKit
- ✅ **API REST** para integração
- 🔄 **Expansão da base de conhecimento** (em andamento)

## 🔧 Troubleshooting

### Problemas Comuns

**1. Erro de conexão PostgreSQL:**
- Verifique se o PostgreSQL está rodando
- Confirme se a extensão pgvector está instalada
- Valide a string de conexão no `.env`

**2. Erro nas chaves de API:**
- Confirme se as chaves OpenAI e Firecrawl estão corretas
- Verifique se há saldo suficiente nas contas

**3. Erro de CORS:**
- Confirme se o frontend está rodando na porta 5173
- Verifique as configurações de CORS no `mastra/index.ts`

**4. Scraping falhando:**
- Verifique se os URLs do TabNews ainda estão válidos
- Confirme se a API do Firecrawl está funcionando

## 🎯 Próximos Passos

- [ ] **Expandir base de conhecimento** com mais artigos
- [ ] **Implementar cache** para consultas frequentes
- [ ] **Adicionar autenticação** de usuários
- [ ] **Criar dashboard** de analytics
- [ ] **Implementar feedback** do usuário
- [ ] **Deploy automatizado** com Docker
- [ ] **Monitoramento** e logs estruturados
- [ ] **Testes automatizados** E2E


*Construído com ❤️ usando Mastra, CopilotKit e React Router 7*
