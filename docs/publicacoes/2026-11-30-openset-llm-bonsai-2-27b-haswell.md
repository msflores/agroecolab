# Testando um LLM de 27B apenas em CPU antiga: `openset-llm` e Bonsai-2-27B em Haswell (AVX2)

**Resumo:** Avaliamos se a engine `openset-llm` — que combina quantização ternária (`PTQ1_0`) e *speculative decoding* (MTP) — torna viável rodar um modelo de 27 bilhões de parâmetros em um computador modesto, sem GPU, com processador Intel Haswell (AVX2) e 16 GB de RAM DDR3. Embora os kernels AVX2 do projeto superem o `ik_llama.cpp` no mesmo arquivo de 1 bit (+17% na geração), o gargalo de banda da memória DDR3 e a ausência de instruções AVX-512 limitaram o desempenho final a ~1,9–2,5 tokens/s. O resultado é negativo para adoção no hardware testado, mas mapeia com precisão o teto físico de modelos grandes em CPUs antigas.

| Metadado | Valor |
|---|---|
| **Data** | 30/11/2026 |
| **Versão** | 1.0 |
| **Responsável editorial** | AgroEcoLab (pesquisa independente) |
| **Estado editorial** | Em revisão para publicação |
| **Classificação** | Experimental (resultado negativo relevante) |
| **Área de pesquisa** | Modelos compactos e inferência em hardware limitado |

---

## Por que fizemos este teste

Uma das linhas de investigação do AgroEcoLab é avaliar até onde modelos de linguagem de pesos abertos conseguem rodar localmente em computadores comuns — sem placa de vídeo dedicada, sem custo recorrente de API e com controle total dos dados.

Em novembro de 2026, o projeto [`openset-llm`](https://github.com/opensetlabs/openset-llm) (Open Set Labs, licença MIT) chamou atenção ao prometer inferência rápida de um modelo de 27B (**Ternary Bonsai-2-27B**, da PrismML, baseado no Qwen3.8-27B) apenas na CPU e em 8 GB de RAM, atingindo 17–20 tokens/s em servidores com instruções AVX-512.

Como a realidade de laboratórios domésticos, escolas e escritórios rurais costuma envolver máquinas mais antigas, testamos a engine em um desktop corporativo usado com processador Intel de 4ª geração (**Haswell**, lançado em 2014) e memória DDR3.

**Hipótese testada:** em uma CPU Haswell com AVX2 e DDR3, os kernels de 256 bits e o *speculative decoding* (MTP) do `openset-llm` superam o `ik_llama.cpp` rodando o mesmo modelo de 27B?

---

## Ambiente e o que foi testado

| Componente | Especificação |
|---|---|
| **Hardware** | Intel Core i5-4590 @ 3,30 GHz (4 núcleos físicos, AVX2 + FMA + F16C, **sem AVX-512**), 16 GB RAM DDR3, sem GPU |
| **Sistema** | Linux (Xubuntu) |
| **Engine A** | `openset-llm` `0.2.0-dev` (build `10777`, commit `e3de71522`), compilado nativamente com `-march=haswell` (`GGML_NATIVE=ON`) |
| **Engine B** | `ik_llama.cpp` (commit `c9643ae`, build `1`) |
| **Modelo A (`openset-llm` e `ik`)** | `Ternary-Bonsai-2-27B-PTQ1_0.gguf` (5,95 GB) + sidecar MTP `mtp-Qwen3.8-27B-Q4_0.gguf` (enxertado, 266 MB) |
| **Modelo B (`ik`)** | `Ternary-Bonsai-2-27B-PQ2_0.gguf` (6,70 GiB) e variante `Uncensored-Heretic-v2-PQ2_0.gguf` |

A compilação nativa do `openset-llm` foi auditada no binário final: 0 instruções AVX-512 (`zmm`) e 28.633 instruções AVX2 (`ymm`), ativando corretamente o caminho de kernels de 256 bits.

---

## Como os testes foram conduzidos

- **Interface e parâmetros:** servidor HTTP local (`/v1/chat/completions`), uma requisição por vez, `temperature=0` e geração limitada a **128 tokens** (`max_tokens=128`).
- **Prompt padrão:** *"Explique em um parágrafo o que é adubação verde."* (além de uma pergunta factual curta — *"Qual a capital da Argentina?"* — para avaliar o comportamento do *speculative decoding* em respostas curtas).
- **Contexto configurado:** 4.096 tokens no `openset-llm` e 2.400 tokens no `ik_llama.cpp`.
- **Métricas:** velocidade de leitura do prompt (*prompt eval*, em tok/s) e velocidade de geração (*decode*, em tok/s), extraídas diretamente do bloco `timings` do servidor.

---

## Resultados

### 1. Ajuste de threads no `ik_llama.cpp` (máquina limpa)

Antes da comparação entre engines, medimos o impacto do número de threads em máquina limpa (0 KB de swap), com `-rtr --cache-ram 0` no arquivo `PQ2_0`:

| Configuração | Leitura do prompt (tok/s) | Geração (tok/s) |
|---|---:|---:|
| `-t 4 -tb 4` | 7,30–7,92 | 2,04–2,06 |
| **`-t 3 -tb 4` (melhor resultado)** | **7,48–7,81** | **2,55–2,72** |
| `-t 2 -tb 3` | 6,85–7,25 | 2,40–2,43 |

Usar **3 threads na geração e 4 no processamento em lote** (`-t 3 -tb 4`) rendeu ~30% mais velocidade que ocupar todos os 4 núcleos.

### 2. Comparativo controlado: `openset-llm` vs. `ik_llama.cpp`

Na bateria comparativa (`temperature=0`, 128 tokens), todas as configurações foram medidas sob a mesma condição do sistema (em uso paralelo, com *load average* ~5,4 e 2,5 GB em swap):

| Engine e quantização | Configuração | Leitura do prompt (tok/s) | Geração (tok/s) |
|---|---|---:|---:|
| `ik_llama.cpp` (`PQ2_0` oficial) | `-t 3 -tb 4 -rtr` | 6,15 | **2,07** |
| `ik_llama.cpp` (`PTQ1_0`) | `-t 3 -tb 4 -rtr` | 4,15 | 1,60 |
| `openset-llm` sem MTP (`PTQ1_0`) | `-t 4` | 5,44 | 1,80 |
| `openset-llm` sem MTP (`PTQ1_0`) | `-t 3` | 4,28 | 1,78 |
| **`openset-llm` sem MTP (`PTQ1_0`)** | **`-t 3 -tb 4`** | **5,35** | **1,87** |
| `openset-llm` com MTP (`PTQ1_0`) | `-t 4` | 4,32 | 1,67 |
| `openset-llm` com MTP (`PTQ1_0`) | `-t 3` | 4,57 | 2,00 |
| `openset-llm` com MTP (`PTQ1_0`) | `-t 3 -tb 4` | 4,38 | 1,68 |

**Três leituras diretas dos números:**

1. **No mesmo arquivo (`PTQ1_0`), o `openset-llm` venceu:** entregou **+17% na geração** (1,87 vs. 1,60 tok/s) e **+29% na leitura de prompt** (5,35 vs. 4,15 tok/s) frente ao `ik_llama.cpp`. Os kernels de 256 bits funcionam.
2. **No resultado geral, o `PQ2_0` no `ik_llama.cpp` foi mais rápido:** mesmo ocupando mais RAM, o formato de 2 bits (`PQ2_0`) superou o de 1 bit (`PTQ1_0`) nas duas engines (2,07 vs. 1,87 tok/s sob carga; e 2,72 tok/s em máquina limpa).
3. **O *speculative decoding* (MTP) só ajudou em respostas curtas:** na pergunta curta sobre a capital da Argentina, o MTP saltou de ~1,8 para **~3,0 tok/s (+68%)**. Em prosa corrida de 128 tokens, porém, oscilou entre ganho marginal e queda (1,68–2,00 tok/s).

---

## O que explica esses resultados

- **Parede física da DDR3:** uma memória DDR3-1600 em *dual-channel* entrega cerca de **19–21 GB/s reais**. Como gerar cada token exige ler todo o modelo da RAM (~7,2 GB no `PQ2_0`), atingir 2,72 tok/s já consome ~19,6 GB/s — praticamente 100% do barramento. Por isso, 3 threads já saturam a memória e a 4ª thread apenas disputa o processador com o sistema operacional.
- **Custo de desempacotamento sem AVX-512 VBMI:** o formato ternário compacto (`PTQ1_0`, que empacota 5 valores ternários por byte) reduz o tráfego de memória, mas exige mais trabalho da CPU para decodificar os pesos em instruções AVX2 comuns. Na prática, o custo computacional anulou a economia de banda frente ao `PQ2_0`.
- **Custo de verificação do MTP sem AVX-512 VNNI:** verificar tokens especulativos sem instruções vetoriais modernas encarece o passo de validação; quando o texto fica mais aberto e menos previsível (prosa explicativa), o ganho desaparece.

---

## Limitações do experimento

- **Carga do sistema na bateria comparativa:** a Tabela 2 foi executada com carga paralela (*load* ~5,4 e 2,5 GB de swap), o que reduziu os valores absolutos em ~20–25% frente à máquina limpa. Os números da Tabela 2 valem para **comparação relativa entre engines**; normalizando pela degradação medida no próprio `ik_llama.cpp`, o `openset-llm` em máquina limpa ficaria estimado em **~2,46 tok/s** (ainda abaixo dos **2,72 tok/s** do `ik_llama.cpp` + `PQ2_0`).
- **Diferença de quantização e variante:** o `openset-llm` opera exclusivamente com `PTQ1_0`, enquanto o melhor desempenho do `ik_llama.cpp` ocorreu em `PQ2_0`. A linha de base limpa (Tabela 1) utilizou a variante `Heretic-v2-PQ2_0`, enquanto a bateria comparativa utilizou o `PQ2_0` oficial.
- **Escopo de hardware:** os resultados refletem apenas um sistema x86-64 Haswell com DDR3 e 4 núcleos. Em CPUs modernas com AVX-512 e memória DDR4/DDR5, o comportamento do `openset-llm` é significativamente diferente, conforme documentado pelos autores do projeto.
- **Avaliação de qualidade fora de escopo:** este experimento mediu apenas velocidade e viabilidade operacional; não houve avaliação sistemática de qualidade agronômica das respostas do modelo ternário.

---

## Conclusão e decisão prática

A hipótese foi **refutada para o hardware testado**. Embora o `openset-llm` represente uma engenharia relevante e acelere o formato `PTQ1_0` mesmo em AVX2, ele não superou o `ik_llama.cpp` rodando `PQ2_0` no Intel Core i5-4590 com DDR3.

**Decisões tomadas no laboratório:**

- **Remoção do `openset-llm`:** a engine compilada e os artefatos enxertados foram removidos (~8 GB liberados), sem adoção nesta máquina.
- **Referência para modelos 27B assíncronos:** manter o `ik_llama.cpp` com `-t 3 -tb 4 -rtr` (~2,7 tok/s) quando houver interesse em tarefas em lote sem pressa.
- **Foco para uso interativo:** concentrar a próxima bateria de testes em modelos menores (SLMs de até ~9B de parâmetros), que entregam entre 6 e 10 tok/s no mesmo hardware.

---

## Referências e arquivos associados

- Repositório do projeto avaliado: [opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm) (licença MIT).
- Engine de referência: `ik_llama.cpp` (commit `c9643ae`).
- Modelo base avaliado: PrismML `Ternary-Bonsai-2-27B` (baseado em Qwen3.8-27B).
- Registro técnico interno completo: `pesquisas/laboratorio/2026-11-30-bench-openset-llm-bonsai-2-27b-i5-4590-avx2.md` (não incluído no site estático).

---

## Histórico de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 30/11/2026 | Versão inicial formatada para publicação editorial a partir do relatório experimental de laboratório. |
