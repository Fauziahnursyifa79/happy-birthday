
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

/* =====================================
   PENGATURAN WEBSITE
===================================== */

// ANIMASI PEMBUKA WEBSITE
const introDibuka = ref(false)
const introMenutup = ref(false)

function bukaSurprise() {
  if (introMenutup.value) return

  introMenutup.value = true

  window.setTimeout(() => {
    introDibuka.value = true
  }, 900)
}
const nama = ref('Axellano Naradipta Gavenzie')
const pengirim = ref('Someone Who Loves You')

const lilinMati = ref(false)
const confettiAktif = ref(false)

const base = import.meta.env.BASE_URL

const fotoKenangan = [
  { src: `${base}images/foto1.jpeg`, caption: 'Beautiful Memories' },
  { src: `${base}images/foto2.jpg`, caption: 'A Special Moment' },
  { src: `${base}images/foto3.jpg`, caption: 'Little Happiness' },
  { src: `${base}images/foto4.jpg`, caption: 'Forever Remembered' }
]

const fotoCerita = `${base}images/foto5.jpg`

const fotoSpesial = [
  `${base}images/foto6.jpg`,
  `${base}images/foto3.jpg`,
  `${base}images/foto4.jpg`
]

const fotoPengirim = `${base}images/animasiii (1).png`

const warnaConfetti = [
  '#49352B',
  '#795C48',
  '#B69A7D',
  '#D8C2A8',
  '#F4EDE3'
]

const confetti = Array.from({ length: 65 }, (_, i) => ({
  id: i,
  left: `${(i * 37) % 100}%`,
  delay: `${(i % 12) * 0.12}s`,
  color: warnaConfetti[i % warnaConfetti.length]
}))

let timerConfetti = null
let observer = null

/* =====================================
   FUNGSI TIUP LILIN
===================================== */

function tiupLilin() {
  if (lilinMati.value) return

  lilinMati.value = true
  confettiAktif.value = true

  timerConfetti = window.setTimeout(() => {
    confettiAktif.value = false
  }, 5000)
}

/* =====================================
   ANIMASI SCROLL
===================================== */

onMounted(() => {
  if (!('IntersectionObserver' in window)) {
    document.querySelectorAll('.reveal').forEach(el => {
      el.classList.add('show')
    })
    return
  }

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('show')
          observer.unobserve(entry.target)
        }
      })
    },
    {
      threshold: 0.12
    }
  )

  document.querySelectorAll('.reveal').forEach(element => {
    observer.observe(element)
  })
})

onUnmounted(() => {
  observer?.disconnect()
  clearTimeout(timerConfetti)
})
</script>

<template>
 <main
  class="birthday"
  :class="{ 'is-muted': !introDibuka }"
>

    <!-- CONFETTI -->

    <div v-if="confettiAktif" class="confetti-container">
      <span
        v-for="item in confetti"
        :key="item.id"
        class="confetti"
        :style="{
          left: item.left,
          animationDelay: item.delay,
          backgroundColor: item.color
        }"
      ></span>
    </div>

    <!-- =================================
         HALAMAN 1 - HAPPY BIRTHDAY
    ================================== -->

    <section class="hero" id="home">

      <div class="hero-decoration decoration-one">♡</div>
      <div class="hero-decoration decoration-two">✧</div>
      <div class="hero-decoration decoration-three">✿</div>
      <div class="hero-decoration decoration-four">♡</div>

      <div class="hero-content">

        <p class="eyebrow">
          A SPECIAL DAY FOR SOMEONE SPECIAL
        </p>

        <div class="title-decoration">♡</div>

        <h1 class="hero-title">
          Happy
          <span>Birthday!</span>
        </h1>

        <p class="hero-name">
          To {{ nama }}
        </p>

        <p class="hero-description">
          Hari ini sepenuhnya milikmu. Semoga harimu dipenuhi
          dengan cinta, kebahagiaan, dan kenangan indah.
        </p>

        <!-- KUE ULANG TAHUN -->

        <div class="cake-area">
          <div class="cake">

            <div class="candle">
              <div v-if="!lilinMati" class="flame"></div>
              <div class="candle-stick"></div>
            </div>

            <div class="cake-top"></div>

            <div class="cake-middle">
              <span>♥</span>
              <span>♡</span>
              <span>♥</span>
            </div>

            <div class="cake-bottom"></div>
            <div class="cake-plate"></div>

          </div>
        </div>

        <!-- TOMBOL TIUP LILIN -->

        <button
          class="blow-button"
          @click="tiupLilin"
          :disabled="lilinMati"
        >
          {{
            lilinMati
              ? '♡ MAKE A WISH! ♡'
              : '✧ CLICK TO BLOW THE CANDLE ✧'
          }}
        </button>

        <p v-if="lilinMati" class="wish-message">
          Your wish deserves to come true! ♡
        </p>

        <div class="scroll-indicator">
          <span>SCROLL TO EXPLORE</span>
          <div class="scroll-line"></div>
        </div>

      </div>
    </section>

    <!-- =================================
         HALAMAN 2 - FOTO KENANGAN
    ================================== -->

    <section class="memories section-padding" id="memories">

      <div class="section-heading reveal">
        <p class="eyebrow">A COLLECTION OF HAPPINESS</p>

        <h2>
          Our Little <span>Memories</span>
        </h2>

        <p>
          Every picture holds a story worth remembering.
        </p>
      </div>

      <div class="photo-grid">

        <div
          v-for="(photo, index) in fotoKenangan"
          :key="photo.src"
          class="polaroid reveal"
          :style="{ '--delay': `${index * 0.15}s` }"
        >

          <div class="polaroid-image">
            <img
              :src="photo.src"
              :alt="photo.caption"
              loading="lazy"
            />
          </div>

          <p>{{ photo.caption }}</p>

          <span class="photo-number">
            0{{ index + 1 }}
          </span>

        </div>

      </div>

      <p class="memory-footer reveal">
        "The best things in life are the moments we share."
      </p>

    </section>

    <!-- =================================
         HALAMAN 3 - CERITA
    ================================== -->

    <section class="story section-padding" id="story">

      <div class="section-heading reveal">
        <p class="eyebrow">A LITTLE SOMETHING FOR YOU</p>

        <h2>
          One Special <span>Story</span>
        </h2>
      </div>

      <div class="story-content">

        <div class="story-photo reveal">

          <img
            :src="fotoCerita"
            alt="A special memory"
            loading="lazy"
          />

          <div class="photo-sticker">♡</div>

        </div>

        <div class="story-letter reveal">

          <span class="letter-decoration">
            Dear {{ nama }},
          </span>

          <h3>Pesan kecil untuk mu...</h3>

          <p>
           Selamat ulang tahun, jagoan kecil! Semoga selalu sehat, tumbuh jadi anak yang ceria, 
           pintar, dan membawa kebahagiaan bagi semua orang di sekitarmu.
          </p>

          <p>
           Jangan pernah lelah mengeksplorasi dunia dengan rasa ingin tahumu yang besar, karena setiap langkah kecilmu hari ini adalah cerita indah yang akan selalu kami kenang. Di umur yang baru ini, semoga kamu selalu
          dikelilingi cinta, tawa yang lepas, dan hal-hal seru yang bikin harimu makin berwarna.
          </p>

          <p>
           Aku berharap kamu selalu diberikan kesehatan, tumbuh menjadi anak yang ceria, pintar, dan selalu membawa kebahagiaan bagi semua orang di sekitarmu. Jangan pernah lelah menjelajahi dunia dengan rasa ingin tahumu yang besar, karena setiap tawa dan langkah kecilmu hari ini adalah cerita indah yang begitu berharga. Di usiamu yang baru ini, semoga kamu selalu dikelilingi cinta, teman-teman yang baik, dan hari-hari seru yang bikin kamu 
           selalu tersenyum lebar. Selamat ulang tahun, jagoan kecil!
          </p>

          <div class="letter-sign">
            With love, ♡
          </div>

        </div>

      </div>
    </section>

    <!-- =================================
         HALAMAN 4 - SPECIAL MOMENTS
    ================================== -->

    <section class="special section-padding" id="special">

      <div class="section-heading reveal">
        <p class="eyebrow">MOMENTS TO KEEP FOREVER</p>

        <h2>
          Little Things, <span>Big Memories</span>
        </h2>
      </div>

      <!-- TIGA FOTO DI ATAS -->

      <div class="special-photos">

        <div
          v-for="(photo, index) in fotoSpesial"
          :key="photo"
          class="special-photo reveal"
          :style="{ '--delay': `${index * 0.2}s` }"
        >

          <img
            :src="photo"
            :alt="`Special memory ${index + 1}`"
            loading="lazy"
          />

          <span>♡</span>

        </div>

      </div>

      <!-- TULISAN DI BAWAH FOTO -->

      <div class="special-letter reveal">

        <p class="eyebrow">
          A MESSAGE FROM MY HEART
        </p>

        <h3>For All The Days Ahead...</h3>

        <p>
          I hope you never run out of reasons to be happy.
          I hope you find courage in difficult moments,
          strength when things get hard, and love in every
          little corner of your life.
        </p>

        <p>
          May all the dreams you keep quietly in your heart
          slowly find their way to reality. Keep growing,
          keep smiling, and keep shining in your own way.
        </p>

        <p class="special-ending">
          You are one of a kind. Never forget that. ♡
        </p>

      </div>
    </section>

    <!-- =================================
         HALAMAN 5 - FROM ME
    ================================== -->

    <section class="ending section-padding" id="ending">

      <div class="ending-decoration">✿</div>
      <div class="ending-decoration decoration-bottom">♡</div>

      <div class="ending-content reveal">

        <p class="eyebrow">AND FINALLY...</p>

        <h2>
          With Love,
          <span>From Me ♡</span>
        </h2>

        <div class="sender-photo">

          <img
            :src="fotoPengirim"
            alt="Photo from the sender"
            loading="lazy"
          />

        </div>

        <p class="ending-message">
          This little website was made with love,
          just to make your special day a little more memorable.
          Thank you for being you.
        </p>

        <p class="sender-name">
          {{ pengirim }}
        </p>

        <div class="heart-divider">
          ♡ ───────── ♡
        </div>

        <p class="final-wish">
          Happy Birthday Once Again!
        </p>

        <p class="copyright">
          MADE WITH LOVE · JUST FOR YOU
        </p>

      </div>
    </section>

  </main>
  <!-- =================================
     BIRTHDAY OPENING SCREEN
================================== -->

<Transition name="intro">

  <div
    v-if="!introDibuka"
    class="intro-overlay"
    :class="{ 'is-closing': introMenutup }"
  >

    <div class="intro-content">

      <div class="intro-decoration intro-left">♡</div>
      <div class="intro-decoration intro-right">✧</div>

      <p class="intro-eyebrow">
        A LITTLE SURPRISE FOR YOU
      </p>

      <div class="intro-line"></div>

      <h1 class="intro-title">
        Happy
        <span>Birthday!</span>
      </h1>

      <p class="intro-description">
        Someone special deserves something beautiful.
        Are you ready for your surprise?
      </p>

      <button
        class="intro-button"
        @click="bukaSurprise"
      >
        <span>OPEN YOUR SURPRISE</span>
        <span class="intro-arrow">♡</span>
      </button>

      <p class="intro-footer">
        MADE WITH LOVE JUST FOR YOU
      </p>

    </div>

  </div>

</Transition>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400;1,500&display=swap');

/* =====================================
   1. RESET TOTAL - FULL SCREEN
===================================== */

*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  width: 100%;
  min-width: 320px;
  min-height: 100%;
  margin: 0;
  padding: 0;
  scroll-behavior: smooth;
  overflow-x: clip;
}

body {
  width: 100%;
  min-width: 320px;
  min-height: 100vh;
  margin: 0 !important;
  padding: 0 !important;
  overflow-x: clip;
  font-family: 'DM Sans', sans-serif;
  background: #f4ede3;
  color: #49352b;
}

#app {
  display: block !important;
  width: 100% !important;
  max-width: none !important;
  min-width: 0 !important;
  min-height: 100vh;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

button {
  font-family: inherit;
}

img {
  display: block;
  max-width: 100%;
}

/* =====================================
   2. CONTAINER UTAMA
   FULL BLEED - MENGATASI LAYAR SETENGAH
===================================== */

.birthday {
  position: relative;
  width: 100vw;
  max-width: none;
  min-height: 100vh;
  margin-left: calc(50% - 50vw);
  padding: 0;
  overflow: hidden;
}

/* Semua section harus memenuhi lebar layar */

.birthday section {
  position: relative;
  width: 100%;
  max-width: none;
  min-height: 100vh;
  margin: 0;
}

.section-padding {
  padding: 110px max(8%, calc((100vw - 1200px) / 2));
}

/* =====================================
   3. HALAMAN PERTAMA - HERO
===================================== */

.hero {
  min-height: 100vh;
  min-height: 100svh;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 75px 20px;

  background:
    radial-gradient(
      circle at 15% 15%,
      #fffaf2 0,
      transparent 40%
    ),
    linear-gradient(
      135deg,
      #f4ede3,
      #e9d9c7,
      #f8f1e8
    );
}

.hero-content {
  width: 100%;
  max-width: 850px;
  margin: auto;
  animation: heroAppear 1.2s ease both;
}

.eyebrow {
  color: #987353;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 4px;
  line-height: 1.8;
  margin-bottom: 22px;
}

.hero-title {
  display: flex;
  flex-direction: column;
  font-family: 'Playfair Display', serif;
  font-size: clamp(75px, 10vw, 130px);
  font-weight: 400;
  line-height: 1.05;
  color: #49352b;
  letter-spacing: -4px;
}

.hero-title span {
  color: #987353;
  font-style: italic;
}

.title-decoration {
  color: #987353;
  font-size: 28px;
  margin-bottom: 5px;
}

.hero-name {
  margin-top: 25px;
  font-family: 'Playfair Display', serif;
  font-size: 27px;
  color: #49352b;
}

.hero-description {
  max-width: 470px;
  margin: 18px auto 0;
  color: #897562;
  font-size: 13px;
  line-height: 2.1;
}

.hero-decoration {
  position: absolute;
  color: #b69a7d;
  font-size: 48px;
  animation: float 4s ease-in-out infinite;
  pointer-events: none;
}

.decoration-one {
  top: 15%;
  left: 12%;
}

.decoration-two {
  top: 23%;
  right: 14%;
  animation-delay: 1s;
}

.decoration-three {
  bottom: 15%;
  left: 16%;
  animation-delay: 2s;
}

.decoration-four {
  bottom: 20%;
  right: 13%;
  animation-delay: 1.5s;
}

/* =====================================
   4. KUE ULANG TAHUN
===================================== */

.cake-area {
  margin: 65px auto 25px;
  height: 175px;
  display: flex;
  justify-content: center;
  align-items: flex-end;
}

.cake {
  position: relative;
  width: 195px;
  display: flex;
  align-items: center;
  flex-direction: column;
}

.candle {
  position: absolute;
  top: -65px;
  z-index: 3;
  width: 12px;
  height: 60px;
}

.candle-stick {
  width: 100%;
  height: 100%;
  background: repeating-linear-gradient(
    45deg,
    #f4ede3,
    #f4ede3 5px,
    #987353 5px,
    #987353 10px
  );
  border-radius: 4px;
}

.flame {
  position: absolute;
  top: -24px;
  left: 0;
  width: 12px;
  height: 22px;
  border-radius: 50% 50% 40% 40%;
  background: #ffb83e;
  box-shadow: 0 0 18px #ffb83e;
  animation: flicker 0.6s infinite alternate;
}

.cake-top {
  width: 145px;
  height: 25px;
  border-radius: 50%;
  background: #c9a681;
  border: 3px solid #a9825c;
  z-index: 2;
}

.cake-middle {
  width: 145px;
  height: 45px;
  margin-top: -8px;
  background: #987353;
  border-radius: 8px 8px 15px 15px;
  display: flex;
  justify-content: space-around;
  align-items: center;
  color: #f8eee1;
  font-size: 17px;
}

.cake-bottom {
  width: 175px;
  height: 43px;
  margin-top: -4px;
  background: #d8b998;
  border-radius: 8px 8px 15px 15px;
}

.cake-plate {
  width: 195px;
  height: 10px;
  border-radius: 50%;
  background: #795c48;
  margin-top: -1px;
}

/* =====================================
   5. TOMBOL TIUP LILIN
===================================== */

.blow-button {
  border: 1px solid #795c48;
  background: #795c48;
  color: #fffaf2;
  padding: 15px 30px;
  border-radius: 40px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 1px;
  cursor: pointer;
  transition: 0.3s;
}

.blow-button:hover:not(:disabled) {
  background: #49352b;
  transform: translateY(-4px);
  box-shadow: 0 10px 25px #49352b25;
}

.blow-button:disabled {
  cursor: default;
  opacity: 0.85;
}

.wish-message {
  margin-top: 18px;
  color: #795c48;
  font-family: 'Playfair Display', serif;
  font-size: 17px;
  font-style: italic;
  animation: heroAppear 0.7s ease;
}

/* =====================================
   6. SCROLL INDICATOR
===================================== */

.scroll-indicator {
  margin-top: 55px;
  display: flex;
  align-items: center;
  flex-direction: column;
  gap: 12px;
}

.scroll-indicator span {
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 3px;
  color: #795c48;
}

.scroll-line {
  height: 42px;
  width: 1px;
  background: #987353;
  animation: scrollMove 1.5s infinite;
}

/* =====================================
   7. JUDUL SECTION
===================================== */

.section-heading {
  width: 100%;
  text-align: center;
  margin: 0 auto 65px;
}

.section-heading h2 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(36px, 5vw, 60px);
  font-weight: 400;
  color: #49352b;
}

.section-heading h2 span {
  color: #987353;
  font-style: italic;
}

.section-heading > p:last-child {
  font-size: 13px;
  margin-top: 16px;
  color: #897562;
}

/* =====================================
   8. HALAMAN 2 - MEMORIES
===================================== */

.memories {
  background: #f8f3eb;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.photo-grid {
  width: 100%;
  max-width: 1100px;
  margin: auto;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 25px;
}

.polaroid {
  position: relative;
  min-width: 0;
  background: #fffdf8;
  padding: 12px 12px 25px;
  box-shadow: 0 12px 35px #49352b12;
  transform: rotate(-2deg);
  transition: transform 0.4s, box-shadow 0.4s;
}

.polaroid:nth-child(even) {
  transform: rotate(2deg);
}

.polaroid:hover {
  transform: rotate(0) translateY(-10px);
  box-shadow: 0 18px 40px #49352b25;
}

.polaroid-image {
  width: 100%;
  height: 240px;
  overflow: hidden;
  background: #e9d9c7;
}

.polaroid img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s;
}

.polaroid:hover img {
  transform: scale(1.06);
}

.polaroid p {
  text-align: center;
  font-family: 'Playfair Display', serif;
  font-style: italic;
  margin-top: 17px;
  font-size: 13px;
  color: #795c48;
}

.photo-number {
  position: absolute;
  right: 14px;
  bottom: 6px;
  font-size: 8px;
  color: #987353;
}

.memory-footer {
  text-align: center;
  margin-top: 65px;
  font-family: 'Playfair Display', serif;
  font-style: italic;
  color: #795c48;
  font-size: 19px;
}

/* =====================================
   9. HALAMAN 3 - STORY
===================================== */

.story {
  background: #eaddcd;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.story-content {
  width: 100%;
  max-width: 1050px;
  margin: auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 75px;
}

.story-photo {
  width: 100%;
  height: 490px;
  position: relative;
  transform: rotate(-2deg);
}

.story-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border: 12px solid #fffdf8;
  box-shadow: 0 15px 40px #49352b20;
}

.photo-sticker {
  position: absolute;
  right: -20px;
  top: -25px;
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: #fffdf8;
  display: grid;
  place-items: center;
  color: #987353;
  font-size: 30px;
}

.story-letter {
  line-height: 2;
  font-size: 13px;
  color: #796653;
}

.letter-decoration {
  font-family: 'Playfair Display', serif;
  font-size: 21px;
  font-style: italic;
  color: #795c48;
}

.story-letter h3,
.special-letter h3 {
  font-family: 'Playfair Display', serif;
  font-weight: 400;
  font-size: 35px;
  color: #49352b;
  margin: 18px 0;
}

.story-letter p {
  margin-bottom: 20px;
}

.letter-sign {
  margin-top: 30px;
  font-family: 'Playfair Display', serif;
  font-style: italic;
  color: #795c48;
  font-size: 19px;
}

/* =====================================
   10. HALAMAN 4 - SPECIAL MOMENTS
===================================== */

.special {
  background: #f8f3eb;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.special-photos {
  width: 100%;
  max-width: 950px;
  margin: auto;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 30px;
}

.special-photo {
  height: 310px;
  min-width: 0;
  position: relative;
  background: #fffdf8;
  padding: 10px;
  box-shadow: 0 10px 30px #49352b15;
}

.special-photo:nth-child(2) {
  transform: translateY(-20px);
}

.special-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.special-photo span {
  position: absolute;
  right: 18px;
  bottom: 18px;
  background: #fffdf8;
  color: #795c48;
  border-radius: 50%;
  width: 32px;
  height: 32px;
  display: grid;
  place-items: center;
}

.special-letter {
  max-width: 700px;
  width: 100%;
  text-align: center;
  margin: 85px auto 0;
  line-height: 2;
  color: #796653;
  font-size: 13px;
}

.special-letter h3 {
  margin-bottom: 25px;
}

.special-letter > p:not(.eyebrow) {
  margin-bottom: 20px;
}

.special-ending {
  font-family: 'Playfair Display', serif;
  font-style: italic;
  color: #795c48;
  font-size: 19px;
}

/* =====================================
   11. HALAMAN 5 - ENDING
===================================== */

.ending {
  min-height: 100vh;
  min-height: 100svh;
  display: grid;
  place-items: center;
  text-align: center;
  background: linear-gradient(145deg, #e9d9c7, #f8f1e8);
}

.ending-content {
  width: 100%;
  max-width: 650px;
  position: relative;
  z-index: 1;
}

.ending h2 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(48px, 7vw, 80px);
  line-height: 1.2;
  font-weight: 400;
  color: #49352b;
  display: flex;
  flex-direction: column;
}

.ending h2 span {
  color: #987353;
  font-style: italic;
}

.sender-photo {
  width: 165px;
  height: 165px;
  margin: 40px auto 25px;
  border-radius: 50%;
  padding: 7px;
  border: 1px solid #987353;
  background: #fffdf8;
}

.sender-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 50%;
}

.ending-message {
  font-size: 13px;
  line-height: 2;
  max-width: 440px;
  margin: 20px auto;
  color: #796653;
}

.sender-name {
  font-family: 'Playfair Display', serif;
  font-size: 25px;
  font-style: italic;
  color: #795c48;
  margin-top: 30px;
}

.heart-divider {
  color: #987353;
  margin: 35px 0;
  letter-spacing: 5px;
}

.final-wish {
  font-family: 'Playfair Display', serif;
  font-size: 24px;
  color: #49352b;
  font-style: italic;
}

.copyright {
  font-size: 9px;
  letter-spacing: 3px;
  color: #987353;
  margin-top: 70px;
}

.ending-decoration {
  position: absolute;
  top: 10%;
  right: 12%;
  color: #987353;
  font-size: 55px;
  animation: float 4s infinite;
}

.decoration-bottom {
  top: auto;
  right: auto;
  left: 12%;
  bottom: 10%;
  animation-delay: 1s;
}

/* =====================================
   12. SCROLL REVEAL
===================================== */

.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition:
    opacity 0.9s ease,
    transform 0.9s ease;
  transition-delay: var(--delay, 0s);
}

.reveal.show {
  opacity: 1;
  transform: translateY(0);
}

/* =====================================
   13. CONFETTI
===================================== */

.confetti-container {
  position: fixed;
  inset: 0;
  z-index: 100;
  pointer-events: none;
  overflow: hidden;
}

.confetti {
  position: absolute;
  top: -20px;
  width: 9px;
  height: 14px;
  border-radius: 3px;
  animation: confettiFall 5s ease-in forwards;
}

/* =====================================
   14. ANIMASI
===================================== */

@keyframes heroAppear {
  from {
    opacity: 0;
    transform: translateY(35px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }

  50% {
    transform: translateY(-18px);
  }
}

@keyframes flicker {
  from {
    transform: rotate(-8deg) scale(1);
  }

  to {
    transform: rotate(8deg) scale(1.12);
  }
}

@keyframes scrollMove {
  0% {
    transform: scaleY(0.4);
    transform-origin: top;
  }

  50% {
    transform: scaleY(1);
    transform-origin: top;
  }

  100% {
    transform: scaleY(0.4);
    transform-origin: bottom;
  }
}

@keyframes confettiFall {
  to {
    transform: translateY(110vh) rotate(720deg);
    opacity: 0;
  }
}

/* =====================================
   15. TABLET
===================================== */

@media (max-width: 900px) {

  .section-padding {
    padding: 90px 6%;
  }

  .photo-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 22px;
  }

  .story-content {
    grid-template-columns: 1fr;
    gap: 45px;
  }

  .story-photo {
    height: 420px;
    max-width: 500px;
    margin: auto;
  }

  .special-photos {
    gap: 15px;
  }

  .special-photo {
    height: 230px;
  }

  .special-photo:nth-child(2) {
    transform: translateY(-12px);
  }
}

/* =====================================
   16. HANDPHONE
===================================== */

@media (max-width: 550px) {

  .birthday section {
    min-height: 100vh;
  }

  .section-padding {
    padding: 85px 6%;
  }

  .hero {
    padding: 70px 18px;
  }

  .hero-title {
    font-size: clamp(55px, 15vw, 80px);
    letter-spacing: -2px;
  }

  .hero-name {
    font-size: 23px;
  }

  .hero-description {
    padding: 0 12px;
    font-size: 12px;
  }

  .eyebrow {
    font-size: 9px;
    letter-spacing: 2.5px;
  }

  .hero-decoration {
    font-size: 30px;
  }

  .decoration-one {
    left: 6%;
  }

  .decoration-two {
    right: 6%;
  }

  .decoration-three {
    left: 7%;
  }

  .decoration-four {
    right: 7%;
  }

  .cake-area {
    margin-top: 60px;
  }

  .scroll-indicator {
    margin-top: 45px;
  }

  .section-heading {
    margin-bottom: 45px;
  }

  .section-heading h2 {
    font-size: 37px;
  }

  .section-heading > p:last-child {
    font-size: 12px;
  }

  .photo-grid {
    gap: 14px;
  }

  .polaroid {
    padding: 8px 8px 19px;
  }

  .polaroid-image {
    height: 160px;
  }

  .polaroid p {
    font-size: 11px;
  }

  .memory-footer {
    font-size: 16px;
    margin-top: 45px;
  }

  .story-photo {
    height: 330px;
  }

  .story-letter h3,
  .special-letter h3 {
    font-size: 29px;
  }

  .story-letter {
    font-size: 12px;
  }

  .special-photos {
    gap: 9px;
  }

  .special-photo {
    height: 150px;
    padding: 5px;
  }

  .special-photo:nth-child(2) {
    transform: translateY(-10px);
  }

  .special-photo span {
    right: 8px;
    bottom: 8px;
    width: 25px;
    height: 25px;
    font-size: 12px;
  }

  .special-letter {
    margin-top: 60px;
    font-size: 12px;
  }

  .ending h2 {
    font-size: 48px;
  }

  .sender-photo {
    width: 140px;
    height: 140px;
  }

  .ending-message {
    font-size: 12px;
    padding: 0 10px;
  }

  .ending-decoration {
    font-size: 35px;
  }

  .copyright {
    margin-top: 50px;
  }
}

/* =====================================
   17. AKSESIBILITAS
===================================== */

@media (prefers-reduced-motion: reduce) {

  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }

  .reveal {
    opacity: 1;
    transform: none;
  }
}

/* =====================================
   BIRTHDAY OPENING SCREEN
===================================== */

/* Membuat seluruh website abu-abu */
.birthday {
  transition: filter 1.2s ease;
}

.birthday.is-muted {
  filter: grayscale(1) brightness(0.55);
}

/* Layar pembuka */
.intro-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;

  width: 100%;
  height: 100%;
  min-height: 100vh;
  min-height: 100svh;

  display: flex;
  justify-content: center;
  align-items: center;

  padding: 25px;
  overflow: hidden;

  background:
    radial-gradient(
      circle at 50% 40%,
      #6b594c 0%,
      #382d27 75%,
      #241e1a 100%
    );

  color: #f8eee1;
  text-align: center;
}

/* Konten pembuka */
.intro-content {
  position: relative;
  width: 100%;
  max-width: 850px;

  animation: introAppear 1.3s ease both;
}

/* Tulisan kecil */
.intro-eyebrow {
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 5px;
  color: #d0b79b;
  margin-bottom: 28px;

  animation: fadeDown 1s ease both;
}

/* Garis dekorasi */
.intro-line {
  width: 45px;
  height: 1px;
  background: #c6a681;
  margin: 0 auto 30px;
}

/* Judul utama */
.intro-title {
  display: flex;
  flex-direction: column;

  font-family: 'Playfair Display', serif;
  font-size: clamp(65px, 11vw, 125px);
  font-weight: 400;
  line-height: 1.05;
  letter-spacing: -3px;

  color: #fff8ee;

  animation: birthdayTitle 1.5s ease both;
}

.intro-title span {
  color: #c5a17c;
  font-style: italic;
  animation: birthdayGlow 3s ease-in-out infinite;
}

/* Deskripsi */
.intro-description {
  max-width: 430px;
  margin: 28px auto 35px;

  color: #d5c3af;
  font-size: 13px;
  line-height: 2;

  animation: fadeUp 1.5s ease both;
}

/* Tombol */
.intro-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 18px;

  padding: 16px 30px;

  border: 1px solid #c5a17c;
  border-radius: 50px;

  background: #c5a17c;
  color: #30251e;

  font-family: 'DM Sans', sans-serif;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;

  cursor: pointer;
  transition: all 0.35s ease;

  animation: buttonAppear 2s ease both;
}

.intro-button:hover {
  background: transparent;
  color: #fff8ee;
  transform: translateY(-5px);
  box-shadow: 0 10px 35px #c5a17c35;
}

.intro-arrow {
  font-size: 17px;
}

/* Footer */
.intro-footer {
  margin-top: 65px;

  color: #a58b72;
  font-size: 9px;
  letter-spacing: 4px;

  animation: fadeUp 2s ease both;
}

/* Dekorasi */
.intro-decoration {
  position: absolute;
  color: #c5a17c;
  pointer-events: none;

  animation: introFloat 4s ease-in-out infinite;
}

.intro-left {
  top: 5%;
  left: 5%;
  font-size: 55px;
}

.intro-right {
  top: 12%;
  right: 7%;
  font-size: 45px;
  animation-delay: 1s;
}

/* Animasi keluar */
.intro-leave-active {
  transition: opacity 0.9s ease;
}

.intro-leave-to {
  opacity: 0;
}

.intro-overlay.is-closing {
  pointer-events: none;
}

/* =====================================
   KEYFRAMES
===================================== */

@keyframes introAppear {
  from {
    opacity: 0;
    transform: scale(0.94);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes birthdayTitle {
  from {
    opacity: 0;
    transform: translateY(45px);
    letter-spacing: 8px;
  }
  to {
    opacity: 1;
    transform: translateY(0);
    letter-spacing: -3px;
  }
}

@keyframes birthdayGlow {
  0%, 100% {
    text-shadow: 0 0 0 transparent;
  }
  50% {
    text-shadow: 0 0 25px #c5a17c70;
  }
}

@keyframes fadeDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes buttonAppear {
  from {
    opacity: 0;
    transform: translateY(15px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes introFloat {
  0%, 100% {
    transform: translateY(0) rotate(0);
  }
  50% {
    transform: translateY(-18px) rotate(10deg);
  }
}

/* =====================================
   RESPONSIVE OPENING
===================================== */

@media (max-width: 550px) {
  .intro-overlay {
    padding: 20px;
  }

  .intro-title {
    font-size: clamp(60px, 16vw, 82px);
    letter-spacing: -2px;
  }

  .intro-description {
    font-size: 12px;
    padding: 0 15px;
  }

  .intro-eyebrow {
    font-size: 9px;
    letter-spacing: 3px;
  }

  .intro-button {
    padding: 15px 23px;
    font-size: 9px;
  }

  .intro-left {
    font-size: 35px;
  }

  .intro-right {
    font-size: 30px;
  }
}

</style>
