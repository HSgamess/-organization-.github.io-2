<!DOCTYPE html>
<html>
<head>
  <title>Como os QR Codes funcionam na televisão?</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: #f2f2f2;
      padding: 20px;
    }

    .tv {
      background: #222;
      padding: 20px;
      border-radius: 15px;
      display: inline-block;
    }

    .screen {
      background: white;
      padding: 15px;
      border-radius: 8px;
    }

    .qr {
      display: grid;
      grid-template-columns: repeat(7, 15px);
      gap: 2px;
      justify-content: center;
    }

    .pixel {
      width: 15px;
      height: 15px;
      background: white;
    }

    .black {
      background: black;
    }

    .info {
      background: white;
      padding: 15px;
      border-radius: 10px;
      margin: 20px auto;
      max-width: 400px;
    }

    button {
      padding: 10px 20px;
      background: #2878d0;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
  </style>
</head>

<body>

  <h1>Por que os QR Codes funcionam na televisão?</h1>

  <p>Observe como um QR Code pode ser reconhecido pela câmera!</p>

  <div class="tv">
    <div class="screen">
      <div class="qr" id="qr"></div>
    </div>
  </div>

  <div class="info">
    <h2 id="titulo">Como funciona?</h2>
    <p id="explicacao">
      O QR Code possui padrões de quadrados que ajudam a câmera
      a identificar sua posição e orientação.
    </p>
  </div>

  <button onclick="mostrarExplicacao()">
    Descobrir como funciona
  </button>

  <script>
    const qr = document.getElementById("qr");

    const desenho = [
      1,1,1,0,1,1,1,
      1,0,1,0,1,0,1,
      1,1,1,0,1,1,1,
      0,0,0,1,0,0,0,
      1,0,1,1,1,0,1,
      0,1,0,1,0,1,0,
      1,1,0,0,1,1,1
    ];

    desenho.forEach(valor => {
      const pixel = document.createElement("div");
      pixel.className = valor ? "pixel black" : "pixel";
      qr.appendChild(pixel);
    });

    const explicacoes = [
      {
        titulo: "1. Identificação",
        texto: "Os quadrados maiores nos cantos ajudam a câmera a localizar o QR Code e reconhecer sua orientação."
      },
      {
        titulo: "2. Leitura dos dados",
        texto: "Os pequenos quadrados pretos e brancos representam informações que podem ser interpretadas pela câmera."
      },
      {
        titulo: "3. Correção de erros",
        texto: "O QR Code possui um sistema de correção de erros, que permite recuperar informações mesmo quando parte do código está prejudicada."
      },
      {
        titulo: "4. Funcionamento na televisão",
        texto: "Mesmo aparecendo em um vídeo, a câmera consegue capturar os padrões do QR Code. Se a imagem tiver tamanho, nitidez e contraste suficientes, ele poderá ser lido."
      }
    ];

    let etapa = 0;

    function mostrarExplicacao() {
      document.getElementById("titulo").textContent =
        explicacoes[etapa].titulo;

      document.getElementById("explicacao").textContent =
        explicacoes[etapa].texto;

      etapa = (etapa + 1) % explicacoes.length;
    }
  </script>

</body>
</html>
