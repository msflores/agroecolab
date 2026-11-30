# Site institucional do AgroEcoLab

Este diretório contém o site institucional estático do AgroEcoLab (nome provisório), preparado conforme o `PRD_Site_AgroEcoLab_v0.2.md` (Seções 9.3, 13 e 16), disponível em `../docs/PRD_Site_AgroEcoLab_v0.2.md`. Ele é a raiz do repositório público do site.

## Endereço público

- Site: <https://msflores.github.io/agroecolab/>
- Repositório: <https://github.com/msflores/agroecolab>

**Estado: MVP publicado e validado em produção no GitHub Pages.** O site está no ar em <https://msflores.github.io/agroecolab/>; o build local passa em modo estrito e o deploy automático pela branch `main` foi concluído com sucesso (workflow run #1). Permanecem em aberto: e-mail de contato, licença do código e dos direitos editoriais, identidade visual definitiva e repositórios dos demais projetos.

## Status de implementação

| Item | Situação |
|---|---|
| MkDocs + tema Material | Configurado em `mkdocs.yml`; versões fixadas em `requirements.txt` |
| Seis áreas do MVP | Páginas publicadas |
| Três projetos, com estágios distintos | Ordem: 1) Base de Datasets, 2) AgroEcoGemma4-E2B, 3) Assistente via WhatsApp; sem links de repositório |
| GitHub Actions / GitHub Pages | Workflow em `.github/workflows/deploy.yml`; publicação automática a partir da branch `main` |
| Deploy em produção | Validado no GitHub Pages (workflow run #1, `success`), com sitemap público preenchido |
| Build local | `uv run mkdocs build --strict` concluído com código 0 |
| Modelo de relatório | Criado em `docs/publicacoes/modelo-relatorio.md`, com todos os metadados exigidos |
| Redação das páginas | Revisada para publicação em português brasileiro; aviso discreto do nome provisório mantido |
| Repositório público | <https://github.com/msflores/agroecolab> |
| URL canônica e sitemap | `site_url` definida; `sitemap.xml` preenchido no build |
| Conteúdo institucional definitivo | Pendente: nome, e-mail, licença e identidade visual seguem em aberto |

## Estrutura

```text
site/
├── README.md
├── PENDENCIAS.md
├── mkdocs.yml
├── requirements.txt
├── .gitignore
├── .github/workflows/deploy.yml
└── docs/
    ├── index.md
    ├── sobre.md
    ├── pesquisa/
    │   └── index.md
    ├── projetos/
    │   ├── index.md
    │   ├── datasets-agroecologicos.md
    │   ├── agroecogemma4-e2b.md
    │   └── assistente-whatsapp.md
    ├── publicacoes/
    │   ├── index.md
    │   └── modelo-relatorio.md
    ├── contato.md
    └── assets/
        ├── images/.gitkeep
        └── files/.gitkeep
```

## Como executar localmente

Com `uv`, a partir deste diretório (o ambiente já foi criado em `.venv/`):

```bash
uv run mkdocs serve                # http://127.0.0.1:8000
```

Se precisar recriar o ambiente do zero:

```bash
uv venv
uv pip install -r requirements.txt
```

Para validar o build estático (o mesmo comando usado no CI):

```bash
uv run mkdocs build --strict
```

O resultado é gravado em `_site/`. O nome `_site` foi escolhido porque a própria pasta do projeto já se chama `site/`; assim se evita um diretório aninhado `site/site/`. A saída está ignorada em `.gitignore`.

## Publicação

1. O site é publicado automaticamente a cada push na branch `main`, pelo workflow `.github/workflows/deploy.yml`.
2. No GitHub, a fonte do Pages deve estar em **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. `site_url` em `mkdocs.yml` deve permanecer igual à URL pública para manter o link canônico e o sitemap corretos.
4. O workflow usa permissões mínimas — `contents: read`, `pages: write`, `id-token: write` — e não armazena segredos.
5. Antes de publicar, validar com `uv run mkdocs build --strict` e revisar links internos, navegação por teclado e legibilidade.

## Regras editoriais

- O nome AgroEcoLab permanece provisório.
- Textos não inventam resultados, parcerias, equipe, e-mail ou links de repositórios.
- Os três projetos são independentes, em estágios distintos. O Assistente via WhatsApp está em **planejamento experimental** — não é um chatbot em operação.
- Somente material classificado como público pode entrar no site. Nenhum relatório interno foi copiado para cá.
- Links para repositórios de projetos só devem ser inseridos quando houver endereço público aprovado.
- Fora do escopo: CMS, banco de dados, backend, login, formulário, analytics, rastreadores e chatbot.

## Decisões em aberto

Do PRD v0.2 (Seção 15) e de `../PENDENCIAS.md`: nome definitivo da iniciativa; endereço de contato público (e-mail); identidade visual e logotipo; licença do código e direitos do conteúdo editorial; domínio próprio; e repositórios públicos dos projetos AgroEcoGemma4-E2B, Base de Datasets Agroecológicos e Assistente via WhatsApp. A raiz do repositório, o nome provisório `agroecolab`, a branch `main` e a `site_url` já estão definidos.

## Referência

Especificação de origem: `../docs/PRD_Site_AgroEcoLab_v0.2.md`. O documento v0.1 e os demais arquivos preexistentes em `../docs/` foram preservados.
