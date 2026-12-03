# Comparativo geral: 12 LLMs testados em CPU Haswell (AVX2) — resumo e tabela

**Resumo:** Consolidamos os resultados dos **12 modelos de linguagem** avaliados na bancada padronizada do AgroEcoLab em um computador modesto sem GPU (Intel Core i5-4590, AVX2, 16 GB de RAM DDR3). Os testes cobriram de 258M a 27B parâmetros entre modelos densos, *Edge* (PLE), ternários e recorrentes, medindo velocidade, memória, aderência a instruções em português, JSON estrito, modo *thinking* e visão/OCR de diagrama agroecológico. O melhor equilíbrio geral foi alcançado pelo [`Gemma 4 E2B it`](2026-12-01-gemma4-e2b-haswell.md) (**10,88 tok/s** em texto, OCR **8/8** em 62,3 s e *thinking* funcional em 33,4 s), enquanto modelos como [`Bonsai-2-27B`](2026-11-30-openset-llm-bonsai-2-27b-haswell.md), [`SenseNova-Loop-9B`](2026-12-01-sensenova-loop-9b-haswell.md), [`Aion-1.0-Instruct-2.3B`](2026-12-01-aion-2-3b-haswell.md) e [`Granite Docling 258M`](2026-12-01-granite-docling-258m-haswell.md) apresentaram limitações práticas ou resultados negativos relevantes para uso interativo neste hardware.

| Metadado | Valor |
|---|---|
| **Data** | 01/12/2026 *(bateria executada entre 30/11 e 01/12/2026)* |
| **Versão** | 1.0 |
| **Responsável editorial** | AgroEcoLab (pesquisa independente) |
| **Estado editorial** | Publicado (fixada como síntese principal dos testes) |
| **Classificação** | Experimental (síntese comparativa) |
| **Área de pesquisa** | Modelos compactos e inferência em hardware limitado |

---

## Por que fizemos este comparativo

Entre 30/11 e 01/12/2026, o laboratório executou uma bateria sistemática para responder quais famílias de LLMs de pesos abertos são efetivamente utilizáveis apenas na CPU em máquinas antigas com AVX2 e memória DDR3 — típicas de laboratórios domésticos, escolas e escritórios rurais. Esta página reúne em um só lugar os números comparáveis, os links para os **12 relatórios individuais** e para a análise dedicada da [família Qwen3.5](2026-12-01-familia-qwen35-haswell.md).

---

## Ambiente e o que foi testado

- **Hardware de referência:** Intel Core i5-4590 @ 3,30 GHz (4 núcleos físicos / 4 threads, AVX2 + FMA + F16C, **sem AVX-512**), 16 GB RAM DDR3, sem GPU dedicada, Ubuntu 26.04.1 LTS (Xubuntu).
- **Engines principais:** `ik-llama-server` (commit `c9643ae`, `-t 3 -tb 4 -rtr --cache-ram 0`) e `llama-server` *mainline* (build `12818`, commit `a38695013`). Para `Bonsai-2-27B` foi incluído o `openset-llm` (`0.2.0-dev`, commit `e3de71522`) e para `Aion-2.3B` um build customizado do `llama.cpp` (`e4b620af` + patch `aion`).
- **Protocolo comum:** `temperature=0`, `seed=42`, `cache_prompt=false`, contexto 8.192 (exceto `Bonsai-2-27B`: 4.096/2.400), bateria `prompts_agroeco.json` (`curta_factual`, `explicacao_tecnica`, `json_estrito` e `visao_diagrama`), com triagem automática complementada por leitura humana.

---

## Tabela comparativa geral (12 modelos)

A tabela abaixo apresenta a configuração de referência (ou melhor quantização em CPU Haswell) observada em cada relatório individual:

| Modelo (relatório individual) | Porte / Quant. ref. | Engine | Geração (tok/s) | RSS pico | 2 frases | JSON | *Thinking* (1.200 tok) | Visão / OCR ("Milheto") | Veredito prático |
|---|---|---|---:|---:|---|---|---|---|---|
| [**`Gemma 4 E2B it`**](2026-12-01-gemma4-e2b-haswell.md) | 4,65B (~2,3B ef.) / `IQ4_XS` | `ik` | **10,88** *(9,90 `Q4_K_M`)* | 3,15 GiB | 100% | Válido e coerente | **Funciona** (33,4 s) | **62,3 s / 8/8** (`ik`) | **Melhor equilíbrio geral (texto + visão + *thinking*)** |
| [**`Gemma 4 E4B it`**](2026-12-01-gemma4-e4b-haswell.md) | 7,52B (~4,5B ef.) / `IQ4_XS` | `ik` | 5,55 *(5,30 `Q4_K_M`)* | 5,10 GiB | 100% | Válido e coerente | **Funciona** (93,6 s) | 133,3 s / **8/8** (*mainline*) | Melhor explicação técnica (6/6), custo ~2× o E2B |
| [**`Qwen3.5-0.8B`**](2026-11-30-qwen35-0-8b-haswell.md) | 0,75B / `Q4_K_M` | `ik` | **24,34** | **750 MiB** | 0% | Sintaxe 100%, semântica fraca | Falha (`length`, 49,9 s) | 40,2 s / 7/8 (*mainline*) | Triagem rápida; erros factuais graves sem revisão |
| [**`Qwen3.5-2B`**](2026-11-30-qwen35-2b-haswell.md) | 1,88B / `IQ4_XS` | `ik` | **12,05** *(10,36 `Q4_K_M`)* | 1,36 GiB | 100% | Coerente em `IQ4_XS`; `Q4`/`Q8` inventam | Falha (`length`, 111,9 s) | 104–139 s / 7/8 | Bom texto interativo em `IQ4_XS`; visão lenta/errada |
| [**`Qwen3.5-4B`**](2026-12-01-qwen35-4b-haswell.md) | 4,21B / `Q4_K_M` | `ik` | 5,34 | 3,08 GiB | 100% | Semântica boa; `IQ4_XS` sem `}` | Falha (`length`, 259,9 s) | 185–236 s / **8/8** | Texto e OCR confiáveis, porém visão demorada (3–4 min) |
| [**`Qwen3.5-9B`**](2026-12-01-qwen35-9b-haswell.md) | 8,95B / `IQ4_XS` | `ik` | 3,38 *(3,10 `Q4_K_M`)* | 5,40 GiB | 100% | Válido e coerente | **Funciona** (191 s) | 219,4 s / **8/8** (*mainline*) | Sólido para tarefas em lote/assíncronas |
| [**`SmolLM3-3B`**](2026-12-01-smollm3-3b-haswell.md) | 3,08B / `IQ4_XS` (`Q4` *mainline*) | `ik` / *mainline* | 7,63 (`ik`) / **9,21** (*mainline*) | 2,34 / 3,78 GiB | 100% | Válido (cercas Markdown no `Q4`) | **Funciona** (63,0 s) | N/A (*text-only*) | Bom *thinking*; confunde cobertura com "ervas daninhas" em *no_think* |
| [**`Ternary-Bonsai-2-9B`**](2026-12-01-bonsai-2-9b-haswell.md) | 8,95B / `PQ2_0` | `ik` | 5,87 | 2,77 GiB | 100% | Válido e coerente | **Funciona** (87,1 s) | 225,7 s / 7/8 | Único ternário viável; leve em RAM para 9B |
| [**`SenseNova-Loop-9B`**](2026-12-01-sensenova-loop-9b-haswell.md) | 9,2B / `Q4_K_M` | `ik` | 1,90 | 6,18 GiB | 100% | Válido | **Funciona** (86,6 s) | 467,8 s / **8/8** | Qualidade boa, mas muito lento (não interativo) |
| [**`Aion-1.0-Instruct-2.3B`**](2026-12-01-aion-2-3b-haswell.md) | 2,3B / `IQ4_XS` | build custom | 11,33 *(9,48 `Q4_K_M`)* | 2,00 GiB | **0%** | **0/14 válidos** (sem `]`) | Inoperante (`reasoning=0`) | N/A (*text-only*) | Negativo: pior formatação e exige build próprio |
| [**`Granite Docling 258M`**](2026-12-01-granite-docling-258m-haswell.md) | 258M / `Q8_0` | `ik` | **62,0–69,9** | **528 MiB** | N/A | N/A | N/A | 23,5–25,4 s / **0–1/8** | Negativo para diagrama: só extraiu cabeçalho |
| [**`openset-llm` / Bonsai-2-27B**](2026-11-30-openset-llm-bonsai-2-27b-haswell.md) | 27B / `PQ2_0` e `PTQ1_0` | `ik` / `openset-llm` | 2,55–2,72 (`PQ2_0` limpo) / 1,87 (`PTQ1_0` carga) | ~7,2 GB pesos | N/A | N/A | N/A | N/A | Negativo para uso interativo; apenas lote lento |

---

## Principais achados transversais

1. **Limite físico da memória DDR3 e regra das 3 threads:** em Haswell sem AVX-512, o barramento DDR3-1600 (~19–21 GB/s reais) satura rapidamente. Usar **`-t 3 -tb 4`** superou `-t 4 -tb 4` tanto no 27B (~+30%) quanto no 0,8B (~+39%).
2. **`ik-llama-server` vs. *mainline*:** na maioria dos modelos testados, o `ik` entregou menor consumo de RAM (economia de 19% a 31% em `Q4_K_M`) e melhor *decode* em texto, enquanto o *mainline* teve vantagem de velocidade em casos pontuais (`SmolLM3-3B` em `Q4_K_M`, e *prefill* de visão na família Qwen).
3. **Limiar do modo *thinking*:** nos modelos `Qwen3.5` de `0.8B`, `2B` e `4B`, o *thinking* entrou em loop em inglês sem emitir resposta final; apenas cinco modelos concluíram o raciocínio com `stop`: `Gemma 4 E2B` (33,4 s), `SmolLM3-3B` (63,0 s), `SenseNova-Loop-9B` (86,6 s), `Bonsai-2-9B` (87,1 s), `Gemma 4 E4B` (93,6 s) e `Qwen3.5-9B` (191 s).
4. **OCR de termos técnicos ("Milheto"):** apenas `Gemma 4 E2B` (62 s), `Gemma 4 E4B` (133 s), `Qwen3.5-4B` (185–236 s), `Qwen3.5-9B` (219–257 s) e `SenseNova-Loop-9B` (468 s) transcreveram "Milheto" corretamente.
5. **Resultados negativos importam:** `Bonsai-2-27B` (~2 tok/s), `SenseNova-Loop-9B` (1,9 tok/s), `Aion-2.3B` (0/14 JSONs válidos e 0% de 2 frases) e `Granite Docling 258M` (0–1/8 termos no diagrama) foram documentados integralmente para evitar retrabalho futuro.

---

## Recomendações práticas por cenário (CPU Haswell DDR3)

| Cenário de uso | Modelo e quantização recomendados | Observação |
|---|---|---|
| **Uso interativo equilibrado (texto + visão + *thinking*)** | [`Gemma 4 E2B it`](2026-12-01-gemma4-e2b-haswell.md) (`IQ4_XS` texto / `Q4_K_M` visão, `ik`) | ~10,9 tok/s em texto, OCR 8/8 em ~62 s |
| **Texto interativo leve em RAM** | [`Qwen3.5-2B`](2026-11-30-qwen35-2b-haswell.md) (`IQ4_XS`, `ik`) | ~12,1 tok/s e ~1,36 GiB de RSS |
| **Triagem ultrarrápida / teste de pipeline** | [`Qwen3.5-0.8B`](2026-11-30-qwen35-0-8b-haswell.md) (`Q4_K_M`, `ik`) | ~24,3 tok/s e ~750 MiB, exige revisão humana |
| **Modelo ~9B econômico em RAM (texto)** | [`Ternary-Bonsai-2-9B`](2026-12-01-bonsai-2-9b-haswell.md) (`PQ2_0`, `ik`) | ~5,9 tok/s e ~2,77 GiB de RSS |
| **Maior cobertura técnica / tarefas em lote** | [`Gemma 4 E4B it`](2026-12-01-gemma4-e4b-haswell.md) (`IQ4_XS`) ou [`Qwen3.5-9B`](2026-12-01-qwen35-9b-haswell.md) (`IQ4_XS`) | 3,4–5,6 tok/s; uso assíncrono |

---

## Limitações gerais da bateria

- Todos os ensaios ocorreram **apenas em CPU** (sem GPU) em uma única máquina (`i5-4590`, DDR3) e sob carga concorrente variável do desktop em parte das janelas.
- A bateria avaliou 4 prompts fixos em pt-BR (com imagem sintética de diagrama e contexto de 8.192 tokens); **não constitui validação agronômica humana** nem substitui testes em fotos reais de campo ou documentos PDF escaneados.
- Áudio não foi testado em nenhum modelo (ausência de prompt de áudio na bateria).

---

## Referências e arquivos associados

- Síntese por família: [Família Qwen3.5 (`0.8B` a `9B`) em CPU Haswell](2026-12-01-familia-qwen35-haswell.md).
- Relatórios individuais: [`Gemma 4 E2B`](2026-12-01-gemma4-e2b-haswell.md), [`Gemma 4 E4B`](2026-12-01-gemma4-e4b-haswell.md), [`Qwen3.5-0.8B`](2026-11-30-qwen35-0-8b-haswell.md), [`Qwen3.5-2B`](2026-11-30-qwen35-2b-haswell.md), [`Qwen3.5-4B`](2026-12-01-qwen35-4b-haswell.md), [`Qwen3.5-9B`](2026-12-01-qwen35-9b-haswell.md), [`SmolLM3-3B`](2026-12-01-smollm3-3b-haswell.md), [`Bonsai-2-9B`](2026-12-01-bonsai-2-9b-haswell.md), [`SenseNova-Loop-9B`](2026-12-01-sensenova-loop-9b-haswell.md), [`Aion-1.0-Instruct-2.3B`](2026-12-01-aion-2-3b-haswell.md), [`Granite Docling 258M`](2026-12-01-granite-docling-258m-haswell.md) e [`openset-llm` / Bonsai-2-27B](2026-11-30-openset-llm-bonsai-2-27b-haswell.md).
- Registros técnicos internos completos em `pesquisas/laboratorio/` (não incluídos no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 01/12/2026 | Síntese comparativa geral dos 12 modelos testados na bancada Haswell, fixada como primeira publicação dos testes. |
