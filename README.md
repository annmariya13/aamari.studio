

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Liya & Siva | Wedding Invitation</title>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Great+Vibes&family=Cinzel:wght@400;500;600&display=swap" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --ivory: #fffaf2;
  --cream: #f5eadb;
  --burgundy: #702d3b;
  --gold: #b08a50;
  --dark: #38272a;
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--ivory);
  color: var(--dark);
  font-family: 'Cormorant Garamond', serif;
  text-align: center;
  overflow-x: hidden;
}

.section {
  padding: 65px 20px;
  position: relative;
}

h2 {
  font-family: 'Cinzel', serif;
  color: var(--burgundy);
  font-size: 27px;
  margin-bottom: 25px;
  letter-spacing: 2px;
}

p {
  font-size: 19px;
  line-height: 1.7;
}

.script {
  font-family: 'Great Vibes', cursive;
  color: var(--gold);
  font-size: 35px;
}

.cover-date {
  font-family: 'Cinzel', serif;
  color: var(--gold);
  letter-spacing: 2px;
  font-size: 13px;
}

.btn {
  display: inline-block;
  padding: 12px 28px;
  margin: 12px;
  background: var(--burgundy);
  color: white;
  text-decoration: none;
  border: 1px solid var(--gold);
  border-radius: 3px;
  font-family: 'Cinzel', serif;
  letter-spacing: 1px;
  cursor: pointer;
}

.btn:hover {
  background: var(--gold);
}

.card {
  max-width: 650px;
  margin: 20px auto;
  padding: 30px 22px;
  background: #fffdf9;
  border: 1px solid #dfcba9;
  box-shadow: 0 8px 25px #6d493018;
}

.ornament {
  color: var(--gold);
  margin: 20px;
  font-size: 24px;
}

/* OPENING ENVELOPE */

#cover {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 25px;
  background: radial-gradient(circle, #fffdf9, #f1e4d2);
  overflow: hidden;
}

.envelope-scene {
  width: 310px;
  height: 230px;
  position: relative;
  perspective: 1000px;
  margin: auto;
}

.envelope {
  position: absolute;
  inset: 0;
  background: #ead8c1;
  border: 1px solid #c3a77e;
  box-shadow: 0 15px 35px #5d3a2925;
}

.envelope::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(145deg, #f8eddf, #e8d4bb);
  clip-path: polygon(0 0, 100% 0, 50% 65%);
  z-index: 3;
  transform-origin: top;
  transition: transform 1s ease;
}

.envelope::after {
  content: "";
  position: absolute;
  inset: 0;
  background: #e4cdb0;
  clip-path: polygon(0 100%, 50% 42%, 100% 100%);
  z-index: 2;
}

.letter {
  position: absolute;
  width: 88%;
  height: 85%;
  background: #fffaf2;
  top: 8%;
  left: 6%;
  z-index: 1;
  padding: 22px 10px;
  transition: transform 1.2s ease;
}

.letter p {
  font-size: 17px;
}

.seal {
  position: absolute;
  top: 42%;
  left: 43%;
  width: 45px;
  height: 45px;
  border-radius: 50%;
  background: var(--burgundy);
  color: #f8dfae;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22px;
  z-index: 5;
  transition: opacity .5s ease;
}

.envelope-scene.open .envelope::before {
  transform: rotateX(180deg);
  z-index: 0;
}

.envelope-scene.open .letter {
  transform: translateY(-145px);
  z-index: 4;
}

.envelope-scene.open .seal {
  opacity: 0;
}

#openBtn {
  margin-top: 35px;
}

@media(max-width: 400px) {
  .envelope-scene {
    width: 280px;
    height: 210px;
  }

  h2 {
    font-size: 23px;
  }
}

/* COUPLE CARTOON IMAGE */

.couple-doodle {
  width: 90%;
  max-width: 420px;
  height: auto;
  margin: 30px auto;
  display: block;
  object-fit: contain;
}

/* SCROLL REVEAL */

.reveal {
  opacity: 0;
  transform: translateY(35px);
  transition: opacity 1s ease, transform 1s ease;
}

.reveal.show {
  opacity: 1;
  transform: translateY(0);
}

/* FLOATING PETALS */

.petal {
  position: fixed;
  top: -30px;
  pointer-events: none;
  z-index: 9999;
  animation: fall 5s linear forwards;
}

@keyframes fall {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 1;
  }

  100% {
    transform: translateY(110vh) rotate(360deg);
    opacity: 0;
  }
}

/* FOOTER */

footer {
  padding: 25px 15px;
  background: var(--cream);
  border-top: 1px solid #dfcba9;
}

.footer {
  font-size: 16px;
  color: var(--burgundy);
  letter-spacing: 1px;
}
</style>
</head>

<body>

<!-- OPENING PAGE -->

<section id="cover">

  <div>

    <p class="cover-date">WE HAPPILY INVITE YOU</p>

    <div class="envelope-scene" id="envelopeScene">

      <div class="envelope"></div>

      <div class="letter">

        <p class="script">Together with Our Families</p>

        <h2 style="font-size:20px;margin:12px 0">
          LIYA & SIVA
        </h2>

        <p>17 January 2027</p>

      </div>

      <div class="seal">🌷</div>

    </div>

    <button class="btn" id="openBtn" onclick="openInvitation()">
      OPEN INVITATION
    </button>

  </div>

</section>


<!-- COUPLE INTRODUCTION -->

<section class="section" id="hero">

  <p class="cover-date">RECEPTION CEREMONY</p>

  <p class="script">A Celebration of Love</p>

  <h1 style="font-family:'Cinzel',serif;color:#702d3b;font-size:38px;margin:15px 0;">
    LIYA <span style="color:#b08a50">&</span> SIVA
  </h1>

  <div class="ornament">✦ ✦ ✦</div>

  <p>
    Two hearts, two families and one beautiful journey.
    We invite you to celebrate our special day.
  </p>

  <!-- CARTOON COUPLE IMAGE -->

  <img
    src="doodle.jpg.jpg"
    alt="Liya and Siva cartoon"
    class="couple-doodle">

  <p class="script">Together Forever</p>

  <div class="ornament">🌼</div>

</section>


<!-- OUR GALLERY -->

<section class="section" id="gallery">

  <h2>OUR GALLERY</h2>

  <p class="script">Beautiful Memories</p>

  <div class="card">

<!-- FIRST PHOTO -->
<img src="photo1.jpg.jpeg" alt="'Couple photo"
     style="width:100%;display:block;">

<!-- SECOND PHOTO -->
<img src="photo2.jpg.jpeg" alt="Couple photo"
     style="width:100%;display:block;margin-top:15px;">

    <p style="margin-top:15px">
      Every picture tells a story of love.
    </p>

  </div>

</section>


<!-- OUR FAMILIES -->

<section class="section" id="families">

  <h2>OUR FAMILIES</h2>

  <p class="script">With the blessings of our parents</p>

  <div class="card">

    <h2 style="font-size:21px">BRIDE'S FAMILY</h2>

    <p>
      <strong>Mr. Vincent P.A</strong><br>
      &<br>
      <strong>Mrs. Reeja Vincent</strong>
    </p>

    <div class="ornament">✦</div>

    <p>With their daughter</p>

    <h2 style="font-size:25px">LIYA VINCENT</h2>

    <p style="margin-top:15px">
      Sibling<br>
      <strong>Anu</strong>
    </p>

  </div>

  <div class="card">

    <h2 style="font-size:21px">GROOM'S FAMILY</h2>

    <p>
      <strong>Mr. Venu K.S</strong><br>
      &<br>
      <strong>Mrs. Sreelekha Venu</strong>
    </p>

    <div class="ornament">✦</div>

    <p>Their beloved son</p>

    <h2 style="font-size:25px">SIVASANKAR</h2>

    <p style="margin-top:15px">
      Sibling<br>
      <strong>Harisankar</strong>
    </p>

  </div>

</section>


<!-- RECEPTION FIRST -->

<section class="section" id="reception">

  <h2>RECEPTION</h2>

  <p class="script">Celebrate With Us</p>

  <div class="card">

    <div class="ornament">✦ ✦ ✦</div>

    <h2 style="font-size:23px">17 JANUARY 2027</h2>

    <p><strong>11:30 AM</strong></p>

    <div class="ornament">✦</div>

    <p>
      Holy Family Latin Church Parish Hall<br>
      Chalakudy
    </p>

    <a class="btn"
       href="https://maps.app.goo.gl/RfhNUcJGS7visxR77?g_st=iw"
       target="_blank"
       rel="noopener">
       GET DIRECTIONS
    </a>

  </div>

</section>


<!-- WEDDING CEREMONY SECOND -->

<section class="section" id="wedding">

  <h2>WEDDING CEREMONY</h2>

  <p class="script">The Beginning of Forever</p>

  <div class="card">

    <div class="ornament">✦ ✦ ✦</div>

    <h2 style="font-size:23px">15 JANUARY 2027</h2>

    <p><strong>Wedding Ceremony</strong></p>

    <p>12:00 PM – Muhurtham</p>

    <div class="ornament">✦</div>

    <p>
      St. Thomas Indoor Court & Auditorium<br>
      Nellad
    </p>

    <a class="btn"
       href="https://www.google.com/maps/search/?api=1&query=St+Thomas+Indoor+Court+Auditorium+Nellad"
       target="_blank"
       rel="noopener">
       VIEW LOCATION
    </a>

  </div>

</section>


<!-- COUNTDOWN -->

<section class="section" id="countdown">

  <h2>COUNTDOWN TO RECEPTION</h2>

  <p class="script">The Celebration Begins In</p>

  <div class="card">

    <div id="timer"
         style="font-family:'Cinzel',serif;color:#702d3b;font-size:25px;line-height:2;">
      Loading countdown...
    </div>

  </div>

</section>


<!-- GUEST WISHES -->

<section class="section" id="wishes">

  <h2>GUEST WISHES</h2>

  <p class="script">Your Wishes Mean a Lot to Us</p>

  <div class="card">

    <p>
      Please leave a lovely message for the couple.
      We would be happy to receive your wishes!
    </p>

    <form action="https://formsubmit.co/YOUR_EMAIL"
          method="POST">

      <input type="hidden" name="_subject"
             value="Wedding Guest Wishes">

      <input type="hidden" name="_captcha"
             value="false">

      <input type="text"
             name="Guest Name"
             placeholder="Your Name"
             required
             style="width:100%;padding:13px;margin:10px 0;border:1px solid #dfcba9;">

      <textarea name="Your Wishes"
                placeholder="Write your wishes..."
                required
                style="width:100%;height:120px;padding:13px;margin:10px 0;border:1px solid #dfcba9;font-family:inherit;"></textarea>

      <button class="btn" type="submit">
        SEND YOUR WISHES
      </button>

    </form>

  </div>

</section>


<!-- THANK YOU -->

<section class="section" id="thankyou">

  <div class="ornament">✦ ✦ ✦</div>

  <p class="script">Thank You</p>

  <h2>FOR BEING PART OF OUR STORY</h2>

  <p>
    Your presence, love and blessings will make
    our celebration even more special.
  </p>

  <h2 style="margin-top:30px">
    LIYA & SIVA
  </h2>

  <p class="cover-date">17 JANUARY 2027</p>

  <div class="ornament">✦</div>

</section>


<!-- FOOTER -->

<footer>

  <p class="footer">
    Made with Love | @aamari.studio
  </p>

</footer>


<!-- BACKGROUND MUSIC -->

<audio id="weddingMusic" loop>
  <source src="perfect.mp3.mp3" type="audio/mpeg">
</audio>

<button id="musicBtn"
        class="btn"
        onclick="toggleMusic()"
        style="position:fixed;bottom:15px;right:12px;z-index:1000;">
  ♫ Play Music
</button>


<!-- JAVASCRIPT -->

<script>

// OPEN ENVELOPE

function openInvitation() {

  const envelope = document.getElementById("envelopeScene");
  const button = document.getElementById("openBtn");

  envelope.classList.add("open");
  button.style.display = "none";

  createPetals();

  setTimeout(function() {

    document.getElementById("hero").scrollIntoView({
      behavior: "smooth"
    });

  }, 1400);

}


// SCROLL REVEAL

const revealSections = document.querySelectorAll(".section");

revealSections.forEach(function(section) {
  section.classList.add("reveal");
});

const observer = new IntersectionObserver(function(entries) {

  entries.forEach(function(entry) {

    if (entry.isIntersecting) {
      entry.target.classList.add("show");
      observer.unobserve(entry.target);
    }

  });

}, { threshold: 0.12 });

revealSections.forEach(function(section) {
  observer.observe(section);
});


// FLOATING PETALS

function createPetals() {

  const symbols = ["🌸", "🌷", "♡", "✦"];

  for (let i = 0; i < 25; i++) {

    const petal = document.createElement("div");

    petal.className = "petal";

    petal.innerHTML = symbols[
      Math.floor(Math.random() * symbols.length)
    ];

    petal.style.left = Math.random() * 100 + "vw";

    petal.style.animationDelay = Math.random() * 3 + "s";

    petal.style.fontSize =
      (14 + Math.random() * 15) + "px";

    document.body.appendChild(petal);

    setTimeout(function() {
      petal.remove();
    }, 8500);

  }

}


// MUSIC CONTROL

function toggleMusic() {

    // Find the audio file
    const music = document.getElementById("weddingMusic");

    // Find the music button
    const button = document.getElementById("musicBtn");

    // Check whether music is playing
    if (music.paused) {

        // Start music after button click
        music.play().then(function() {

            button.innerHTML = "♫ Pause Music";

        }).catch(function() {

            button.innerHTML = "♫ Play Music";

        });

    } else {

        // Pause music
        music.pause();

        button.innerHTML = "♫ Play Music";

    }

}


// LIVE COUNTDOWN

function updateCountdown() {

  const receptionDate =
    new Date("2027-01-17T11:30:00+05:30").getTime();

  const now = Date.now();

  const distance = receptionDate - now;

  const timer = document.getElementById("timer");

  if (distance <= 0) {

    timer.innerHTML = "The Celebration Has Begun!";

    return;

  }

  const days = Math.floor(
    distance / (1000 * 60 * 60 * 24)
  );

  const hours = Math.floor(
    (distance % (1000 * 60 * 60 * 24)) /
    (1000 * 60 * 60)
  );

  const minutes = Math.floor(
    (distance % (1000 * 60 * 60)) /
    (1000 * 60)
  );

  const seconds = Math.floor(
    (distance % (1000 * 60)) / 1000
  );

  timer.innerHTML =
    days + " Days<br>" +
    hours + " Hours<br>" +
    minutes + " Minutes<br>" +
    seconds + " Seconds";

}

updateCountdown();

setInterval(updateCountdown, 1000);

</script>

</body>
</html>
