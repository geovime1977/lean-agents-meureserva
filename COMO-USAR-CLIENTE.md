# Como Usar — assistente-financeiro-baixa-renda

## Pré-requisitos

- Python 3.11+ (ou Node.js 18+ se aplicável)
- Dependências instaladas (ver seção abaixo)

## Instalação

```bash
cd ~/projetos/assistente-financeiro-baixa-renda
uv venv && uv pip install -r requirements.txt
```

## Variáveis de ambiente

Copie `.env.example` para `.env` e preencha as chaves:

```bash
cp .env.example .env
# edite .env com suas credenciais
```

## Iniciar

```bash
uv run streamlit run app.py --server.port 8501
```

## Acessar

Abra o browser em **http://localhost:8501**

## Uso básico

<!-- TODO: adicionar passo a passo com capturas de tela ou exemplos -->

1. ...
2. ...
3. ...

## Problemas comuns

| Problema | Solução |
|---|---|
| "Module not found" | Reinstale as dependências: `uv pip install -r requirements.txt` |
| Porta ocupada | Mude a porta no comando de execução |
| .env não encontrado | Copie `.env.example` para `.env` e preencha |

## Contato

Geovane Virmecati · gvirmecati@gmail.com · (21) 97239-0319
