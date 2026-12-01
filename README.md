# Classificação de Texturas com Transformada Wavelet e Random Forest
 
## Equipe
 
- Gabriel Santos Afini da Silva (RA 2267284)
  
## Descrição da abordagem

Este trabalho avalia como **quatro wavelets** (`haar`, `db4`, `sym4` e `coif1`) se comportam na classificação de texturas ao comparar a entrada em **escala de cinza** com a representação **colorida (espaço de cor Lab)**, utilizando uma **abordagem clássica** (extração de características + Random Forest) em Python no Google Colab.
 
- **Dataset:** Describable Textures Dataset (DTD). Foram usadas 3 classes (`blotchy`, `cracked` e `studded`, subconjunto aleatório com semente fixa), com 120 imagens cada (360 no total). O dataset do Kaggle traz o DTD duplicado em duas pastas, por conta disso foi lido apenas uma cópia para evitar que a mesma imagem apareça no treino e no teste.
- **Extração de características:** Transformada Wavelet Discreta 2D (`pywt.wavedec2`), com 4 níveis de decomposição, sobre imagens redimensionadas para 256×256. De cada uma das 13 sub-bandas (aproximação + detalhes horizontal, vertical e diagonal de cada nível) são calculadas 6 estatísticas: média do valor absoluto, desvio padrão, energia, entropia, curtose e assimetria. Resultado: **78 características** por imagem em escala de cinza, ou **234** usando os canais L, a, b (Lab).
- **Wavelets comparadas:** haar, db4, sym4 e coif1, cada uma em escala de cinza e em Lab (8 configurações).
- **Classificador:** Random Forest (scikit-learn), com hiperparâmetros escolhidos por `RandomizedSearchCV` (15 combinações, validação cruzada de 3 folds, apenas no treino).
- **Divisão:** 80% treino / 20% teste, estratificada, com semente fixa (288 imagens de treino e 72 de teste).
- **Métricas:** acurácia, precisão, recall e F1-score (média macro), matriz de confusão e relatório de classificação por classe. As funções de matriz de confusão e relatório foram adaptadas do `metricas.py` das aulas (figura proporcional ao número de classes, matriz normalizada por linha e coluna de suporte removida do mapa de calor).
- **Bibliotecas:** OpenCV, NumPy, Pandas, PyWavelets, SciPy, scikit-learn, Matplotlib, Seaborn, KaggleHub, Joblib.

## Links
 
- **Repositório (código completo, sem o dataset, e vídeo de apresentação):** [Repositório](https://github.com/AzumaNoDoragon/ComputerVision)
- **Dataset utilizado:** https://www.kaggle.com/datasets/jmexpert/describable-textures-dataset-dtd
- **Vídeo de apresentação:** https://drive.google.com/drive/folders/1rF4bxi3GOYTesQ0rnBd0OBiHhRlelMW3?usp=sharing

## Acurácia obtida
 
Resultados no conjunto de teste (72 imagens). Precisão, recall e F1-score são médias macro.
 
| Configuração | Acurácia | Precisão | Recall | F1-score |
|---|---|---|---|---|
| coif1 – colorido (Lab) | **0,8333** | 0,8373 | 0,8333 | 0,8319 |
| coif1 – cinza | 0,8194 | 0,8235 | 0,8194 | 0,8172 |
| sym4 – colorido (Lab) | 0,8056 | 0,8059 | 0,8056 | 0,8055 |
| haar – colorido (Lab) | 0,7778 | 0,7766 | 0,7778 | 0,7763 |
| db4 – colorido (Lab) | 0,7778 | 0,7793 | 0,7778 | 0,7783 |
| haar – cinza | 0,7500 | 0,7490 | 0,7500 | 0,7468 |
| db4 – cinza | 0,7361 | 0,7371 | 0,7361 | 0,7327 |
| sym4 – cinza | 0,6944 | 0,6958 | 0,6944 | 0,6945 |
 
- **Melhor resultado:** coif1 em Lab, com **83,33%** de acurácia.
- **Configuração executada no notebook entregue** (`WAVELET = 'coif1'`, `COLORIDO = False`): acurácia **81,94%**; por classe (F1-score): `blotchy` 0,74, `cracked` 0,84, `studded` 0,87.
- Como o conjunto de teste tem 72 imagens, cada imagem vale cerca de 1,4 ponto percentual; as diferenças entre configurações próximas devem ser interpretadas como tendências. Mais detalhes na seção "Discussão" do notebook.

## Instruções de uso
 
1. Abrir `Trabalho_Prático_Processamento_de_Imagens.ipynb` no Google Colab.
2. Executar todas as células em ordem. O dataset é baixado automaticamente com `kagglehub` (não é necessário fazer upload).
3. Para testar outras configurações, alterar a seção "Configuração" do notebook: `WAVELET` (`'haar'`, `'db4'`, `'sym4'`, `'coif1'`), `COLORIDO` (`False` = cinza, `True` = Lab), `NIVEIS` e `N_CLASSES` (`None` usa as 47 classes do DTD).
