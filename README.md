<!DOCTYPE html>
<html>
<head>
    <title>Daily Calorie Calculator</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f3f3f3;
            padding: 20px;
        }
        .container {
            max-width: 500px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.2);
        }
        input, select {
            width: 100%;
            padding: 10px;
            margin-bottom: 12px;
            border-radius: 5px;
            border: 1px solid #aaa;
        }
        button {
            width: 100%;
            padding: 12px;
            background: #007BFF;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background: #0056b3;
        }
        .result {
            margin-top: 20px;
            padding: 15px;
            background: #eafbea;
            border-left: 4px solid #28a745;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Daily Calorie Requirement Calculator</h2>

    <label>Gender</label>
    <select id="gender">
        <option value="M">Male</option>
        <option value="F">Female</option>
    </select>

    <label>Age (years)</label>
    <input type="number" id="age">

    <label>Weight (kg)</label>
    <input type="number" id="weight">

    <label>Height (cm)</label>
    <input type="number" id="height">

    <label>Activity Level</label>
    <select id="activity">
        <option value="1.2">Sedentary (little or no exercise)</option>
        <option value="1.375">Lightly active (1–3 days/week)</option>
        <option value="1.55">Moderately active (3–5 days/week)</option>
        <option value="1.725">Very active (6–7 days/week)</option>
        <option value="1.9">Extra active (intense physical work)</option>
    </select>

    <button onclick="calculate()">Calculate</button>

    <div id="results" class="result" style="display:none;"></div>
</div>

<script>
function calculate() {
    let gender = document.getElementById("gender").value;
    let age = parseInt(document.getElementById("age").value);
    let weight = parseFloat(document.getElementById("weight").value);
    let height = parseFloat(document.getElementById("height").value);
    let activity = parseFloat(document.getElementById("activity").value);

    let bmr;

    if (gender === "M") {
        bmr = (10 * weight) + (6.25 * height) - (5 * age) + 5;
    } else {
        bmr = (10 * weight) + (6.25 * height) - (5 * age) - 161;
    }

    let tdee = bmr * activity;

    document.getElementById("results").style.display = "block";
    document.getElementById("results").innerHTML =
        "<strong>Your BMR:</strong> " + bmr.toFixed(2) + " calories/day<br>" +
        "<strong>Your Daily Calorie Need (TDEE):</strong> " + tdee.toFixed(2) + " calories/day";
}
</script>

</body>
</html>
