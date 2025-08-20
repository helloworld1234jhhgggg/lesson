<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<title>Şəkilə Kliklə Ekranı Qaralt</title>
<style>
  body {
    margin: 0;
    padding: 0;
    text-align: center;
    background-color: white;
  }

  #overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: black;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.5s;
    z-index: 9999;
  }

  img {
    margin-top: 50px;
    cursor: pointer;
    width: 300px;
    height: auto;
  }
</style>
</head>
<body>

<img src="senin-sekilin.jpg" alt="Kliklə məni!" id="clickImage">

<div id="overlay"></div>

<script>
  const image = document.getElementById('clickImage');
  const overlay = document.getElementById('overlay');

  image.addEventListener('click', () => {
    overlay.style.opacity = 1; // Ekranı qaralt
    overlay.style.pointerEvents = 'auto'; // overlay klikləri tutacaq
    setTimeout(() => {
      overlay.style.opacity = 0; // Yenidən aç
      overlay.style.pointerEvents = 'none';
    }, 5000); // 5000 ms = 5 saniyə
  });
</script>

</body>
</html>
