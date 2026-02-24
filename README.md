# Ets-Gardez-vous-service
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Inscription Formation - Gardez Vous Service</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(to right, indigo, #4B0082);
            color: white;
            padding: 20px;
        }

        .container {
            background: white;
            color: black;
            max-width: 500px;
            margin: auto;
            padding: 20px;
            border-radius: 10px;
        }

        h2 {
            text-align: center;
            color: indigo;
        }

        input, select, button {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
        }

        button {
            background-color: indigo;
            color: white;
            border: none;
            cursor: pointer;
        }

        button:hover {
            background-color: darkblue;
        }

        .success {
            text-align: center;
            color: green;
            font-weight: bold;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Inscription Formation Informatique</h2>

    <form onsubmit="payer(event)">
        <label>Nom complet :</label>
        <input type="text" required>

        <label>Numéro Téléphone :</label>
        <input type="tel" required>

        <label>Email :</label>
        <input type="email" required>

        <label>Choisir le cours :</label>
        <select required>
            <option value="">-- Sélectionner --</option>
            <option>Word</option>
            <option>Excel</option>
            <option>PowerPoint</option>
            <option>Publisher</option>
        </select>

        <label>Méthode de paiement :</label>
        <select required>
            <option value="">-- Sélectionner --</option>
            <option>MTN Mobile Money</option>
            <option>Moov Money</option>
            <option>Celtiis</option>
        </select>

        <button type="submit">S'inscrire et Payer</button>
    </form>

    <p class="success" id="message"></p>
</div>

<script>
function payer(event) {
    event.preventDefault();
    document.getElementById("message").innerHTML =
    "Inscription réussie ! Vous allez recevoir un message de confirmation.";
}
</script>

</body>
</html>
