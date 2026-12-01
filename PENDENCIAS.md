# Pendências do site institucional

Lista de decisões e conteúdos ainda em aberto para o site em <https://msflores.github.io/agroecolab/>. Este arquivo fica **fora de `docs/`** e não é publicado no HTML do site.

## Situação atual

- MVP **publicado e validado em produção** no GitHub Pages (workflow run #1, `success`).
- `site_url` definido em `mkdocs.yml`: `https://msflores.github.io/agroecolab/`.
- Repositório do site: <https://github.com/msflores/agroecolab>, branch principal `main`.
- Ordem dos projetos no site: 1) Base de Datasets, 2) AgroEcoGemma4-E2B, 3) Assistente via WhatsApp.

## Referências

- PRD v0.2, Seção 15 (decisões em aberto) e Seção 12 (governança editorial).
- `../PENDENCIAS.md` do espaço central (P-01 a P-19).
- Convenção: marcar `[x]` somente quando a decisão estiver tomada **e** o arquivo indicado tiver sido atualizado, registrando a mudança em `../CHANGELOG.md` e, quando afetar a operação, em `README.md`.

## Contato e canais públicos

- [ ] **Definir e-mail público/institucional de contato** — impacta `docs/contato.md` (seção "Contato"); depois ajustar `docs/index.md` (parágrafo "Contato e repositórios") e `README.md`. Ref.: P-07.
- [ ] **Avaliar outro canal de contato** (telefone ou WhatsApp institucional), apenas se houver necessidade e autorização — impacta `docs/contato.md`. Cuidado de privacidade: não expor número pessoal; usar canal institucional dedicado. Ref.: P-07.
- [ ] **Definir perfis públicos** (GitHub, rede social ou página institucional) — impacta `docs/contato.md`; se virar página própria, atualizar também `mkdocs.yml` (nav). Ref.: P-07.

## Identidade e domínio

- [ ] **Definir o nome definitivo da iniciativa** — impacta `mkdocs.yml` (`site_name`, `site_author` e comentários), `docs/index.md`, `docs/sobre.md`, `docs/contato.md` e `README.md`. Ref.: P-01.
- [ ] **Definir logotipo e identidade visual definitiva** — impacta `mkdocs.yml` (tema, `palette`, `logo`, `favicon`), `docs/assets/images/` e, se necessário, `docs/index.md`. Ref.: P-02.
- [ ] **Decidir sobre domínio personalizado (opcional)** — impacta `mkdocs.yml` (`site_url`), configuração de DNS/Pages no GitHub e possivelmente um arquivo `CNAME`; atualizar `docs/contato.md` e `README.md`. Ref.: P-05.

## Governança e licenciamento

- [ ] **Definir conta/organização GitHub definitiva** (caso migre de `msflores`) — impacta `mkdocs.yml` (`site_url`), `README.md`, `docs/contato.md` e o remoto Git (`origin`). Ref.: P-05/P-06.
- [ ] **Definir licença do código do site** — impacta um novo arquivo `LICENSE` na raiz deste repositório e `README.md`; não exige alteração nas páginas públicas por si só. Ref.: P-03.
- [ ] **Definir política de direitos e licença do conteúdo editorial** — impacta `docs/sobre.md` e, se necessário, uma página própria de licença/uso (criar em `docs/` e adicionar ao `mkdocs.yml`), além de `README.md`. Ref.: P-03.

## Repositórios e projetos

- [ ] **Aprovar e publicar link do repositório da Base de Datasets Agroecológicos** — impacta `docs/projetos/datasets-agroecologicos.md`, `docs/projetos/index.md` e `docs/contato.md`. Ref.: P-08.
- [ ] **Aprovar e publicar link do repositório do AgroEcoGemma4-E2B** — impacta `docs/projetos/agroecogemma4-e2b.md`, `docs/projetos/index.md` e `docs/contato.md`. Ref.: P-06.
- [ ] **Aprovar e publicar link do repositório do Assistente Agroecológico via WhatsApp** — impacta `docs/projetos/assistente-whatsapp.md`, `docs/projetos/index.md` e `docs/contato.md`. Ref.: P-06.
- [ ] **Revisar navegação e ordem dos projetos se novas frentes forem criadas** — impacta `mkdocs.yml` (nav), `docs/projetos/index.md` e `docs/index.md`.

## Conteúdo editorial

- [ ] **Publicar a primeira publicação ou relatório real** — criar `docs/publicacoes/<slug>.md` a partir de `docs/publicacoes/modelo-relatorio.md`, atualizar a lista em `docs/publicacoes/index.md` e a navegação em `mkdocs.yml`. Ref.: PRD Seção 5.5. *Parcial: relatório de 30/11/2026 (`openset-llm` + Bonsai-2-27B em Haswell) adicionado ao site; aguarda revisão editorial antes de marcar como publicado.*
- [ ] **Atualizar continuamente o estágio dos três projetos** — impacta `docs/projetos/datasets-agroecologicos.md`, `docs/projetos/agroecogemma4-e2b.md`, `docs/projetos/assistente-whatsapp.md`, `docs/projetos/index.md` e a tabela de `docs/index.md`. Ref.: RF-10.
- [ ] **Revisar textos quando houver resultados publicáveis** — impacta as páginas de projeto e de publicações; não apresentar avaliação de LLM como validação humana. Ref.: PRD Seção 12.
- [ ] **Revisar links internos e acessibilidade a cada atualização de conteúdo** — impacto transversal em `docs/` e `mkdocs.yml`; validar com `uv run mkdocs build --strict`.

## Observações

- Nenhum item desta lista autoriza publicar dados pessoais, credenciais, documentos restritos ou material com direitos pendentes.
- Ao concluir um item, atualizar este arquivo, o `README.md` (quando afetar a operação) e o `../CHANGELOG.md` da raiz.
