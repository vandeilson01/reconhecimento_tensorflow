# AULA - Detector de Objetos em Tempo Real com Inteligência Artificial

Projeto educacional desenvolvido para demonstrar a aplicação de **Visão Computacional** e **Machine Learning** diretamente no navegador utilizando **HTML5**, **JavaScript** e a biblioteca **TensorFlow.js**.

Este projeto acessa a câmera do dispositivo, analisa os quadros do vídeo em tempo real através de um modelo de IA pré-treinado (**COCO-SSD**) e exibe os objetos detectados com seus respectivos nomes e percentual de precisão.

---

## 📸 Demonstração do Funcionamento

Ao executar a aplicação e autorizar a câmera, o navegador cria uma sobreposição em tempo real:
1. A **Webcam** grava a cena.
2. O **TensorFlow.js** identifica os objetos no vídeo.
3. O **Canvas** desenha uma caixa delimitadora (*bounding box*) e escreve o nome da classe do objeto (ex: `person`, `cell phone`, `bottle`).

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Descrição / Função no Projeto |
| :--- | :--- |
| **HTML5** | Estrutura da página, elemento de vídeo `<video>` e tela de pintura `<canvas>`. |
| **CSS3** | Estilização da interface e sobreposição exata do Canvas por cima do Vídeo. |
| **JavaScript (ES6+)** | Lógica de acesso à mídia, manipulação do Canvas e chamadas de processamento assíncrono. |
| **TensorFlow.js** | Biblioteca do Google para executar modelos de Machine Learning no navegador. |
| **COCO-SSD** | Modelo de detecção capaz de reconhecer 80 classes de objetos do cotidiano. |

---

## 🧩 Como Funciona o Código (Explicação Detalhada)

### 1. Carregamento dos Scripts via CDN
No `<head>` do arquivo HTML, importamos duas bibliotecas essenciais sem a necessidade de instalar pacotes via `npm`:
```html
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs"></script>
<script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/coco-ssd"></script>
```
* **tfjs**: O "motor" básico do TensorFlow para JavaScript.
* **coco-ssd**: O modelo pré-treinado (*Common Objects in Context - Single Shot MultiBox Detector*).

---

### 2. A Estrutura Visual: Vídeo + Canvas
Para desenhar o nome do objeto por cima da imagem da câmera, utilizamos o elemento `<canvas>` **posicionado exatamente acima do `<video>`** com CSS relativo/absoluto:

```html
<div class="container">
  <video id="webcam" autoplay playsinline width="640" height="480"></video>
  <canvas id="canvas" width="640" height="480"></canvas>
</div>
```

---

### 3. Acesso à Câmera (`setupCamera`)
Utilizamos a API nativa do navegador chamada `navigator.mediaDevices.getUserMedia` para solicitar permissão e obter a transmissão da câmera:

```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  video: { width: 640, height: 480 },
  audio: false
});
video.srcObject = stream;
```

---

### 4. Carregamento do Modelo de IA
O carregamento da IA é uma operação **assíncrona** (pode levar alguns segundos dependendo da conexão de internet na primeira execução):

```javascript
model = await cocoSsd.load();
```

---

### 5. O Loop de Detecção Contínua (`detectObjects`)
Esta é a função principal do projeto. Ela é executada repetidamente a cada quadro gerado pela câmera:

1. **Predição dos Objetos:**
   ```javascript
   const predictions = await model.detect(video);
   ```
   A variável `predictions` retorna uma lista (*array*) de objetos com as seguintes informações:
   * `class`: O nome do objeto em inglês (ex: `"cup"`).
   * `score`: A certeza do modelo (ex: `0.92` = 92%).
   * `bbox`: As coordenadas `[x, y, largura, altura]` de onde o objeto está na tela.

2. **Limpeza do Canvas:**
   Antes de desenhar o novo quadro, limpamos a pintura anterior para não empilhar marcações antigas:
   ```javascript
   ctx.clearRect(0, 0, canvas.width, canvas.height);
   ```

3. **Desenho das Caixas e Nomes:**
   Para cada objeto na lista `predictions`, usamos métodos 2D do Canvas (`strokeRect`, `fillText`) para desenhar o retângulo e escrever a etiqueta contendo `Nome + Porcentagem`.

4. **Recursão do Frame:**
   Garante que o ciclo se repita continuamente para criar a sensação de tempo real suave:
   ```javascript
   requestAnimationFrame(detectObjects);
   ```

---

## 🚀 Como Executar o Projeto

1. Baixe ou clone este repositório.
2. Certifique-se de que o arquivo principal se chama `index.html`.
3. Abra o arquivo em qualquer navegador moderno (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari).
4. Permita o uso da **webcam** quando o navegador solicitar.

> ⚠️ **Nota de Segurança:** Alguns navegadores bloqueiam o acesso à câmera em arquivos locais soltos (`file:///...`). Se a câmera não abrir, utilize uma extensão como **Live Server** no VS Code para rodar o projeto através de um servidor local (`http://localhost:5500`).

---

## 🎓 Propostas de Desafios para os Alunos

Para fixação dos conceitos, aqui estão alguns exercícios que podem ser aplicados em sala de aula:

1. **Tradução dos Rótulos:** Criar um objeto/dicionário em JavaScript para traduzir os nomes dos objetos de inglês para português (ex: alterar `"person"` para `"Pessoa"`).
2. **Filtro por Confiança:** Alterar a lógica para desenhar na tela apenas se a precisão (`score`) for superior a 70% ($0.70$).
3. **Mudar Cor por Categoria:** Mudar a cor do retângulo no Canvas dependendo da classe detectada (ex: Verde para pessoas, Azul para eletrônicos).
4. **Contador de Objetos:** Exibir na tela um texto fixo indicando quantos objetos estão presentes no quadro em determinado momento.

---

## 📜 Licença

Este projeto é de uso livre para fins educacionais e acadêmicos.
