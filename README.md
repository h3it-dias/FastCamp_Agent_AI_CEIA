# FastCamp Agentes de IA · CEIA/UFG

Aulas, práticas e projeto final do **FastCamp de Agentes de IA do CEIA/UFG**.
O repositório segue uma trilha progressiva: começa com um agente ReAct escrito do zero, passa por validação de dados, busca semântica, Google ADK, sistemas multiagente e protocolo A2A, e termina num sistema multiagente de triagem médica com interface web e WhatsApp.

---

## ⭐ Destaque: TIVS, Triagem Inteligente e Visual de Saúde

> 📁 [`projeto_final/`](projeto_final/)

Sistema multiagente de **triagem médica de primeiro nível**: recebe sintomas em texto e imagens de lesões, consulta uma base médica indexada vetorialmente e devolve uma avaliação preliminar com **nível de urgência** e **recomendação de conduta**.

```
Usuário (Streamlit ou WhatsApp)
        │
        ▼
   API FastAPI
        │
        ▼
 Agente Orquestrador
        ├──► Agente de Visão Computacional  (Pixtral 12B)
        ├──► Agente de Busca                (Mistral + Qdrant)
        └──► Agente de Diagnóstico          (Mistral)
```

**Stack:** Google ADK · Mistral (via LiteLLM) · Pixtral 12B · Qdrant · FastAPI · Streamlit · WAHA + n8n

> O TIVS **não substitui** consulta médica. O objetivo é orientar sobre a urgência do caso e o encaminhamento mais adequado.

Instalação, endpoints e exemplos de uso estão no [README do projeto](projeto_final/README.md).

---

## 🧭 Trilha de módulos

| # | Módulo | O que tem | Tecnologias |
|---|---|---|---|
| 1 | [**Agente ReAct**](Agent_ReAct_aula.ipynb) | Implementação do ciclo *Reason + Act* do zero. Na [prática](Agent_ReAct_Pratica.ipynb), um agente ReAct que resolve problemas de força peso | Groq |
| 2 | [**Pydantic**](Pydantic/) | Quatro aulas de modelagem e validação de dados. Na prática, um sistema de inscrição em eventos | Pydantic · FastAPI |
| 3 | [**Embeddings**](Embedding/) | Busca semântica em banco de dados vetorial | FastEmbed · Qdrant |
| 4 | [**Google ADK**](Agents_ADK/) | Introdução ao ADK. Na prática, um sistema multiagente com orquestrador para automação de relatórios | Google ADK · Groq |
| 5 | [**Multiagentes com ADK**](Multi_Agents_ADK/) | **Aula:** um *manager* delegando para sub-agentes de notícias (Google Search), cotação de ações e piadas nerd. **Prática:** pipeline de criação de roteiro de vídeo (ideia → outline → roteiro) | Google ADK · Gemini · Llama 3.1 |
| 6 | [**A2A + Streamlit**](adk_streamlit_aula/) | **Aula:** planejador de viagens com agentes de voo, hospedagem e atividades comunicando via protocolo A2A. **[Prática](adk_streamlit_pratica/):** planejador de estudos com agentes de tópicos, cronograma e exercícios | Google ADK · A2A · Streamlit |
| 7 | [**ADK + WhatsApp**](ADK_WAHA/) | Agente de lembretes e compromissos exposto via API e conectado ao WhatsApp ([`docker-compose.yml`](docker-compose.yml)) | Google ADK · FastAPI · WAHA · n8n |
| 8 | [**Desafio**](Desafio/) | Primeira versão do assistente médico: orquestrador, busca vetorial e diagnóstico com interface web. Foi a base do TIVS | Google ADK · Mistral · Qdrant · Streamlit |
| 9 | [**Projeto final: TIVS**](projeto_final/) | Versão completa, com visão computacional, API e WhatsApp | ver destaque acima |

Os notebooks têm botão **Open in Colab** no topo, então dá pra rodar direto no navegador.

---

## ▶️ Como rodar

Cada pasta é independente e tem suas próprias dependências.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt   # ou o requirements.txt da pasta do módulo
```

As chaves de API são lidas de um arquivo `.env` na pasta do módulo. Dependendo do módulo, ele usa algumas destas variáveis:

```env
GROQ_API_KEY=...
GOOGLE_API_KEY=...
MISTRAL_API_KEY=...
QDRANT_URL=...
QDRANT_API_KEY=...
```

> O `.env` já está no `.gitignore`. Nunca coloque chaves direto no código ou nos notebooks.
