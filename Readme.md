# Pré-validação de migração assistida por IA: Projuris X -> Projuris Y

**Autora:** Maria Pilar Aponte

**Contexto:** projeto de simulação feito para o Case Técnico de IA da Starian (vaga de Analista de Serviços Pl, Migração de Sistemas)

> Todos os dados deste projeto são **fictícios**, criados para simulação. Nenhum dado de cliente real foi usado.

---

## 1. Objetivo

Diagnosticar, validar e padronizar a planilha exportada do sistema legado (Projuris X) antes da carga no Projuris Y, usando IA no De-Para dos valores divergentes, com revisão humana.

A ideia é encontrar os problemas **antes da carga**, e não quando o cliente começa a homologar os dados.

---

## 2. A base

- **Arquivo:** `dados/cliente_a_processos.csv` (separador `;`)
- **O que cada linha representa:** um processo jurídico
- **Tamanho:** 405 linhas e 7 colunas

| Coluna | Significado |
|---|---|
| `ID_PROCESSO` | Identificador do processo no sistema antigo |
| `NUMERO_PROCESSO` | Número do processo no padrão CNJ (ex.: 0001234-56.2020.5.12.0001) |
| `AREA` | Área do processo, escrita como o cliente cadastrava no sistema antigo |
| `COMARCA` | Comarca |
| `DATA_DISTRIBUICAO` | Data de distribuição (dd/mm/aaaa) |
| `VALOR_CAUSA` | Valor da causa no formato brasileiro (1.234,56) |
| `SITUACAO` | Ativo, arquivado ou suspenso |

A planilha foi criada com problemas de propósito, imitando o que aparece numa migração real: números vazios, datas impossíveis, valores fora do formato, linhas repetidas e a mesma área escrita de vários jeitos.

---

## 3. Estrutura do repositório

```
projeto_case_tecnico_IA/
├── dados/
│   └── cliente_a_processos.csv        # planilha exportada do Projuris X (entrada)
└── saida/
    ├── carga_projuris_y.csv           # processos prontos para carga
    ├── rejeitados_devolver_cliente.csv # problemas para o cliente corrigir na origem
    ├── lacunas_funcionais.csv         # processos sem área equivalente no Projuris Y
    └── depara_area.csv                # De-Para aprovado, com método e confiança
├── grafico_problemas.png              # gráfico gerado na Sprint 4
├── migracao_projuris.ipynb            # notebook com todo o processo
├── Readme.md
├── requirements.txt

```

---

## 4. Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/pilaraponte/projeto_case_tecnico_IA.git
   cd projeto_case_tecnico_IA/
   ```
2. Crie o ambiente e instale as dependências (Windows/PowerShell):
   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. Abra o notebook no VS Code, selecione o kernel `.venv` e execute todas as células (**Executar Tudo**).
4. Os arquivos da pasta `saida/` e o gráfico são gerados novamente a partir da planilha original.

Ambiente usado: Python 3.14, pandas, RapidFuzz e matplotlib.

---

## 5. Diagnóstico (Sprint 1)

| Verificação | Resultado encontrado |
|---|---|
| Dimensões | 405 linhas e 7 colunas, todas lidas como texto para preservar os valores originais |
| O que cada linha representa | Um processo. São 405 linhas para 400 processos distintos: as 5 linhas a mais são repetições completas |
| Campos vazios | `NUMERO_PROCESSO`: 15 (3,7%); `DATA_DISTRIBUICAO`: 4 (1,0%); 0 nas demais |
| Linhas repetidas | 5 (1,2%), com mesmo ID e mesmos dados: indício de exportação duplicada |
| Variações de escrita em `AREA` | 16 valores distintos antes e depois de `strip` + `upper`. A padronização simples não encontrou nenhuma variação, mas vários valores significam a mesma área (ex.: `RT`, `Reclamação Trab.` e `TRABALHISTA` = Trabalhista) |

---

## 6. Decisões de tratamento (Sprint 2)

O dado é do cliente. Nenhum valor é inventado ou corrigido sem registro: o que não puder ser carregado vai para um relatório com o motivo, que volta para o cliente corrigir na origem.

| Problema | Decisão | Justificativa |
|---|---|---|
| Linhas repetidas | Manter só a primeira e registrar as demais | Um processo não pode existir duas vezes no sistema novo. No meu mini-projeto de varejo eu mantive as duplicatas, porque lá elas representavam quantidade; aqui não |
| Número do processo vazio | Rejeitar e devolver ao cliente | O número identifica o processo e não dá para deduzi-lo |
| Data vazia | Rejeitar e devolver ao cliente | Inventar uma data afetaria prazos jurídicos |
| Formatos inválidos | Validar com funções e rejeitar com o motivo | São regras objetivas: resolvo com código, sem IA |
| Variações em `AREA` | De-Para em camadas, com revisão do analista nas sugestões da IA | São variações de significado, que a padronização simples não detecta |
| Área sem equivalente no Projuris Y | Marcar como lacuna funcional e encaminhar para CS e Comercial | É uma diferença entre os sistemas, não um erro do cliente |

---

## 7. Funções e De-Para com IA (Sprint 3)

**Validação por regras:**
- `validar_numero(valor)`, `validar_data(valor)` e `validar_valor(valor)`: cada uma recebe um valor e retorna o motivo do erro, ou `None` se estiver certo.
- `validar_linha(linha)`: aplica as três validações e retorna a lista de problemas da linha.


**De-Para da coluna `AREA`:** `sugerir_depara(valor)` tenta primeiro o caminho mais simples:
1. Se o valor já é igual a uma área do Projuris Y, ele é usado direto.
2. Se não, o RapidFuzz compara a escrita com o catálogo. Só aceito a sugestão com nota 90 ou mais.
3. O que sobra (siglas e sinônimos) vai para um modelo de IA, e a sugestão sempre passa pela revisão do analista.

O limite de 90 veio de um teste: o RapidFuzz sugeriu "Regulatório" para "Reclamação Trab.", com nota 44. Ele entende escrita, mas não significado.

> Nesta simulação, as respostas do modelo de IA estão escritas no código (`RESPOSTAS_LLM_SIMULADAS`). Em produção, seriam uma chamada à API de um LLM, enviando só a lista de valores distintos, nunca os dados dos processos.

---

## 8. Resultados (Sprints 4 e 5)

| Métrica | Resultado |
|---|---|
| Linhas recebidas | 405 |
| Problemas encontrados antes da carga | 51 (12,6% das linhas) |
| Processos prontos para carga | 327 (80,7%) |
| Processos com `AREA` fora do padrão do Projuris Y | 250 de 354 válidos (70,6%) |
| Valores de `AREA` resolvidos sem IA | 10 de 16 (62,5%) |
| Lacunas funcionais | 1 área (Societário), 27 processos |

![Problemas encontrados na planilha](grafico_problemas.png)

**Conferência final:** 405 linhas = 5 repetidas + 46 rejeitadas + 327 para carga + 27 lacunas. O valor das causas também bate: R$ 87.706.514,20 nos válidos = R$ 81.458.325,15 na carga + R$ 6.248.189,05 nas lacunas.

---

## 9. Conclusões

1. Das 405 linhas, 327 processos (80,7%) estão prontos para a carga, e nenhuma linha nem nenhum valor se perderam.
2. Foram encontrados 51 problemas antes da carga, que de outra forma só apareceriam na homologação. Número e data do processo concentram 80% deles.
3. A padronização simples não encontrou nenhuma variação em `AREA`, mas 70,6% dos processos tinham a área fora do padrão. Sem o De-Para, a maior parte da base não entraria corretamente.
4. 10 dos 16 valores de `AREA` foram resolvidos sem IA. Os outros 6 eram siglas e sinônimos e precisaram da IA, com revisão do analista.
5. 27 processos de Societário (R$ 6,2 milhões em causas) não têm área equivalente no Projuris Y. Isso precisa ser alinhado com o cliente no início do projeto.

---

## 10. Uso de IA neste projeto

Usei o Claude como apoio.

A escolha do problema vem da minha experiência tratando planilhas de importação de clientes,
e as decisões de tratamento e a leitura dos resultados são minhas.

A base técnica vem do que estou estudando agora. Faço o Carreira Tech, na Trilha de Análise de
Dados da SC TECH, onde aprendi a estrutura que usei aqui: diagnosticar a base antes de mexer,
justificar cada decisão de limpeza, criar funções e conferir o antes e depois.

A estrutura em sprints e o formato deste README seguem o meu
[mini-projeto de Análise de Dados com Python](https://github.com/pilaraponte/Miniprojeto_MariaPilar_T8).

Usei o Claude para gerar o código etapa por etapa, com explicação de cada parte, e para revisar
os textos. Eu executei cada etapa no VS Code, conferi os resultados e tomei as decisões. Também foi
ele que me apresentou o RapidFuzz. Duas ideias vieram da IA e eu adotei: resolver o De-Para em
camadas, da mais barata para a mais cara, e enviar ao modelo só a lista de valores distintos.

