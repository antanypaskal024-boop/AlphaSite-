<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alphasite - LKR Manager</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f4f7f6; display: flex; justify-content: center; align-items: center; height: 100vh; margin: 0; }
        .container { background: white; padding: 30px; border-radius: 15px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); width: 350px; text-align: center; }
        h1 { color: #2c3e50; margin-bottom: 20px; }
        .hidden { display: none; }
        input { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ddd; border-radius: 8px; box-sizing: border-box; }
        button { width: 100%; padding: 12px; border: none; border-radius: 8px; cursor: pointer; font-weight: bold; transition: 0.3s; }
        .btn-google { background-color: #4285F4; color: white; margin-bottom: 10px; }
        .btn-submit { background-color: #27ae60; color: white; }
        .btn-submit:hover { background-color: #219150; }
        .status-msg { color: #e74c3c; font-size: 0.9em; margin-top: 10px; font-weight: bold; }
    </style>
</head>
<body>

    <div class="container">
        <h1>Alphasite</h1>
        
        <div id="login-section">
            <p>Please login to manage expenses</p>
            <button class="btn-google" onclick="mockLogin()">Login with Gmail</button>
        </div>

        <div id="dashboard" class="hidden">
            <h3>Add Transaction (LKR)</h3>
            <input type="number" id="amount" placeholder="Amount (Rs.)">
            <input type="text" id="description" placeholder="Description (e.g. Rent)">
            <select id="type" style="width: 100%; padding: 10px; margin-bottom: 10px; border-radius: 8px; border: 1px solid #ddd;">
                <option value="Expense">Expense</option>
                <option value="Income">Income</option>
            </select>
            <button class="btn-submit" onclick="sendTransaction()">Record & Notify WhatsApp</button>
            <p id="alert-msg" class="status-msg hidden">The amount in the account has decreased.</p>
        </div>
    </div>

    <script>
        const myWhatsApp = "94778266552";

        function mockLogin() {
            // In a real site, this would use Google OAuth
            alert("Google Login Successful!");
            document.getElementById('login-section').classList.add('hidden');
            document.getElementById('dashboard').classList.remove('hidden');
        }

        function sendTransaction() {
            const amount = document.getElementById('amount').value;
            const desc = document.getElementById('description').value;
            const type = document.getElementById('type').value;

            if(!amount || !desc) {
                alert("Please fill all fields");
                return;
            }

            let alertText = "";
            if(type === "Expense") {
                alertText = "⚠️ The amount in the account has decreased.";
                document.getElementById('alert-msg').classList.remove('hidden');
            } else {
                alertText = "✅ Income added to account.";
                document.getElementById('alert-msg').classList.add('hidden');
            }

            // Creating the WhatsApp Message
            const message = `*Alphasite Notification*%0A` +
                            `--------------------------%0A` +
                            `*Type:* ${type}%0A` +
                            `*Amount:* Rs. ${amount}%0A` +
                            `*Description:* ${desc}%0A` +
                            `${alertText}`;

            // Redirect to WhatsApp
            const whatsappUrl = `https://wa.me/${myWhatsApp}?text=${message}`;
            window.open(whatsappUrl, '_blank');
        }
    </script>
</body>
</html>
