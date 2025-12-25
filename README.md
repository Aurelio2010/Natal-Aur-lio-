<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<title>Feliz Natal 🎄</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>

<style>
body {
  background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
  color: white;
  font-family: Arial;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.box {
  background: rgba(0,0,0,0.3);
  padding: 25px;
  border-radius: 15px;
  width: 90%;
  max-width: 400px;
}

input, button {
  width: 100%;
  padding: 10px;
  margin-top: 10px;
  border-radius: 5px;
  border: none;
}

button {
  background: #ff6f61;
  color: white;
  cursor: pointer;
}

.autor {
  position: fixed;
  bottom: 10px;
  right: 15px;
  font-size: 0.9em;
  opacity: 0.8;
}
</style>
</head>

<body>

<div class="box">
  <h2 id="titulo">🎄 Bem-vindo 🎄</h2>
  <p id="texto">Digite seu nome</p>

  <input id="input" placeholder="Seu nome">
  <button onclick="avancar()">Continuar</button>
</div>

<div class="autor">Criado por <strong>Aurélio</strong></div>

<script>
  // 🔥 COLE AQUI SEU firebaseConfig
  const firebaseConfig = {
  apiKey: "AIzaSyBAcoqpKIj_Uyh2vYU6G9vlWVunRJaaJ4M",
  authDomain: "natal-aurelio-d5bf5.firebaseapp.com",
  projectId: "natal-aurelio-d5bf5",
  storageBucket: "natal-aurelio-d5bf5.firebasestorage.app",
  messagingSenderId: "44587198096",
  appId: "1:44587198096:web:10a404eaef4b764bdada15"
};

  firebase.initializeApp(firebaseConfig);
  const db = firebase.firestore();

  let passo = 0;
  let dados = {};

  const perguntas = [
    "Você gostou de ter conhecido o Aurélio?",
    "Quer continuar em contato no próximo ano?"
  ];

  function avancar() {
    const input = document.getElementById("input").value.trim();
    if (!input) return alert("Preencha o campo!");

    if (passo === 0) {
      dados.nome = input;
      document.getElementById("titulo").innerText = `🎄 Feliz Natal, ${input}! 🎄`;
      document.getElementById("texto").innerText = perguntas[0];
      document.getElementById("input").value = "";
      document.getElementById("input").placeholder = "Sua resposta";
      passo++;
    } 
    else if (passo <= perguntas.length) {
      dados[`pergunta${passo}`] = input;

      if (passo < perguntas.length) {
        document.getElementById("texto").innerText = perguntas[passo];
        document.getElementById("input").value = "";
        passo++;
      } else {
        salvar();
      }
    }
  }

  function salvar() {
    db.collection("respostas").add({
      ...dados,
      data: new Date()
    }).then(() => {
      document.querySelector(".box").innerHTML =
        "<h2>🎉 Obrigado!</h2><p>E tenha um optimo ano novo.</p>";
    });
  }
</script>

</body>
</html>
