<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FunBox - Mini Entertainment Hub</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f3f3f3;
      padding: 20px;
      text-align: center;
    }
    h1 {
      margin-bottom: 10px;
    }
    .card {
      background: white;
      width: 280px;
      padding: 20px;
      margin: 15px auto;
      border-radius: 12px;
      box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    }
    button {
      padding: 10px 20px;
      border: none;
      border-radius: 8px;
      background: #007bff;
      color: white;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background: #0059c9;
    }
    #joke, #fact, #rpsResult {
      font-weight: bold;
      margin-top: 10px;
    }
    .rps-buttons button {
      margin: 5px;
      background: #ff5722;
    }
    .rps-buttons button:hover {
      background: #e64a19;
    }
  </style>
</head>
<body>
  <h1>🎉 FunBox Entertainment Hub 🎉</h1>
  <p>Simple, fun, and all in one place!</p>

  <!-- JOKE CARD -->
  <div class="card">
    <h2>😂 Random Joke</h2>
    <button onclick="generateJoke()">Tell me a joke</button>
    <p id="joke"></p>
  </div>

  <!-- FACT CARD -->
  <div class="card">
    <h2>🤯 Random Fact</h2>
    <button onclick="generateFact()">Give me a fact</button>
    <p id="fact"></p>
  </div>

  <!-- ROCK PAPER SCISSORS -->
  <div class="card">
    <h2>✊✋✌ Rock Paper Scissors</h2>
    <div class="rps-buttons">
      <button onclick="playRPS('rock')">Rock</button>
      <button onclick="playRPS('paper')">Paper</button>
      <button onclick="playRPS('scissors')">Scissors</button>
    </div>
    <p id="rpsResult"></p>
  </div>

  <script>
    const jokes = [
      "Why don’t scientists trust atoms? Because they make up everything!",
      "Parallel lines have so much in common. It’s a shame they’ll never meet.",
      "Why did the math book look sad? Because it had too many problems.",
      "What do you call fake spaghetti? An impasta!"
    ];

    const facts = [
      "Honey never spoils. Archaeologists found 3000-year-old honey still edible!",
      "A day on Venus is longer than a year on Venus.",
      "Your brain uses 20% of the oxygen you breathe.",
      "Bananas are berries, but strawberries aren't!"
    ];

    function generateJoke() {
      document.getElementById('joke').innerText = jokes[Math.floor(Math.random() * jokes.length)];
    }

    function generateFact() {
      document.getElementById('fact').innerText = facts[Math.floor(Math.random() * facts.length)];
    }

    function playRPS(userChoice) {
      const choices = ["rock", "paper", "scissors"];
      const computer = choices[Math.floor(Math.random() * 3)];

      let result = "";
      if (userChoice === computer) {
        result = `Both chose ${userChoice}. It's a draw!`;
      } else if (
        (userChoice === "rock" && computer === "scissors") ||
        (userChoice === "paper" && computer === "rock") ||
        (userChoice === "scissors" && computer === "paper")
      ) {
        result = `You chose ${userChoice}, computer chose ${computer}. You WIN! 🎉`;
      } else {
        result = `You chose ${userChoice}, computer chose ${computer}. You lose 😢`;
      }

      document.getElementById('rpsResult').innerText = result;
    }
  </script>
</body>
</html>
# 4th-project
