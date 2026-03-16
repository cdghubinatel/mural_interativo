# 📸 Mural de Fotos Interativo com IA
Este projeto é uma cabine fotográfica virtual que utiliza a webcam para criar uma experiência interativa. A aplicação detecta pessoas em tempo real, inicia uma contagem regressiva para tirar uma foto, remove o fundo da imagem e aplica efeitos de Realidade Aumentada (AR), como óculos e camisetas virtuais, usando análise de pose.

A foto final, com os efeitos aplicados, é adicionada a um mural de fotos digital que cresce dinamicamente a cada nova captura.

## 🚀 Funcionalidades
- Captura via Webcam em Tempo Real: Utiliza a webcam para criar uma experiência ao vivo e interativa.

- Detecção Automática e Contagem Regressiva: O sistema detecta automaticamente a presença de uma pessoa e inicia uma contagem regressiva para a foto, tornando a operação "hands-free".

- Remoção de Fundo com IA: Emprega um modelo YOLO de segmentação para recortar a pessoa do fundo com alta precisão, gerando uma imagem com transparência.

- Efeitos Virtuais com Análise de Pose: Um segundo modelo YOLO analisa os pontos-chave do corpo (pose) para aplicar acessórios virtuais (óculos, camisas) de forma inteligente, ajustando-os ao tamanho e à posição da pessoa.

- Mural de Fotos Dinâmico: Cada foto capturada é adicionada a um mural digital, que se expande automaticamente para acomodar novas imagens, criando uma colagem única de todos os momentos.

- Processamento Concorrente: A arquitetura multithread garante que a interface (pré-visualização da webcam) permaneça fluida e responsiva, mesmo durante o processamento pesado dos modelos de IA.

## 🛠️ Tecnologias Utilizadas
- Python 3

- OpenCV – Captura de webcam e manipulação de imagens

- Ultralytics YOLO – Modelos de IA para segmentação e estimativa de pose

- NumPy – Manipulação eficiente de matrizes de imagem

## 📦 Pré-requisitos
- Python 3.8+

- Uma webcam conectada ao computador.

- virtualenv (altamente recomendado).

## 🔧 Como Usar
### 1. Clone o Repositório
```console

git clone https://github.com/generoso28/CDG-Hub
cd "Projeto 001/Mural de fotos/Segmentação"
```

### 2. Crie e Ative um Ambiente Virtual


#### Windows
```console
python -m venv venv
venv\Scripts\activate
```

#### macOS/Linux
```console
python3 -m venv venv
source venv/bin/activate
```

### 3. Crie a Estrutura de Pastas e Adicione os Acessórios
O script precisa de imagens .png com fundo transparente para os acessórios. Crie as seguintes pastas e adicione seus arquivos a elas:

```bash

📦 <PASTA_DO_PROJETO>
 ┣ 📂 assets/
 ┃ ┣ 📂 glasses/
 ┃ ┃ ┗ 📜 oculos_exemplo.png
 ┃ ┗ 📂 shirts/
 ┃ ┃ ┗ 📜 camisa_exemplo.png
 ...
```

### 4. Instale as Dependências
Crie um arquivo requirements.txt com o seguinte conteúdo:

```plaintext
ultralytics
opencv-python
numpy
```
Em seguida, instale as dependências:
```console
pip install -r requirements.txt
```
### 5. Baixe os Modelos YOLO
O script utiliza dois modelos: yolo11x-seg.pt para segmentação e yolo11x-pose.pt para estimativa de pose. Os modelos serão baixados automaticamente no primeiro uso. Se preferir usar outros, edite estas linhas no script:

```Python

segmentation_model = YOLO('yolo11x-seg.pt')
pose_model = YOLO('yolo11x-pose.pt')
```
### 6. Execute a Aplicação
```console
python seu_script.py
```
Duas janelas serão abertas: a "Pré-visualização da Webcam" e o "Mural de Fotos".

Posicione-se em frente à câmera. A detecção de uma pessoa iniciará a contagem regressiva.

Após a foto, a imagem processada será adicionada ao mural.

Para fechar a aplicação, pressione 'q' com a janela do mural selecionada.

### 🖼️ Resultado Final
O resultado é um mural de fotos interativo que é construído em tempo real, com cada imagem processada contendo efeitos de AR.

### ⚙️ Customização
Você pode ajustar as seguintes constantes no início do script:

```plaintext
CONFIDENCE_THRESHOLD: A confiança mínima (de 0 a 1) para a detecção de pessoas e pontos de pose.
```

Você pode adicionar mais imagens .png às pastas assets/glasses e assets/shirts para que o programa as escolha aleatoriamente.

### 📂 Estrutura do Projeto
```Bash

📦 <PASTA_DO_PROJETO>
 ┣ 📂 assets/
 ┃ ┣ 📂 glasses/      # Contém os arquivos .png dos óculos
 ┃ ┗ 📂 shirts/       # Contém os arquivos .png das camisas
 ┣ 📂 results/         # Saídas processadas (fotos e mural final)
 ┣ 📜 seu_script.py    # O script principal da aplicação
 ┣ 📜 requirements.txt
 ┗ 📜 README.md
```
### 📜 Licença
Este projeto é distribuído sob a licença MIT. Sinta-se à vontade para usar e modificar conforme necessário.

✨ Feito com Python, OpenCV e a magia de YOLO.
