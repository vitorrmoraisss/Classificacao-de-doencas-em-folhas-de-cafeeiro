CLASSIFICAÇÃO DE DOENÇAS EM FOLHAS DE CAFEEIRO
PROCESSAMENTO DIGITAL DE IMAGENS – SEGMENTAÇÃO, FILTRAGEM E CNN

Este projeto foi desenvolvido para a disciplina de Processamento Digital de Imagens e tem como objetivo aplicar técnicas de segmentação de objetos em conjunto com filtragem para melhorar a qualidade de imagens e realizar a classificação automática de doenças em folhas de cafeeiro utilizando uma Rede Neural Convolucional (CNN).

As doenças analisadas são:

Bicho-mineiro (Miner)

Ferrugem (Rust)

Phoma

O problema é tratado como classificação multirrótulo, pois uma mesma folha pode apresentar mais de uma doença simultaneamente.

ESTRUTURA DO PROJETO

projeto
|-- images
| |-- train
| |-- test
|-- masks
| |-- train
| |-- test
|-- train_classes.csv
|-- test_classes.csv
|-- notebook.ipynb
|-- artigo.pdf
|-- loss_curve.png
|-- README.txt

Descrição:

images: imagens das folhas no formato .jpg

masks: máscaras de segmentação no formato .png

arquivos CSV: rótulos das doenças

notebook.ipynb: código completo do projeto

artigo.tex: artigo científico em LaTeX

METODOLOGIA

O método implementado segue as seguintes etapas:

Aquisição e Pré-processamento

Leitura das imagens utilizando OpenCV

Conversão do espaço de cores BGR para RGB

Redimensionamento para 256x256 pixels

Normalização dos valores dos pixels

Segmentação

Segmentação da região da folha utilizando máscaras RGB

Extração da região de interesse (ROI)

Filtragem

Aplicação de filtro Gaussiano para redução de ruído

Operação de morfologia matemática (abertura)

Classificação

Rede Neural Convolucional (CNN) implementada em PyTorch

Saída multirrótulo com função de ativação sigmoide

Função de perda Binary Cross-Entropy Loss (BCELoss)

Avaliação

Métricas de precisão, recall e F1-score

Geração da curva de perda do treinamento

REQUISITOS

Python versão 3.10

Bibliotecas:
torch
torchvision
opencv-python
numpy
pandas
matplotlib
scikit-learn

OBSERVAÇÃO IMPORTANTE SOBRE O AMBIENTE PYTHON

Durante o desenvolvimento do projeto foi identificada uma incompatibilidade entre o PyTorch e o Python 3.12 no sistema operacional Windows, que gera o seguinte erro:

OSError: [WinError 1114] Error loading c10.dll

Para resolver esse problema, foi necessário criar um ambiente virtual utilizando Python 3.10, versão totalmente compatível com o PyTorch.

CONFIGURAÇÃO DO AMBIENTE NO VSCODE

Criar o ambiente virtual com Python 3.10:

py -3.10 -m venv venv
venv\Scripts\activate

Instalar as dependências:

pip install --upgrade pip
pip install torch torchvision torchaudio
pip install opencv-python numpy pandas matplotlib scikit-learn

Selecionar o interpretador correto no VSCode:

Pressionar Ctrl + Shift + P

Selecionar "Python: Select Interpreter"

Escolher: venv\Scripts\python.exe

Esse passo é essencial para evitar o uso do Python 3.12.

EXECUÇÃO

Abrir o arquivo notebook.ipynb

Executar as células em ordem

O modelo será treinado, avaliado e a curva de perda será exibida

