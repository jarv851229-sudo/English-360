<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Diccionario Dinámico Inglés-Español</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(135deg, #f0f8ff, #d6f5d6);
      color: #333;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }
    header {
      background-color: #4CAF50;
      color: white;
      text-align: center;
      padding: 1rem;
      font-size: 1.5rem;
    }
    main {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 1rem;
    }
    .translator-box {
      background: white;
      padding: 1.5rem;
      border-radius: 15px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);
      max-width: 600px;
      width: 100%;
    }
    .translator-box select, 
    .translator-box textarea, 
    .translator-box button {
      width: 100%;
      padding: 0.8rem;
      margin: 0.5rem 0;
      border: 1px solid #ccc;
      border-radius: 8px;
      font-size: 1rem;
    }
    .translator-box button {
      background-color: #4CAF50;
      color: white;
      font-weight: bold;
      cursor: pointer;
      transition: 0.3s;
    }
    .translator-box button:hover {
      background-color: #45a049;
    }
    .result-box {
      margin-top: 1rem;
      padding: 1rem;
      background: #f9f9f9;
      border-left: 5px solid #4CAF50;
      border-radius: 10px;
      font-size: 1.1rem;
    }
    footer {
      text-align: center;
      padding: 1rem;
      font-size: 0.9rem;
      background: #eee;
      margin-top: auto;
    }
    @media (max-width: 600px) {
      header { font-size: 1.2rem; }
      .translator-box { padding: 1rem; }
    }
  </style>
</head>
<body>
  <header>
    🌍 Diccionario y Traductor Inglés-Español
  </header>

  <main>
    <div class="translator-box">
      <label for="sourceLang">Idioma origen:</label>
      <select id="sourceLang">
        <option value="en">Inglés</option>
        <option value="es">Español</option>
      </select>

      <label for="targetLang">Idioma destino:</label>
      <select id="targetLang">
        <option value="es">Español</option>
        <option value="en">Inglés</option>
      </select>

      <label for="textInput">Escribe una palabra o frase:</label>
      <textarea id="textInput" rows="3" placeholder="Ejemplo: Hello, how are you?"></textarea>

      <button onclick="translateText()">Traducir</button>

      <div class="result-box" id="result">
        ✨ Aquí aparecerá la traducción...
      </div>
    </div>
  </main>

  <footer>
    Hecho con ❤️ para aprender inglés rápidamente
  </footer>

  <script>
    // Mini diccionario básico de ejemplo
    const dictionary = {
      "en": {
        "hello": { translation: "hola", example: "Hello, how are you? → Hola, ¿cómo estás?" },
        "dog": { translation: "perro", example: "The dog is running → El perro está corriendo" },
        "cat": { translation: "gato", example: "The cat is sleeping → El gato está durmiendo" },
        "house": { translation: "casa", example: "This is my house → Esta es mi casa" }
      },
      "es": {
        "hola": { translation: "hello", example: "Hola, ¿cómo estás? → Hello, how are you?" },
        "perro": { translation: "dog", example: "El perro está corriendo → The dog is running" },
        "gato": { translation: "cat", example: "El gato está durmiendo → The cat is sleeping" },
        "casa": { translation: "house", example: "Esta es mi casa → This is my house" }
      }
    };

    // Función de traducción básica
    function translateText() {
      const sourceLang = document.getElementById("sourceLang").value;
      const targetLang = document.getElementById("targetLang").value;
      const input = document.getElementById("textInput").value.trim().toLowerCase();
      const resultBox = document.getElementById("result");

      if (!input) {
        resultBox.innerHTML = "⚠️ Por favor escribe algo para traducir.";
        return;
      }

      // Si es una sola palabra en el diccionario
      if (dictionary[sourceLang][input]) {
        const entry = dictionary[sourceLang][input];
        resultBox.innerHTML = `<strong>Traducción:</strong> ${entry.translation}<br><em>Ejemplo:</em> ${entry.example}`;
      } else {
        // Traducción básica de frases palabra por palabra
        const words = input.split(" ");
        const translatedWords = words.map(word => {
          return dictionary[sourceLang][word] ? dictionary[sourceLang][word].translation : word;
        });
        resultBox.innerHTML = `<strong>Traducción aproximada:</strong> ${translatedWords.join(" ")}<br><em>Ejemplo:</em> Traducción básica de frase`;
      }
    }
  </script>
</body>
</html>

