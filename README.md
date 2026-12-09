# Classificador de Gatos e Cachorros com Redes Neurais

Projeto de Aprendizagem de Máquina - Uninassau. Autor(es): [Lucas Rocha De Farias e Alexandra Rayaany]

## Descrição
Rede neural convolucional (CNN) que classifica uma foto como gato ou cachorro.
Foram comparados três modelos, do mais simples ao uso de transfer learning.

## Dados
Dataset `microsoft/cats_vs_dogs` (Hugging Face). Foram usadas 6.000 imagens
aleatórias (seed 42), redimensionadas para 160x160:
70% treino (4.200), 15% validação (900) e 15% teste (900).

## Modelos e resultados (conjunto de teste)
| Modelo | Descrição | Acurácia |
|---|---|---|
| 1 | CNN simples | 63,78% |
| 2 | CNN + data augmentation + Dropout + EarlyStopping | 71,67% |
| 3 | MobileNetV2 pré-treinada (transfer learning) | 97,89% |

- Modelo 1: sofreu overfitting (decorou o treino e não generalizou).
- Modelo 2: reduziu o overfitting, mas ficou limitado pela pouca quantidade de dados.
- Modelo 3: reaproveita o que a rede aprendeu no ImageNet; precision, recall e f1 de 0,98 nas duas classes.

## Como executar
Ambiente (Anaconda):
    conda create -n redes python=3.11
    conda activate redes
    pip install -r requirements.txt
    jupyter notebook

1. Demonstração (rápido, sem treinar): abrir `demo.ipynb` e executar. Para testar outras fotos, colocar em `exemplos/` e chamar `prever("exemplos/foto.jpg")`.
2. Treino completo: abrir `projeto_gatos_cachorros.ipynb`. Requer internet (download de cerca de 700 MB do dataset) e leva de 40 a 60 minutos em CPU.

## Limitações
O modelo só conhece duas respostas. Uma foto de outro animal será classificada como gato ou cachorro mesmo assim.

## Arquivos
- `projeto_gatos_cachorros.ipynb`: treino e avaliação dos 3 modelos
- `demo.ipynb`: demonstração com o modelo salvo
- `modelo_gatos_cachorros.keras`: Modelo 3 treinado
- `exemplos/`: fotos de teste
- `requirements.txt`: dependências
