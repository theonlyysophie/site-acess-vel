# site-acessível
## ♿ Projeto de Acessibilidade Web

Este projeto implementa recursos de acessibilidade como:

- Aumento e diminuição de fontes
- Leitura de texto em voz alta
- Modo de alto contraste
- Navegação por teclado
- Atalhos de teclado (ex: Alt + L para leitura em voz)

### 💻 Código HTML Completo:


  <!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Site com Acessibilidade Completa</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      font-size: 16px;
      line-height: 1.6;
      background-color: white;
      color: black;
      padding: 20px;
      transition: background-color 0.3s, color 0.3s;
    }

    /* Estilos gerais */
    .painel-acessibilidade {
      position: fixed;
      top: 20px;
      right: 20px;
      background: #f0f0f0;
      padding: 10px;
      border: 1px solid #ccc;
      z-index: 1000;
    }

    .painel-acessibilidade button {
      display: block;
      margin: 5px 0;
      padding: 8px 12px;
      font-size: 14px;
      cursor: pointer;
    }

    /* Alto contraste */
    .alto-contraste {
      background-color: #000 !important;
      color: #fff !important;
    }

    .alto-contraste .painel-acessibilidade {
      background-color: #222;
      border-color: #fff;
    }

    .alto-contraste .painel-acessibilidade button {
      background-color: #fff;
      color: #000;
      border: 1px solid #fff;
    }

    /* Foco visível */
    button:focus,
    a:focus {
      outline: 3px solid #00f;
      outline-offset: 2px;
    }

    main {
      margin-top: 120px;
      max-width: 700px;
    }
  </style>
</head>
<body>

  <!-- PAINEL DE ACESSIBILIDADE -->
  <div class="painel-acessibilidade" aria-label="Painel de acessibilidade">
    <strong>🔧 Acessibilidade</strong>
    <button onclick="alterarFonte(1)" accesskey="+">Aumentar Fonte (Alt + +)</button>
    <button onclick="alterarFonte(-1)" accesskey="-">Diminuir Fonte (Alt + -)</button>
    <button onclick="resetarFonte()" accesskey="0">Resetar Fonte (Alt + 0)</button>
    <button onclick="lerTexto()" accesskey="l">Ler Texto (Alt + L)</button>
    <button onclick="alternarContraste()" accesskey="c">Alto Contraste (Alt + C)</button>
    <a href="#conteudo" accesskey="1">Ir para o conteúdo (Alt + 1)</a>
  </div>

  <!-- CONTEÚDO PRINCIPAL -->
  <main id="conteudo" tabindex="0">
    <h1>Bem-vindo ao site com acessibilidade</h1>
    <p>
      Este site oferece funcionalidades de acessibilidade para melhorar a experiência de usuários com diferentes necessidades,
      como leitura em voz alta, ajustes de fonte, modo de alto contraste e atalhos de teclado.
    </p>
    <p>
      Use o teclado para navegar entre os elementos interativos com a tecla "Tab" e ative-os com "Enter" ou "Espaço".
    </p>
  </main>

  <!-- JAVASCRIPT -->
  <script>
    // ============ TAMANHO DA FONTE ============
    let tamanhoFonte = 16;

    function alterarFonte(valor) {
      tamanhoFonte += valor;
      if (tamanhoFonte < 12) tamanhoFonte = 12;
      if (tamanhoFonte > 24) tamanhoFonte = 24;
      document.body.style.fontSize = tamanhoFonte + "px";
    }

    function resetarFonte() {
      tamanhoFonte = 16;
      document.body.style.fontSize = tamanhoFonte + "px";
    }

    // ============ LEITURA EM VOZ ALTA ============
    function lerTexto() {
      const texto = document.getElementById("conteudo").innerText;

      const fala = new SpeechSynthesisUtterance();
      fala.text = texto;
      fala.lang = "pt-BR";
      fala.rate = 1;
      fala.pitch = 1;

      window.speechSynthesis.cancel(); // Cancela qualquer leitura anterior
      window.speechSynthesis.speak(fala);
    }

    // ============ ALTO CONTRASTE ============
    function alternarContraste() {
      document.body.classList.toggle("alto-contraste");
    }

    // ============ ATALHOS DE TECLADO AVANÇADOS ============
    document.addEventListener("keydown", function(event) {
      if (event.altKey) {
        switch (event.key) {
          case "+":
            alterarFonte(1);
            break;
          case "-":
            alterarFonte(-1);
            break;
          case "0":
            resetarFonte();
            break;
          case "l":
            lerTexto();
            break;
          case "c":
            alternarContraste();
            break;
          case "1":
            document.getElementById("conteudo").focus();
            break;
        }
      }
    });
  </script>
</body>
</html>
