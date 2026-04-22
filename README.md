# 🤖 Agente Text-to-SQL — Atividade GenAI | RocketLab

Agente de IA capaz de responder perguntas em linguagem natural sobre dados de um sistema de e-commerce, convertendo-as automaticamente em consultas SQL sobre um banco SQLite.

**Stack:**
- Framework: [PydanticAI](https://docs.pydantic.dev/latest/concepts/pydanticai/)
- Modelo: Gemini 2.5 Flash / Flash Lite
- Banco: SQLite3 (`banco.db`)
- Linguagem: Python 3

**Técnicas implementadas:**
1. **Baseline naive** — schema completo no prompt
2. **Schema Linking** — selecionar só tabelas/colunas relevantes
3. **Information Retrieval** — valores distintos das colunas relevantes
4. **Self-Correction** — loop ReAct com autocorreção de erros SQL
5. **Guard Rails** — bloqueio de operações de escrita (INSERT/UPDATE/DELETE)

---

## 🚀 Passo a passo para executar no Google Colab

A forma mais fácil de rodar este projeto é pelo **Google Colab**, sem precisar instalar nada localmente.

### 1. Abrir o notebook no Google Colab

1. Acesse [colab.research.google.com](https://colab.research.google.com)
2. Clique em **Arquivo → Abrir notebook → GitHub**
3. Cole a URL deste repositório e selecione o arquivo `Atividade_GenAI_RocketLab.ipynb`

> Ou clique diretamente em: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Vinib80/atividade-genai-rocket-lab/blob/main/Atividade_GenAI_RocketLab.ipynb)

### 2. Obter uma API Key do Google Gemini

1. Acesse [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Faça login com sua conta Google
3. Clique em **"Create API key"** e copie a chave gerada

### 3. Configurar a API Key nos Secrets do Colab

1. No Colab, clique no ícone de **chave 🔑** na barra lateral esquerda (Secrets)
2. Clique em **"Add new secret"**
3. Preencha:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** cole sua chave aqui
4. Ative a opção **"Notebook access"** para liberar o acesso ao notebook

### 4. Fazer upload do banco de dados

O notebook requer o arquivo `banco.db` (banco SQLite com os dados do e-commerce).

1. No painel esquerdo do Colab, clique no ícone de **pasta 📁** (Files)
2. Clique em **"Upload to session storage"**
3. Selecione o arquivo `banco.db` do seu computador

> ⚠️ O arquivo `banco.db` não está incluso neste repositório por ser muito grande. Certifique-se de tê-lo disponível antes de executar.

### 5. Executar o notebook

1. Clique em **"Runtime → Run all"** (ou `Ctrl+F9`) para executar todas as células em sequência
2. Aguarde a instalação das dependências (primeira célula) — isso pode levar alguns segundos
3. As células seguintes irão:
   - Carregar a API Key e conectar ao banco de dados
   - Montar o schema do banco
   - Construir e testar o agente Text-to-SQL com diferentes técnicas

---

## 💻 Execução local (alternativa)

Caso prefira rodar o projeto localmente, siga os passos abaixo.

### Pré-requisitos

- Python 3.10 ou superior
- `pip` atualizado

### 1. Clonar o repositório

```bash
git clone https://github.com/Vinib80/atividade-genai-rocket-lab.git
cd atividade-genai-rocket-lab
```

### 2. Criar e ativar um ambiente virtual

```bash
python -m venv venv

# Linux/macOS
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Instalar as dependências

```bash
pip install pydantic-ai google-generativeai python-dotenv jupyter
```

### 4. Configurar a variável de ambiente

Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:

```env
GEMINI_API_KEY=sua_chave_aqui
```

> Substitua `sua_chave_aqui` pela sua chave obtida no [Google AI Studio](https://aistudio.google.com/app/apikey).

### 5. Adicionar o banco de dados

Coloque o arquivo `banco.db` na raiz do projeto (mesma pasta do notebook).

### 6. Executar o notebook

```bash
jupyter notebook Atividade_GenAI_RocketLab.ipynb
```

Abra o link exibido no terminal, localize o notebook no navegador e execute as células em ordem.

> **Observação:** o notebook usa `from google.colab import userdata` para carregar a API Key. Ao rodar localmente, esta célula irá falhar — nesse caso, comente a linha de importação e substitua a leitura da chave por `os.getenv("GEMINI_API_KEY")`. A variável de ambiente já estará disponível via arquivo `.env` carregado pelo `python-dotenv`.

---

## 📂 Estrutura do projeto

```
atividade-genai-rocket-lab/
├── Atividade_GenAI_RocketLab.ipynb  # Notebook principal
├── banco.db                          # Banco de dados SQLite (não incluso no repo)
└── README.md
```

---

## 🗄️ Schema do Banco de Dados

| Tabela | Descrição | Registros |
|---|---|---|
| `dim_consumidores` | Dados dos consumidores | ~99k |
| `dim_produtos` | Catálogo de produtos | ~33k |
| `dim_vendedores` | Dados dos vendedores | ~3k |
| `fat_pedidos` | Pedidos com datas e status de entrega | ~99k |
| `fat_pedido_total` | Valores totais por pedido | ~99k |
| `fat_itens_pedidos` | Itens individuais de cada pedido | ~113k |
| `fat_avaliacoes_pedidos` | Avaliações e comentários | ~95k |
