# 🧠 Segundo Cérebro: Engenharia de Agentes de IA, Software e Dados

Projeto desenvolvido como parte do desafio prático da **DIO**, construindo um especialista técnico fundamentado em fontes curadas no **Gemini Notebook** (antigo NotebookLM).

---

## 🎯 Tema e Objetivo
* **Tema:** Arquitetura e Engenharia de Agentes de IA aplicados a Software e Dados.
* **Objetivo:** Construir um especialista técnico capaz de explicar padrões de design de agentes de IA, comparar estratégias de integração com dados (RAG e MCP) e orientar boas práticas de orquestração, guardrails e avaliação em produção, apoiado estritamente em fontes de referência.

---

## 📚 Fontes Selecionadas e Critérios de Confiabilidade
Foram selecionadas **16 fontes em múltiplos formatos** (artigos de engenharia, papers acadêmicos, documentações oficiais de frameworks e vídeos técnicos) para garantir rigor conceitual e aplicabilidade prática:

| Formato | Fonte / Título | Por que é confiável? |
| :--- | :--- | :--- |
| **Artigo Técnico (Web)** | *Building Effective AI Agents* (Anthropic Engineering) | Guia de referência escrito pelos engenheiros da Anthropic detalhando padrões reais de produção (workflows vs. agentes autônomos). |
| **Paper Científico (PDF/Web)** | *ReAct: Synergizing Reasoning and Acting in Language Models* (arXiv) | Artigo acadêmico fundamental (Google Research / Princeton) que estabelece o ciclo de raciocínio e uso de ferramentas externas. |
| **Documentação Oficial (Web)** | Guias de Arquitetura — *LangGraph, CrewAI e AutoGen* | Documentações oficiais dos principais frameworks de mercado para orquestração de estado, ciclos e sistemas multiagentes. |
| **Artigos de Arquitetura (Web)** | *Common Architecture Patterns & Production Blueprints* | Materiais técnicos cobrindo arquitetura em 6 camadas, Model Context Protocol (MCP), RAG, Guardrails e Observabilidade. |
| **Vídeo Técnico (YouTube)** | *AI Agents vs Workflows* | Conteúdo audiovisual didático comparando fluxos determinísticos e loops autônomos na prática. |

---

## 🤖 Diretriz de Comportamento (System Prompt)
Configuração aplicada na aba **Personalizar** do chat do Gemini Notebook:

> *"Comporte-se como um Arquiteto de Software e Especialista em Engenharia de Agentes de IA. Responda sempre de forma técnica, objetiva e estruturada, baseando-se exclusivamente nas fontes fornecidas neste caderno. Ao explicar conceitos, destaque trade-offs arquiteturais, boas práticas de integração com dados e exemplos práticos mencionados nos materiais. Nunca invente informações fora das fontes."*

---

## 💬 Evidências de Interação (Perguntas, Respostas e Fontes)

### 1. Automação Tradicional vs. Workflows de IA vs. Agentes Autônomos
* **Pergunta:** *"Qual é a diferença fundamental entre automação tradicional, workflows de IA e agentes autônomos, e quais são os trade-offs de cada um em produção?"*
* **Síntese da Resposta:** O notebook diferenciou as abordagens pelo controle do fluxo de execução (*Control Flow*): regras rígidas determinísticas na automação tradicional, pipelines orquestrados com etapas pontuais de LLM nos workflows de IA (*sweet spot* para produção) e loops dinâmicos conduzidos pelo próprio modelo nos agentes autônomos. Destacou também o *Princípio da Inteligência Mínima Requerida* e os trade-offs de latência, custo de tokens e auditabilidade.
* **Fontes Citadas:** *Building Effective AI Agents (Anthropic)*, *AI Agents vs Workflows* e guias de arquitetura de produção (citações `1`, `2`, `5`, `6`, `8`, `11`, `15`).

### 2. Padrões de Design e Orquestração Multiagente
* **Pergunta:** *"Quais são os principais padrões de design e orquestração de agentes (como encadeamento, roteamento, paralelização, ReAct e sistemas multiagentes) e quando aplicar cada um?"*
* **Síntese da Resposta:** Detalhou os 5 padrões componíveis de workflows (*Prompt Chaining, Routing, Parallelization, Orchestrator-Workers e Evaluator-Optimizer*), o ciclo autônomo *ReAct* e uma matriz comparativa prática entre **LangGraph** (máquina de estados), **CrewAI** (papéis especializados), **AutoGen** (agentes conversacionais) e **Vendor SDKs**.
* **Fontes Citadas:** *Building Effective AI Agents (Anthropic)*, *ReAct (arXiv)*, *AutoGen Framework Guide* e documentações de orquestração (citações `1`, `2`, `3`, `7`, `8`, `10`, `14`).

### 3. Integração com Dados (RAG/MCP), Guardrails e Observabilidade
* **Pergunta:** *"Como os agentes de IA se integram com ferramentas externas e fontes de dados (como RAG e MCP), e quais práticas de observabilidade, avaliação e guardrails são recomendadas pelos materiais?"*
* **Síntese da Resposta:** Apresentou a arquitetura em 6 camadas, explicando a interoperabilidade via **Model Context Protocol (MCP)**, a separação entre **RAG** (com *reranking*) e **Memória Persistente**, a implementação de **Guardrails em 3 pontos** (Entrada, Ação com menor privilégio/HITL e Saída) e métricas de **Observabilidade e Evals** baseadas em *Golden Sets*.
* **Fontes Citadas:** *Blueprints de Arquitetura de Agentes*, *ReAct (arXiv)* e guias de engenharia em produção (citações `1`, `2`, `3`, `5`, `12`, `16`, `18`, `25`).

---

## 📸 Prints das Citações no Chat

![Evidência 1 - Fluxo de Controle e Citações](evidencia-01.png.png)

![Evidência 2 - Padrões de Orquestração e Citações](evidencia-02.png.png)


---

## 🔗 Link do Gemini Notebook
👉 (https://notebook.google.com/notebook/1fa1b3a5-2c99-4f70-a83c-3568783f20dd)
