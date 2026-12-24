# Orquestrador de E-mails com Agentes Inteligentes

## Sobre o Projeto

Este sistema utiliza o LangGraph para automatizar o atendimento por e-mail através de uma arquitetura de múltiplos agentes. A solução separa a análise estratégica da execução técnica, mantendo o fluxo modular e extensível.

O agente usa um modelo Gemini e memória semântica para consultar informações relacionadas a conversas anteriores.

## Arquitetura de Agentes

O projeto é composto por dois agentes principais:

- **Agente Classificador (Triage Router):** Atua na entrada do grafo. Analisa a intenção do e-mail e define o caminho do fluxo: responder ou encerrar o processamento para mensagens classificadas como notificar ou ignorar.
- **Agente de Escrita (Response Agent):** Processa e-mails que precisam de resposta e pode escolher ferramentas para buscar ou registrar informações na memória, preparar um e-mail ou solicitar uma reunião.

As ferramentas são conectadas ao grafo por meio do `ToolNode`.

## Funcionamento do Fluxo (Grafos, Nós e Arestas)

O fluxo é gerenciado pela estrutura de grafos do LangGraph:

- **Nós (Ações):** Cada nó representa uma unidade de processamento, como classificação, geração de resposta ou execução de ferramentas.
- **Arestas Condicionais (Orquestração):** Determinam o próximo nó com base no estado atual. Por exemplo, `route_to_tools` verifica se o agente solicitou a execução de uma ferramenta.
- **Memória:** O `InMemoryStore` com ferramentas do LangMem permite armazenar e buscar informações durante a execução. Como o armazenamento é em memória, os dados não são persistidos após o encerramento do processo ou reinício do kernel.

### GIF do Fluxo

![Animação do fluxo do agente](assets/fluxo-agente.gif)

### Diagrama do Grafo (Mermaid)

```mermaid
flowchart TD
    A([Entrada: e-mail]) --> B[Triage Router]
    B --> C{Classificação}
    C -->|respond| D[Response Agent]
    C -->|ignore ou notify| E([END])
    D --> F{Solicitou ferramenta?}
    F -->|Sim| G[ToolNode]
    G --> D
    F -->|Não| E
    E -. "Etapa separada após email_agent.invoke" .-> H[Human-in-the-loop]
    H --> I{Agendar reunião?}
    I -->|Sim| J[Agendar reunião, registrar memória e confirmar por e-mail]
    I -->|Não| K[Registrar acompanhamento e enviar e-mail]
```

O `Human-in-the-loop` é chamado separadamente no notebook, depois que o grafo termina; ele não é um nó do grafo compilado.

## Instalação e Configuração

O projeto é executado em Python. No ambiente virtual selecionado para o notebook, instale as dependências:

```bash
python -m pip install langchain langchain-google-genai langchain-community langgraph pydantic python-dotenv google-generativeai langmem orjson jupyter
```

Configure a chave do Google Gemini em um arquivo `.env` no diretório de execução do notebook:

```env
GOOGLE_API_KEY=sua_chave_google
```

O notebook também lê `TAVILY_API_KEY` na célula de configuração. Ela só é necessária se o projeto usar ferramentas da Tavily; caso contrário, remova essa leitura ou defina a variável antes de executar a célula.

Abra `agente_email_memoria.ipynb` no Jupyter ou VS Code e execute as células em ordem, começando pela configuração e pelas definições de `profile` e `prompt_instructions`.

## Escalabilidade

A estrutura modular permite adicionar capacidades integrando novos nós, ferramentas e arestas, sem reestruturar a lógica central de triagem e resposta.

## Observações

- As funções `write_email` e `schedule_meeting` do notebook são exemplos demonstrativos: não enviam e-mails nem criam eventos reais no Google Calendar. Para isso, é necessário implementar e configurar as respectivas integrações.
- A execução depende de uma chave válida do Google Gemini e de acesso à internet.
