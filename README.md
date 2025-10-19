// 🎮 Studio Lite v16 Joystick Kontrollü Oyun Eklentisi 🚶‍♂️💰
(function() {
  // === Karakter oluştur ===
  const karakter = document.createElement('div');
  karakter.innerText = '🧍';
  karakter.style.position = 'absolute';
  karakter.style.left = '200px';
  karakter.style.top = '200px';
  karakter.style.fontSize = '40px';
  karakter.style.transition = 'left 0.05s, top 0.05s';
  document.body.appendChild(karakter);

  // === Para göstergesi ===
  let para = 0;
  const paraYazi = document.createElement('div');
  paraYazi.innerText = '💰 0';
  paraYazi.style.position = 'absolute';
  paraYazi.style.top = '10px';
  paraYazi.style.left = '10px';
  paraYazi.style.background = 'rgba(255,255,255,0.8)';
  paraYazi.style.padding = '6px 10px';
  paraYazi.style.borderRadius = '8px';
  paraYazi.style.fontSize = '20px';
  paraYazi.style.fontWeight = 'bold';
  document.body.appendChild(paraYazi);

  // === Para objeleri ===
  const paralar = [];
  for (let i = 0; i < 6; i++) {
    const coin = document.createElement('div');
    coin.innerText = '🪙';
    coin.style.position = 'absolute';
    coin.style.left = Math.random() * (window.innerWidth - 50) + 'px';
    coin.style.top = Math.random() * (window.innerHeight - 100) + 'px';
    coin.style.fontSize = '30px';
    document.body.appendChild(coin);
    paralar.push(coin);
  }

  // === Joystick oluştur ===
  const joyAlan = document.createElement('div');
  const joy = document.createElement('div');
  joyAlan.style.position = 'fixed';
  joyAlan.style.bottom = '30px';
  joyAlan.style.left = '30px';
  joyAlan.style.width = '120px';
  joyAlan.style.height = '120px';
  joyAlan.style.borderRadius = '50%';
  joyAlan.style.background = 'rgba(0,0,0,0.2)';
  joyAlan.style.touchAction = 'none';
  joyAlan.style.userSelect = 'none';
  joy.style.position = 'absolute';
  joy.style.left = '45px';
  joy.style.top = '45px';
  joy.style.width = '30px';
  joy.style.height = '30px';
  joy.style.borderRadius = '50%';
  joy.style.background = 'rgba(255,255,255,0.8)';
  joyAlan.appendChild(joy);
  document.body.appendChild(joyAlan);

  // === Hareket değişkenleri ===
  let x = 200, y = 200;
  let moveX = 0, moveY = 0;

  // === Joystick kontrolü ===
  let aktif = false;
  joyAlan.addEventListener('touchstart', e => {
    aktif = true;
  });
  joyAlan.addEventListener('touchmove', e => {
    if (!aktif) return;
    const rect = joyAlan.getBoundingClientRect();
    const dokunma = e.touches[0];
    const dx = dokunma.clientX - (rect.left + rect.width / 2);
    const dy = dokunma.clientY - (rect.top + rect.height / 2);
    const uzaklik = Math.min(Math.sqrt(dx * dx + dy * dy), 40);
    const aci = Math.atan2(dy, dx);
    joy.style.left = 45 + uzaklik * Math.cos(aci) + 'px';
    joy.style.top = 45 + uzaklik * Math.sin(aci) + 'px';
    moveX = Math.cos(aci);
    moveY = Math.sin(aci);
  });
  joyAlan.addEventListener('touchend', () => {
    aktif = false;
    joy.style.left = '45px';
    joy.style.top = '45px';
    moveX = 0;
    moveY = 0;
  });

  // Bilgisayar: ok tuşları
  document.addEventListener('keydown', e => {
    if (e.key === 'ArrowRight') moveX = 1;
    if (e.key === 'ArrowLeft') moveX = -1;
    if (e.key === 'ArrowUp') moveY = -1;
    if (e.key === 'ArrowDown') moveY = 1;
  });
  document.addEventListener('keyup', () => {
    moveX = 0;
    moveY = 0;
  });

  // === Ana oyun döngüsü ===
  setInterval(() => {
    x += moveX * 5;
    y += moveY * 5;
    karakter.style.left = x + 'px';
    karakter.style.top = y + 'px';
    paraKontrol();
  }, 30);

  // === Para toplama ===
  function paraKontrol() {
    paralar.forEach((coin, i) => {
      const kRect = karakter.getBoundingClientRect();
      const cRect = coin.getBoundingClientRect();
      const carpisti =
        !(kRect.right < cRect.left ||
          kRect.left > cRect.right ||
          kRect.bottom < cRect.top ||
          kRect.top > cRect.bottom);
      if (carpisti) {
        coin.remove();
        paralar.splice(i, 1);
        para += 10;
        paraYazi.innerText = '💰 ' + para;
      }
    });
  }

  // === Arka plan ===
  document.body.style.background = 'linear-gradient(skyblue, lightgreen)';
})();
