<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>الصفحة الأولى</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  body {font-family: Arial, sans-serif; text-align:center; padding:20px; background:#f0f0f0;}
  .ad {margin:20px auto; background:#fff; padding:10px; border:1px solid #ccc;}
  #timer {font-size:24px; font-weight:bold; color:#ff0000;}
</style>
</head>
<body>

<h1>مرحبا بك</h1>
<p>الرجاء الانتظار <span id="timer">10</span> ثواني...</p>

<!-- مثال إعلان بانر (PropellerAds) -->
<div class="ad">
  <p>إعلان 728x90</p>
  <script async src="https://example.com/propellerads-code.js"></script>
</div>

<script>
  let seconds = 10;
  let timerEl = document.getElementById("timer");
  let countdown = setInterval(() => {
    seconds--;
    timerEl.textContent = seconds;
    if (seconds <= 0) {
      clearInterval(countdown);
      window.location.href = "page2.html"; // الانتقال للصفحة الثانية
    }
  }, 1000);
</script>

</body>
</html>
