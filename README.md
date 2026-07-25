# 🚀 Transfer Learning em Deep Learning com Python

Projeto prático desenvolvido para o desafio de **Transfer Learning** da plataforma **Digital Innovation One (DIO)**. O objetivo principal é aplicar técnicas de aprendizado por transferência utilizando uma rede neural pré-treinada para classificação de imagens no ambiente Google Colab.

---

## 📌 Visão Geral do Projeto

O **Transfer Learning** (Aprendizado por Transferência) consiste em reaproveitar o conhecimento adquirido por um modelo em uma tarefa genérica (treinado em um grande volume de dados, como o *ImageNet*) para resolver um problema específico com um conjunto de dados menor e em menos tempo de treinamento.

Neste repositório, implementei o pipeline completo de pré-processamento, carregamento da arquitetura base pré-treinada, ajuste de camadas (*fine-tuning*) e avaliação dos resultados.

---

## 📊 Dataset Utilizado

Conforme permitido nas orientações da atividade, a base tradicional foi substituída por um **dataset alternativo** para explorar novos cenários de classificação:

* **Nome da Base de Dados:** Flower Photos
* **Classes:** 5 classes (`tulips`, `daisy`, `dandelion`, `roses`, `sunflowers`)
* **Origem dos Dados:** Repositório oficial do TensorFlow (`storage.googleapis.com`)
* **Descrição:** O dataset é composto por 3.670 imagens cobrindo o cenário de classificação multiclasse. Os dados foram organizados e divididos na seguinte proporção: 70% para treino, 15% para validação e 15% para teste.

---

## 🛠️ Tecnologias e Ferramentas

* **Linguagem:** Python
* **Ambiente de Desenvolvimento:** Google Colab (com aceleração por GPU)
* **Frameworks de Deep Learning:** TensorFlow / Keras
* **Processamento de Imagens e Dados:** NumPy, Matplotlib, PIL
* **Arquitetura Base:** VGG16 (vencedora do desafio ImageNet em 2014)

---

## 🧠 Arquitetura do Modelo & Workflow

1. **Carregamento e Pré-processamento:** Redimensionamento das imagens para o formato esperado pela rede (224x224 RGB) e normalização dos pixels (escala de 0 a 1 em formato `float32`). As labels foram convertidas para vetores *one-hot*.
2. **Importação do Modelo Pré-treinado:** Carregamento da arquitetura VGG16 com pesos do *ImageNet*, omitindo as camadas de classificação do topo originais que cobriam 1000 classes.
3. **Congelamento das Camadas Base:** Fixação dos pesos da rede pré-treinada para preservar o aprendizado das *features* genéricas (como detectores de bordas e formas).
4. **Adição do Topo Personalizado:** Substituição por uma nova camada de classificação específica para as nossas 5 classes de flores.
5. **Treinamento:** Utilização dos dados de validação durante o treino para determinar o gradiente sem sofrer de *overfitting*. Os dados de teste foram reservados apenas para a avaliação final.

---

## 📈 Resultados e Métricas

Conforme projetado no início do experimento, utilizando o modelo VGG16 como extrator de características fixo em nosso dataset de aproximadamente 3.600 amostras, a arquitetura é capaz de atingir um desempenho notável.

| Métrica | Resultado Esperado |
| :--- | :--- |
| **Acurácia (Accuracy)** | ~ 80.0% |

*(Opcional: Adicione um gráfico de Curva de Aprendizado salvando uma imagem na pasta `/images` do seu repositório)*

---

## 📁 Estrutura do Repositório

```text
├── images/                  # Capturas de tela e gráficos de desempenho
│   └── training_plot.png
├── transfer_learning.ipynb  # Notebook principal com o código e execução
└── README.md                # Documentação do projeto
