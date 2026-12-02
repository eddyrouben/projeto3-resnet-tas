# Projeto 3 — Alinhamento topológico na classificação de raças de cães

Este projeto investiga como o ajuste fino muda quais fotos uma ResNet-18 considera parecidas. Usamos 12 raças de cães do [Oxford-IIIT Pet](https://huggingface.co/datasets/timm/oxford-iiit-pet) e comparamos o checkpoint [microsoft/resnet-18](https://huggingface.co/microsoft/resnet-18), pré-treinado em ImageNet-1k, com uma cópia em que ajustamos o último estágio e treinamos um classificador para as 12 raças.

## Método

Passamos as mesmas 1.199 fotos de teste pelas duas versões e extraímos os vetores antes da camada de classificação. Para cada foto, buscamos os vizinhos mais próximos pela distância cosseno e usamos o índice de Jaccard para medir a sobreposição entre as duas listas. Repetimos a comparação para diferentes tamanhos de vizinhança e aplicamos a normalização do [Topological Alignment Spectrum (TAS)](https://arxiv.org/pdf/2411.08687), que leva em conta a sobreposição esperada ao acaso.

## Resultados

Com cinco vizinhos por foto, o Jaccard médio foi **0,384** e o TAS foi **0,383**. A proporção de vizinhos da mesma raça subiu de **91,4% para 92,5%** após o ajuste fino. A versão ajustada alcançou **92,3% de F1 macro** no teste. Os resultados correspondem a uma execução com uma única semente.

[Notebook](projeto3.ipynb) · [Relatório](Relatorio_Projeto3.pdf) · [Curva TAS](resultados/tas.png) · [Comparação visual dos vizinhos](resultados/vizinhos.png)
