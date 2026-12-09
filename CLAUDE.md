# Diretiva de Contexto Global

Sempre consulte as configurações, comandos e subagentes definidos em `~/.claude/` antes de executar tarefas complexas.

---

# CLAUDE.md — assistente-financeiro-baixa-renda

## Sobre este projeto

- **O que faz:** <!-- TODO: descrever em 1 linha -->
- **Stack:** Python · Streamlit
- **Como rodar:** `uv run streamlit run app.py --server.port 8501`
- **Status:** ativo

## Localização

- **Local:** `~/projetos/assistente-financeiro-baixa-renda/`
- **Backup:** `onedrive-eixoestrategico10:repos/assistente-financeiro-baixa-renda`
- **Nota no vault:** `01 - Profissional/Projetos/assistente-financeiro-baixa-renda.md`

## Comandos principais

```bash
# Instalar
uv venv && uv pip install -r requirements.txt

# Rodar
uv run streamlit run app.py --server.port 8501

# Backup
rclone copy . onedrive-eixoestrategico10:repos/assistente-financeiro-baixa-renda
```

## Governança e riscos

Regras globais: `~/.claude/rules/seguranca.md`.

- **Dono do projeto:** Geovane Virmecati
- **Dados sensíveis:** <!-- TODO: listar se aplicável -->
- **Variáveis de ambiente:** .env (ver .env.example)
