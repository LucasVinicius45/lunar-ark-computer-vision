# Lunar Ark - Classificação Visual de Cápsulas

## 📌 Sobre o projeto

Este projeto faz parte da Global Solution 2026 e está conectado à proposta **Project Genesis: Lunar Ark**, uma solução voltada à preservação da biodiversidade terrestre por meio de uma infraestrutura lunar avançada.

A ideia central do Lunar Ark é armazenar sementes e material genético em cápsulas herméticas na Lua, protegendo culturas essenciais contra desastres climáticos, perda de biodiversidade e falhas em bancos terrestres.

Dentro da disciplina **Applied Computer Vision**, foi desenvolvida uma solução de visão computacional capaz de classificar visualmente o estado das cápsulas de sementes da Lunar Ark.

O sistema utiliza redes neurais convolucionais, treinadas do zero, para classificar imagens em três níveis:

- Saudável
- Atenção
- Crítica

---

## 🎯 Objetivo

O objetivo do projeto é criar uma solução de classificação de imagens capaz de auxiliar no monitoramento visual das cápsulas lunares.

A proposta simula um cenário em que câmeras ou sensores visuais instalados na estrutura lunar capturam imagens das cápsulas. Essas imagens são analisadas por um modelo de visão computacional, que identifica se a cápsula está em bom estado ou se apresenta sinais de deterioração.

---

## 🧠 Problema de visão computacional

O problema resolvido é uma tarefa de **classificação de imagens multiclasse**.

A entrada do modelo é uma imagem de uma cápsula lunar.  
A saída é uma das seguintes classes:

| Classe | Descrição |
|---|---|
| `saudavel` | Cápsula em bom estado visual, sem sinais de dano |
| `atencao` | Cápsula com pequenas manchas ou sinais leves de alteração |
| `critica` | Cápsula com rachaduras, manchas fortes ou dano visual grave |

---

## 🌕 Conexão com a Indústria Espacial

O projeto se conecta ao contexto da Indústria Espacial por simular uma aplicação de monitoramento visual em uma infraestrutura lunar.

Em uma estação lunar real, a inspeção contínua de cápsulas biológicas seria essencial para garantir a preservação de sementes e material genético. O uso de visão computacional permitiria automatizar esse processo, reduzindo falhas humanas e acelerando a identificação de riscos.

Essa solução também se conecta diretamente ao conceito do **Project Genesis: Lunar Ark**, que propõe o uso de inteligência artificial, sensores, automação e infraestrutura lunar para preservar a biodiversidade terrestre.

---

## 🗂️ Dataset utilizado

Foi criado um dataset sintético pela equipe, utilizando imagens simuladas de cápsulas lunares.

As imagens foram geradas artificialmente por código, representando três condições visuais:

- Cápsulas saudáveis: aparência limpa e preservada;
- Cápsulas em atenção: pequenas manchas e alterações visuais;
- Cápsulas críticas: rachaduras, manchas escuras e sinais graves de dano.

### Divisão do dataset

| Conjunto | Imagens por classe | Total |
|---|---:|---:|
| Treino | 240 | 720 |
| Validação | 60 | 180 |
| Teste | 60 | 180 |
| **Total** | **360 por classe** | **1080 imagens** |

O dataset foi balanceado, contendo a mesma quantidade de imagens para cada classe.

---

## 🧪 Classes do dataset

### Saudável

Representa uma cápsula em boas condições visuais, sem rachaduras, manchas fortes ou sinais de deterioração.

### Atenção

Representa uma cápsula com pequenos sinais de alteração visual, como manchas leves ou indícios iniciais de problema.

### Crítica

Representa uma cápsula com sinais graves de dano, como rachaduras, manchas escuras e deterioração visual evidente.

---

## 🛠️ Tecnologias utilizadas

- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- OpenCV
- Pillow
- Matplotlib
- Scikit-learn
- Pandas
- Seaborn
- Gradio

---

## 🧼 Pré-processamento

As imagens foram padronizadas no tamanho **128x128 pixels**.

Durante o treinamento, os pixels foram normalizados para o intervalo entre 0 e 1 por meio da camada `Rescaling(1./255)`.

No Modelo 2, também foi utilizada técnica de **data augmentation**, com pequenas alterações nas imagens para melhorar a capacidade de generalização do modelo.

As técnicas aplicadas no Modelo 2 foram:

- Espelhamento horizontal;
- Pequena rotação;
- Pequeno zoom.

---

## 🧩 Arquiteturas desenvolvidas

Foram criadas e treinadas duas CNNs do zero, sem uso de modelos pré-treinados.

---

## Modelo 1 — CNN simples

O primeiro modelo foi desenvolvido como uma arquitetura base.

Principais camadas utilizadas:

- Rescaling;
- Conv2D com 32 filtros;
- MaxPooling2D;
- Conv2D com 64 filtros;
- MaxPooling2D;
- Flatten;
- Dense com 64 neurônios;
- Dense final com Softmax.

Esse modelo teve como objetivo servir como referência inicial para comparação.

### Resumo técnico do Modelo 1

- Entrada: imagem 128x128 RGB;
- Camadas convolucionais: 2;
- Regularização: não aplicada;
- Camada final: Softmax com 3 classes.

---

## Modelo 2 — CNN melhorada

O segundo modelo foi desenvolvido com uma arquitetura mais robusta.

Principais características:

- Data augmentation;
- Mais camadas convolucionais;
- Dropout;
- Camada densa maior;
- Softmax para classificação final.

O objetivo do Modelo 2 foi melhorar a capacidade de generalização e reduzir riscos de overfitting.

### Resumo técnico do Modelo 2

- Entrada: imagem 128x128 RGB;
- Camadas convolucionais: 3;
- Regularização: Dropout;
- Aumento de dados: RandomFlip, RandomRotation e RandomZoom;
- Camada final: Softmax com 3 classes.

---

## 📊 Resultados

### Acurácia dos modelos

| Modelo | Descrição | Acurácia no teste | Loss no teste |
|---|---|---:|---:|
| CNN Modelo 1 | CNN simples com duas camadas convolucionais | 1.0000 | 0.0000 |
| CNN Modelo 2 | CNN melhorada com data augmentation e dropout | 1.0000 | 0.0000 |

Os dois modelos alcançaram 100% de acurácia no conjunto de teste. Esse resultado é explicado pelo fato de o dataset ser sintético, balanceado e possuir classes visualmente bem definidas.

Mesmo com desempenho equivalente, o Modelo 2 foi escolhido como melhor modelo por possuir uma arquitetura mais robusta, com técnicas de regularização e aumento de dados.

---

## 📈 Gráficos de treinamento

### Modelo 1 - Acurácia

![Modelo 1 Acurácia](images/modelo1_acuracia.png)

### Modelo 1 - Loss

![Modelo 1 Loss](images/modelo1_loss.png)

### Modelo 2 - Acurácia

![Modelo 2 Acurácia](images/modelo2_acuracia.png)

### Modelo 2 - Loss

![Modelo 2 Loss](images/modelo2_loss.png)

---

## 🧾 Matriz de confusão

A matriz de confusão foi utilizada para avaliar o desempenho do modelo no conjunto de teste.

![Matriz de Confusão](images/matriz_confusao_modelo2.png)

A matriz demonstrou que o modelo classificou corretamente as imagens das três classes no conjunto de teste.

---

## 🔍 Exemplos de predição

Abaixo estão exemplos de imagens do conjunto de teste classificadas pelo modelo.

![Exemplos de Predição](images/exemplos_predicao_modelo2.png)

---

## 🖥️ Demonstração funcional

Foi criada uma interface com **Gradio**, permitindo que o usuário envie uma imagem de cápsula lunar e receba a classificação do modelo.

A interface retorna:

- Classe prevista;
- Confiança da predição;
- Recomendação operacional.

Exemplo de resposta:

> Classe prevista: Crítica  
> Confiança: 99.99%  
>
> Recomendação:  
> Cápsula com sinais graves de dano. Acionar protocolo de alerta.

---

## ▶️ Como executar o projeto

### 1. Clonar o repositório

Execute o comando abaixo no terminal:

`git clone URL_DO_REPOSITORIO`

Depois acesse a pasta do projeto:

`cd lunar-ark-computer-vision`

### 2. Instalar dependências

Execute:

`pip install -r requirements.txt`

### 3. Executar o notebook

Abra o arquivo:

`notebook/treinamento_cnn_lunar_ark.ipynb`

O notebook contém:

- Criação do dataset;
- Visualização das imagens;
- Carregamento dos dados;
- Treinamento do Modelo 1;
- Treinamento do Modelo 2;
- Avaliação dos modelos;
- Geração dos gráficos;
- Matriz de confusão;
- Comparação dos modelos;
- Salvamento do melhor modelo;
- Demonstração funcional com Gradio.

---

## 📁 Estrutura do repositório

- `app/`: arquivos da aplicação de demonstração;
- `images/`: gráficos, matriz de confusão e exemplos de predição;
- `models/`: modelo treinado salvo;
- `notebook/`: notebook principal do treinamento;
- `README.md`: documentação do projeto;
- `requirements.txt`: dependências do projeto.

---

## 🎥 Vídeo demonstrativo

Link do vídeo:

**INSERIR LINK DO YOUTUBE OU GOOGLE DRIVE**

O vídeo apresenta:

- A proposta da solução;
- O dataset criado;
- O treinamento das CNNs;
- A comparação dos modelos;
- A matriz de confusão;
- A demonstração funcional no Gradio.

---

## 👥 Integrantes

- Lucas Vinicius — RM
- Irana Pereira — RM
- Mariana Melo — RM

---

## ✅ Conclusão

O projeto demonstrou a aplicação de visão computacional no contexto da Indústria Espacial, utilizando CNNs treinadas do zero para classificar o estado visual de cápsulas da Lunar Ark.

A solução desenvolvida permite simular o monitoramento automático de cápsulas armazenadas em uma infraestrutura lunar, apoiando a identificação rápida de riscos e contribuindo para a preservação segura de sementes e material genético.

Como melhoria futura, o sistema poderia ser integrado a imagens reais de sensores, câmeras embarcadas ou módulos robóticos, além de se conectar ao sistema de RPA para gerar alertas automáticos em caso de cápsulas classificadas como críticas.
