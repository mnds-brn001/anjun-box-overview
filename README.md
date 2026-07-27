# Anjun Box — Torre de Controle Logística

> **Repositório público de visão e arquitetura.** O código-fonte completo permanece em repositório privado.

Aplicação **Streamlit** para análise da **Tabela Mestra de Tracking** (export Express/SRM): telemetria completa do ciclo de vida do pacote, do pedido no marketplace até a assinatura na porta do consumidor — ou a devolução ao HUB.

Transforma um Excel de 87 colunas (bilíngue 中文/PT) em uma torre de controle com KPIs, alertas automatizados, auditoria de malha, análise de gargalos e drill-down por waybill.

---

## Principais recursos

| Módulo | O que entrega |
|---|---|
| **Torre** | KPIs executivos, funil de status, METROPOLITAN × COUNTRYSIDE, top motivos de ocorrência, matriz de responsabilidade do atraso |
| **Alertas** | Os 3 diagnósticos diários automatizados + auditoria de malha, com export CSV/Excel |
| **Malha** | Ponto de pré-entrega × ponto real/entrada — detecta falhas na tabela de CEPs |
| **Funil HUB** | Gargalos por etapa (média × P90), scatter HUB × Base, pacotes onde o HUB consumiu ≥ 80% do tempo |
| **Last Mile** | Auditoria das 3 tentativas de entrega (POP de devolução), tentativas no mesmo dia |
| **SLA & Risco** | Pirâmide de risco do ciclo fechado, distribuição de atraso, valor em risco por merchant, fila de cobrança |
| **Explorador** | Tabela mestra filtrada e exportável |
| **DNA do Pacote** | Linha do tempo completa (cronotag) de um waybill individual |

### Diagnósticos automatizados

1. **Extravios / Ciclo Fechado (D-1)** — pacotes abertos com atraso ≥ 40 dias ou dentro da janela crítica do ciclo fechado do marketplace. Alimenta a cobrança financeira.
2. **Falsas Devoluções (Infração SOP)** — status `Devolvido pelo ponto` sem as 3 tentativas registradas. Base sujeita a impugnação.
3. **Erro de Malha** — ponto teórico ≠ ponto físico (ex.: D103 Viamão × Alvorada). Acusa falha de roteamento por CEP.
4. **Responsabilidade do Atraso (HUB × Base)** — prova matemática de quem consumiu o SLA: transbordo ou last mile.

---

## Estrutura do projeto

```
anjun_box/
├── app.py                        # Aplicação Streamlit (UI, tabs, gráficos)
├── requirements.txt
├── src/
│   ├── columns.py                # Mapeamento canônico das 87 colunas + labels PT
│   ├── loader.py                 # Leitura, normalização e enriquecimento (flags, risco, malha)
│   └── diagnostics.py            # KPIs, alertas, gargalos, timeline, filtros
├── scripts/
│   └── generate_dummy_data.py    # Gerador de dados sintéticos para demo
├── data/
│   └── anjun_demo_dummy_tracking.xlsx  # Planilha demo (sem PII)
└── docs/
    └── executivo/                # Kit one-pagers + slides (uso interno)
```

### Camadas de dados (a arquitetura da tabela mestra)

| Camada | Colunas-chave | Uso |
|---|---|---|
| 1 · Cadastro & Geografia | CEP, tipo de cidade, região, merchant | Densidade e dificuldade de entrega |
| 2 · Topologia & Malha | Ponto pré-entrega × ponto real | Auditoria da tabela de CEPs |
| 3 · Funil HUB | Timestamps HUB1/2/3 + base, durações | Gargalo de transbordo |
| 4 · Last Mile | 1ª/2ª/3ª tentativa, entregador, motivo | Compliance do POP de devolução |
| 5 · SLA Financeiro | Ciclo fechado, atraso (H/dias) | Régua de multa contratual |

### Métricas derivadas (calculadas no `loader.py`)

- `mesh_mismatch` — divergência ponto teórico × físico
- `sop_violation` — devolução sem 3 tentativas
- `risk_tier` — `ESTOURADO` / `D-1 CRÍTICO` / `D-5 ALERTA` / `ALTO RISCO` / `RISCO MÉDIO` / `MONITORAR`
- `delay_owner` — `HUB (transbordo)` / `BASE (last mile)` / `COMPARTILHADO` (corte em 80% do tempo)
- `hub_share_pct` / `base_share_pct` — fatia de cada elo no tempo operacional
- `loop_remaining_days` — dias restantes até o deadline do ciclo fechado

---

## Stack

- [Streamlit](https://streamlit.io/) — interface e interatividade
- [Pandas](https://pandas.pydata.org/) / [NumPy](https://numpy.org/) — pipeline de dados
- [Plotly](https://plotly.com/python/) — visualizações
- [openpyxl](https://openpyxl.readthedocs.io/) / [XlsxWriter](https://xlsxwriter.readthedocs.io/) — leitura e export Excel

## Notas

- Dados reais de operação **não** são versionados em repositórios públicos.
- Este repositório documenta a arquitetura e o escopo. A implementação completa (app, scripts, kit executivo e demos) permanece privada.
