# Classificação de Doenças Foliares em Dispositivos Móveis: Um Estudo Comparativo entre CNN e MobileNetV2

Projeto acadêmico da disciplina de Machine Learning. Compara uma CNN simples treinada do zero
com uma MobileNetV2 ajustada por transfer learning para classificação de doenças foliares em
três culturas comuns entre pequenos produtores (batata, pimentão e milho), a partir do dataset
PlantVillage, com foco em viabilidade de uso **offline em smartphones**.

O treinamento foi realizado em duas rodadas (15 e 50 épocas) para verificar a estabilidade dos
resultados, com registro de consumo de CPU, RAM e GPU a cada época. Veja o artigo completo
(`artigo_sbc.tex`) para a análise detalhada.

## Principais resultados

| Modelo | Parâmetros | Tamanho (MB) | Acurácia (15 ép.) | Acurácia (50 ép.) |
|---|---|---|---|---|
| CNN Baseline | 11.170.121 | 127,88 | 93,61% | 97,83% |
| MobileNetV2 | 2.269.513 | 9,30 | 96,60% | 95,95% |
| MobileNetV2 Quantizado (TFLite int8) | 2.269.513 | 2,42 | 93,50% | 94,00% |

Na rodada inicial a MobileNetV2 venceu; na rodada estendida o baseline assumiu a liderança em
acurácia bruta. Ainda assim, a MobileNetV2 quantizada continua sendo a opção mais viável para
deployment móvel: mais de 50x menor que o baseline, mantendo acurácia competitiva.

## Estrutura do repositório

```
.
├── classificacao_doencas_plantas.ipynb   # Notebook principal (Colab), já executado: carga de
│                                          # dados, pré-processamento, definição, treino (com o
│                                          # callback ResourceMonitor de CPU/RAM/GPU) e avaliação
├── metricas_cnn_baseline.csv             # Métricas por época (1-50) do CNN Baseline
├── metricas_mobilenetv2.csv              # Métricas por época (1-50) da MobileNetV2
├── tabela_consumo_por_rodadas.csv        # Consumo de CPU/RAM/GPU nas épocas 15 e 50
├── tabela_comparativa_modelos.csv        # Tabela final: parâmetros, tamanho e acurácia (rodada de 50 épocas)
├── sumario_modelo_baseline.txt           # Arquitetura (model.summary()) do CNN Baseline
├── sumario_modelo_mobilenet.txt          # Arquitetura (model.summary()) da MobileNetV2
├── dataset_info.txt                      # Metadados do dataset PlantVillage (tfds.core.DatasetInfo)
├── labels.txt                            # As 9 classes usadas (batata, pimentão, milho)
├── artigo_sbc.tex                        # Artigo em LaTeX (formato SBC)
├── sbc-template.bib                      # Referências bibliográficas (BibTeX)
├── figuras/
│   ├── curvas_comparacao.png             # Curvas de acurácia/perda por época (rodada de 50 épocas)
│   ├── matriz_confusao.png               # Matriz de confusão (MobileNetV2, 50 épocas)
│   └── exemplos_erros.png                # Exemplos de imagens classificadas incorretamente
└── requirements.txt
```

> **Nota:** este pacote não inclui `sbc-template.sty` — baixe o template oficial no site da SBC
> e coloque na raiz do repositório para compilar o `.tex`.

## Como executar

1. Abra `classificacao_doencas_plantas.ipynb` no Google Colab (ou localmente com Jupyter).
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Execute o notebook de ponta a ponta. A célula de treino já inclui o monitoramento de
   CPU/RAM/GPU (classe `ResourceMonitor`).

> **Observação sobre GPU:** se o ambiente não tiver GPU disponível, as colunas de GPU ficam
> vazias nos CSVs gerados. Isso é esperado e está documentado no artigo como limitação do
> ambiente de teste.

## Dataset

PlantVillage, carregado via TensorFlow Datasets (`tfds.load('plant_village')`), filtrado para
9 classes de batata, pimentão e milho (6.773 imagens de treino, 1.705 de teste). Detalhes
completos em `dataset_info.txt`.

## Resultados completos

Ver Seção 5 (Resultados) e Seção 6 (Discussão) do artigo (`artigo_sbc.tex`) para a comparação
completa entre as duas rodadas de treinamento, análise de erros e discussão de limitações.

## Licença

A definir pelo autor.
