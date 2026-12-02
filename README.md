# Projeto 3 — Alinhamento topológico na classificação de raças de cães

O notebook compara os vizinhos das mesmas imagens antes e depois do ajuste fino de uma ResNet-18 para 12 raças do Oxford-IIIT Pet.

Abra `projeto3.ipynb` no Colab, selecione uma GPU, descomente a célula de instalação se necessário e execute as células em ordem. Para rodar localmente em um ambiente Python com PyTorch instalado, instale as demais dependências e abra o notebook.

```sh
python -m pip install "datasets>=3,<5" "transformers>=4.51,<6" safetensors pillow scikit-learn matplotlib pandas jupyter
jupyter notebook projeto3.ipynb
```

As tabelas, as três figuras e o resumo das métricas são gravados em `resultados/`. A primeira execução baixa os dados e o checkpoint do Hugging Face. O notebook também funciona em CPU.

## Estrutura do vídeo de cinco minutos

| Tempo | Conteúdo |
| --- | --- |
| 0:00–0:45 | Apresentem a pergunta e as 12 raças. Expliquem o que cada versão da ResNet aprendeu. |
| 0:45–1:40 | Mostrem a divisão dos dados, o ajuste do último estágio e de onde saem os vetores de cada foto. |
| 1:40–2:40 | Usem a foto 32 do caderno para explicar o Jaccard de 3/7. Expliquem como variar o número de vizinhos dá origem à curva TAS. |
| 2:40–4:15 | Mostrem a curva TAS, a fração de vizinhos da mesma raça e o exemplo visual de cinco vizinhos. Relacionem as três figuras aos valores de `resumo.json`. |
| 4:15–5:00 | Apresentem o F1 macro e a conclusão. Indiquem que o experimento usa uma semente e um ajuste fino parcial. |
