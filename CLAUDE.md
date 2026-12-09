# Ciência Conferida

Site estático de divulgação científica (GitHub Pages a partir de `docs/`). Visão completa: `README.md`.

## Comandos
- `python3 validar.py` e `python3 build.py` (só biblioteca padrão). Prévia: `python3 -m http.server 8000 --directory docs`.

## Fluxo (cada papel em sessão separada)
- Redator: `equipe/ROTINA-REDATOR.md` → `rascunhos/`. Conferente: `equipe/ROTINA-CONFERENTE.md` → `artigos/` + build.
- Repórter: `equipe/ROTINA-REPORTER.md` → `noticias.json`. Leia só a rotina do papel da sessão.

## Leitura econômica (tokens)
- `docs/` é gerado pelo `build.py`: não abrir para entender o site; edite `build.py`, `assets/` ou os `.md`.
- `equipe/registro.md` é diário: `tail -n 40`. `noticias.json`: `grep`/`head`, não inteiro.
- Para formato de artigo, abra um único artigo de `artigos/` como modelo.

## Regras
- Todo fato com fonte; o validador barra artigo sem 2 fontes ou sem as 3 seções. Não contornar o validador.
- Commits do Claude com autor `Claude <noreply@anthropic.com>`.
