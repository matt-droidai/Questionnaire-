<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Just a Small Questionnaire ❤️</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #ffdde1, #ee9ca7);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .card {
      background: white;
      padding: 25px;
      border-radius: 12px;
      width: 100%;
      max-width: 420px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
      text-align: center;
    }
    h2 {
      margin-bottom: 20px;
    }
    input[type="text"], input[type="number"] {
      width: 90%;
      padding: 10px;
      margin: 10px 0;
      border-radius: 6px;
      border: 1px solid #ccc;
      font-size: 16px;
    }
    button {
      padding: 10px 20px;
      border: none;
      border-radius: 20px;
      background: #ff5e78;
      color: white;
      font-size: 16px;
      cursor: pointer;
      margin-top: 15px;
    }
    button:hover {
      background: #ff3b5f;
    }
    .options button {
      margin: 8px;
      width: 100px;
    }
    a {
      display: inline-block;
      margin-top: 20px;
      font-size: 16px;
      color: #ff3b5f;
      text-decoration: none;
      font-weight: bold;
    }
    a:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>  <!-- Page 1 -->  <div class="card" id="page1">
    <h2>Quick Questionnaire 📝</h2>
    <p>1. Name</p>
    <input type="text" placeholder="Type your name here" /><p>2. Age</p>
<input type="number" placeholder="Type your age here" />

<br />
<button onclick="goToPage(2)">Next ➡️</button>

  </div>  <!-- Page 2 -->  <div class="card" id="page2" style="display:none;">
    <h2>One Important Question 😏</h2>
    <p>Do you have a boyfriend?</p>
    <div class="options">
      <button onclick="yesClicked()">Yes</button>
      <button onclick="noClicked()">No</button>
    </div>
  </div>  <!-- Page 3 -->  <div class="card" id="page3" style="display:none;">
    <h2>Just One More Thing 💌</h2>
    <p>There is something he wants to tell you, click on this link to hear what 😌</p>
    <a href="https://matt-droidai.github.io/I-have-a-Question-/" target="_blank">Click here ❤️</a>
  </div>  <script>
    function goToPage(page) {
      document.getElementById('page1').style.display = 'none';
      document.getElementById('page2').style.display = 'none';
      document.getElementById('page3').style.display = 'none';

      document.getElementById('page' + page).style.display = 'block';
    }

    function yesClicked() {
      goToPage(3);
    }

    function noClicked() {
      alert("Why you Lying babe 🤨. Try again");
      const optionsDiv = document.querySelector('#page2 .options');
      optionsDiv.innerHTML = `
        <button onclick="yesClicked()">Yes</button>
        <button onclick="yesClicked()">Yes</button>
      `;
    }
  </script></body>
</html>
