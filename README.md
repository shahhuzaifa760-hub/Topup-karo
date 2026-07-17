<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Free Fire Diamond Top-Up</title>
<style>
body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#111;
    color:#fff;
}
.container{
    max-width:450px;
    margin:30px auto;
    background:#222;
    padding:20px;
    border-radius:10px;
}
h1{
    text-align:center;
    color:#ff9800;
}
input,select,button{
    width:100%;
    padding:12px;
    margin-top:10px;
    border:none;
    border-radius:5px;
}
button{
    background:#ff9800;
    color:#fff;
    font-size:18px;
    cursor:pointer;
}
.payment{
    margin-top:20px;
    background:#333;
    padding:15px;
    border-radius:8px;
}
</style>
</head>
<body>

<div class="container">
<h1>🔥 Free Fire Diamond Top-Up</h1>

<form onsubmit="showPayment(event)">
<input type="text" id="uid" placeholder="Enter Free Fire UID" required>

<select id="package">
<option>100 Diamonds - Rs.150</option>
<option>310 Diamonds - Rs.420</option>
<option>520 Diamonds - Rs.700</option>
<option>1060 Diamonds - Rs.1400</option>
</select>

<button type="submit">Buy Now</button>
</form>

<div class="payment" id="payment" style="display:none;">
<h3>Payment Details</h3>
<p><b>Send Payment To:</b></p>
<p>Easypaisa Number: <b>03462367431</b></p>
<p>After payment, send your payment screenshot and Free Fire UID to confirm your order.</p>
</div>

</div>

<script>
function showPayment(e){
    e.preventDefault();
    document.getElementById("payment").style.display="block";
}
</script>

</body>
</html>
