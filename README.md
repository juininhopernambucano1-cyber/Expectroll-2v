<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>EXPECTROLL | IA Premium</title>

<style>
body {
  margin: 0;
  background: #000;
  color: #00ff88;
  font-family: Arial;
  text-align: center;
}

.container {
  max-width: 420px;
  margin: auto;
  padding: 20px;
}

.box {
  background: #111;
  padding: 20px;
  border-radius: 15px;
  border: 2px solid #00ff88;
  box-shadow: 0 0 20px #00ff88;
}

input {
  width: 90%;
  padding: 12px;
  margin: 10px;
  border-radius: 8px;
  border: none;
}

button {
  width: 100%;
  padding: 14px;
  background: #00ff88;
  border: none;
  border-radius: 10px;
  font-weight: bold;
}

#painel { display:none; }

.grafico {
  height: 120px;
  background: black;
  margin: 10px 0;
  position: relative;
  overflow: hidden;
}

.linha {
  position: absolute;
  width: 2px;
  height: 100%;
  background: #00ff88;
  animation: subir 2s linear infinite;
}

@keyframes subir {
  0% {left:0; height:10%;}
  100% {left:100%; height:100%;}
}

.chat {
  background: #000;
  height: 120px;
  overflow-y: auto;
  font-size: 12px;
  text-align: left;
  padding: 5px;
}

</style>
</head>

<body>

<div class="container">

<h1>🚀 EXPECTROLL</h1>

<div class="box" id="login">
<h3>Acesso VIP</h3>
<input placeholder="Usuário">
<input placeholder="Senha" type="password">
<button onclick="entrar()">ENTRAR</button>
<p style="color:red;font-size:12px;">Modo demonstração</p>
</div>

<div class="box" id="painel">

<p id="status">🔎 Conectando IA...</p>

<div class="grafico" id="grafico"></div>

<h3 id="entrada"></h3>
<h3 id="saida"></h3>
<h3 id="chance"></h3>

<h4>💬 Chat ao vivo:</h4>
<div class="chat" id="chat"></div>

</div>

</div>

<audio id="som" src="https://www.soundjay.com/misc/sounds/bell-ringing-05.mp3"></audio>

<script>
function entrar(){
  document.getElementById("login").style.display="none";
  document.getElementById("painel").style.display="block";

  setTimeout(()=>{
    document.getElementById("status").innerHTML="🤖 IA conectada!";
  },1500);

  setInterval(gerarSinal,4000);
  setInterval(chatFake,2000);
}

function gerar(min,max){
  return (Math.random()*(max-min)+min).toFixed(2);
}

function gerarSinal(){
  let entrada=gerar(1.20,1.50);
  let saida=gerar(1.80,3.50);
  let chance=Math.floor(Math.random()*10)+90;

  document.getElementById("status").innerHTML="📡 IA analisando mercado...";
  document.getElementById("entrada").innerHTML="📥 Entrada: "+entrada+"x";
  document.getElementById("saida").innerHTML="📤 Saída: "+saida+"x";
  document.getElementById("chance").innerHTML="📊 Precisão: "+chance+"%";

  let grafico=document.getElementById("grafico");
  grafico.innerHTML='<div class="linha"></div>';

  document.getElementById("som").play();
}

function chatFake(){
  let nomes=["Carlos","João","Maria","Lucas","Ana","Pedro"];
  let valores=["R$120","R$300","R$75","R$500","R$210"];

  let msg=nomes[Math.floor(Math.random()*nomes.length)]+
  " lucrou "+valores[Math.floor(Math.random()*valores.length)];

  let chat=document.getElementById("chat");
  chat.innerHTML="💸 "+msg+"<br>"+chat.innerHTML;
}
</script>

</body>
</html>
