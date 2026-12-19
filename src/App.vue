<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

/* =====================================
   BIRTHDAY ADVENTURE - LITTLE BOY EDITION
===================================== */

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

// Foto-foto tetap memakai lokasi aset dari website sebelumnya.
const fotoKenangan = [
  { src: `${base}images/foto1.jpeg`, caption: 'Little Happy Moments' },
  { src: `${base}images/foto2.jpg`, caption: 'A Day to Remember' },
  { src: `${base}images/foto3.jpg`, caption: 'Big Little Adventures' },
  { src: `${base}images/foto4.jpg`, caption: 'Our Favourite Smile' }
]

const fotoCerita = `${base}images/foto7.jpeg`

const fotoSpesial = [
  `${base}images/foto6.jpg`,
  `${base}images/foto3.jpg`,
  `${base}images/foto4.jpg`
]

const fotoPengirim = `${base}images/animasiii (1).png`

const warnaConfetti = ['#ffffff', '#8ed8ff', '#ffd45e', '#4c9ee8', '#b7e7ff']
const confetti = Array.from({ length: 90 }, (_, i) => ({
  id: i,
  left: `${(i * 37) % 100}%`,
  delay: `${(i % 15) * 0.11}s`,
  duration: `${3.5 + (i % 5) * 0.45}s`,
  color: warnaConfetti[i % warnaConfetti.length],
  shape: i % 3 === 0 ? 'circle' : 'square'
}))

const pesawat = Array.from({ length: 3 }, (_, i) => ({
  id: i,
  top: `${14 + i * 24}%`,
  delay: `${i * 5}s`,
  duration: `${18 + i * 4}s`
}))

let timerConfetti = null
let observer = null

function tiupLilin() {
  if (lilinMati.value) return
  lilinMati.value = true
  confettiAktif.value = true
  timerConfetti = window.setTimeout(() => {
    confettiAktif.value = false
  }, 6500)
}

onMounted(() => {
  if (!('IntersectionObserver' in window)) {
    document.querySelectorAll('.reveal').forEach(el => el.classList.add('show'))
    return
  }

  observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('show')
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.12 })

  document.querySelectorAll('.reveal').forEach(el => observer.observe(el))
})

onUnmounted(() => {
  observer?.disconnect()
  clearTimeout(timerConfetti)
})
</script>

<template>
  <main class="birthday" :class="{ 'is-muted': !introDibuka }">
    <!-- CONFETTI -->
    <div v-if="confettiAktif" class="confetti-container">
      <span
        v-for="item in confetti"
        :key="item.id"
        class="confetti"
        :class="item.shape"
        :style="{
          left: item.left,
          animationDelay: item.delay,
          animationDuration: item.duration,
          backgroundColor: item.color
        }"
      ></span>
    </div>

    <!-- ANIMASI LANGIT YANG TERUS BERGERAK -->
    <div class="sky-traffic" aria-hidden="true">
      <div
        v-for="plane in pesawat"
        :key="plane.id"
        class="flying-plane"
        :style="{
          top: plane.top,
          animationDelay: plane.delay,
          animationDuration: plane.duration
        }"
      >✈️</div>
      <div class="floating-cloud cloud-one">☁️</div>
      <div class="floating-cloud cloud-two">☁️</div>
      <div class="floating-cloud cloud-three">☁️</div>
    </div>

    <!-- HALAMAN 1: HERO -->
    <section class="hero" id="home">
      <div class="hero-stars" aria-hidden="true">
        <span>✦</span><span>✧</span><span>★</span><span>✦</span><span>✧</span>
      </div>

      <div class="hero-top-label">
        <span class="label-star">★</span>
        TODAY IS YOUR SPECIAL DAY
        <span class="label-star">★</span>
      </div>

      <div class="hero-content">
        <div class="adventure-badge">🚀 LET'S HAVE AN ADVENTURE! 🚀</div>

        <h1 class="hero-title">
          HAPPY
          <span>BIRTHDAY!</span>
        </h1>

        <div class="name-ribbon">
          <span>🎉</span>
          <p>{{ nama }}</p>
          <span>🎉</span>
        </div>

        <p class="hero-description">
          Hari ini waktunya bermain, tertawa, dan menciptakan petualangan seru!
          Semoga setiap harimu penuh kebahagiaan, keberanian, dan keajaiban.
        </p>

        <!-- KUE DAN LILIN -->
        <div class="cake-area">
          <div class="cake-sparkles">✨</div>
          <div class="cake">
            <div class="candles">
              <div class="candle">
                <div v-if="!lilinMati" class="flame"></div>
                <div class="candle-stick"></div>
              </div>
              <div class="candle candle-two">
                <div v-if="!lilinMati" class="flame"></div>
                <div class="candle-stick"></div>
              </div>
              <div class="candle candle-three">
                <div v-if="!lilinMati" class="flame"></div>
                <div class="candle-stick"></div>
              </div>
            </div>
            <div class="cake-top"><span>★</span><span>●</span><span>★</span></div>
            <div class="cake-middle"><span>🍬</span><span>💙</span><span>🍬</span></div>
            <div class="cake-bottom"></div>
            <div class="cake-plate"></div>
          </div>
        </div>

        <button class="blow-button" @click="tiupLilin" :disabled="lilinMati">
          {{ lilinMati ? '🎉 MAKE A WISH, LITTLE CHAMP! 🎉' : '🕯️ TIUP LILINNYA SEKARANG!' }}
        </button>
        <p v-if="lilinMati" class="wish-message">
          Yeay! Semoga semua doa dan impianmu menjadi kenyataan! ⭐
        </p>

        <div class="hero-bottom-note">
          <span>⬇</span> SCROLL DOWN FOR MORE FUN <span>⬇</span>
        </div>
      </div>

      <div class="road-scene" aria-hidden="true">
        <div class="road-line"></div>
        <div class="road-car car-one">🏎️</div>
        <div class="road-car car-two">🚙</div>
      </div>
      <div class="hero-balloon balloon-one">🎈</div>
      <div class="hero-balloon balloon-two">🎈</div>
      <div class="hero-balloon balloon-three">🎈</div>
    </section>

    <!-- HALAMAN 2: FOTO KENANGAN -->
    <section class="memories section-padding" id="memories">
      <div class="section-heading reveal">
        <p class="eyebrow">📸 SNAPSHOTS OF HAPPINESS</p>
        <h2>Our Little <span>Adventures!</span></h2>
        <p>Setiap foto punya cerita dan senyum yang istimewa.</p>
      </div>

      <div class="photo-grid">
        <div
          v-for="(photo, index) in fotoKenangan"
          :key="photo.src"
          class="polaroid reveal"
          :style="{ '--delay': `${index * 0.15}s` }"
        >
          <div class="polaroid-tape"></div>
          <div class="polaroid-image">
            <img :src="photo.src" :alt="photo.caption" loading="lazy" />
          </div>
          <p>{{ photo.caption }}</p>
          <span class="photo-number">ADVENTURE 0{{ index + 1 }}</span>
        </div>
      </div>

      <div class="memory-footer reveal">
        <span>⭐</span> Growing up is one big adventure! <span>⭐</span>
      </div>
      <div class="memory-vehicle" aria-hidden="true">🚂 💨</div>
    </section>

    <!-- HALAMAN 3: CERITA -->
    <section class="story section-padding" id="story">
      <div class="section-heading reveal">
        <p class="eyebrow">💌 A SPECIAL MESSAGE</p>
        <h2>Hey, Little <span>Champion!</span></h2>
        <p>Pesan penuh cinta untuk jagoan yang sedang bertambah usia.</p>
      </div>

      <div class="story-content">
        <div class="story-photo reveal">
          <img :src="fotoCerita" alt="A special birthday memory" loading="lazy" />
          <div class="photo-sticker">⭐</div>
          <div class="photo-caption">A little star is growing!</div>
        </div>

        <div class="story-letter reveal">
          <span class="letter-decoration">Dear {{ nama }},</span>
          <h3>Selamat ulang tahun, jagoan kecil! 🎂</h3>
          <p>
            Hari ini adalah hari yang sangat spesial karena ada seorang anak hebat
            yang sedang merayakan ulang tahunnya. Semoga selalu sehat, tumbuh menjadi
            anak yang ceria, pintar, berani, dan penuh rasa ingin tahu.
          </p>
          <p>
            Teruslah bermain, belajar, tertawa, dan menjelajahi dunia. Jangan takut
            mencoba hal baru, karena banyak petualangan seru yang menunggumu di luar sana.
          </p>
          <p>
            Semoga langkah kecilmu selalu dipenuhi kebahagiaan, dikelilingi orang-orang
            baik, dan setiap impian indahmu satu per satu menjadi nyata. Terus bersinar,
            little superstar!
          </p>
          <div class="letter-sign">Big hugs & lots of love! 💙</div>
        </div>
      </div>
      <div class="story-plane" aria-hidden="true">🛩️</div>
    </section>

    <!-- HALAMAN 4: FOTO SPESIAL -->
    <section class="special section-padding" id="special">
      <div class="section-heading reveal">
        <p class="eyebrow">🌟 THREE SPECIAL MOMENTS</p>
        <h2>Little Things, <span>Big Smiles!</span></h2>
        <p>Momen-momen kecil yang akan selalu jadi kenangan besar.</p>
      </div>

      <div class="special-photos">
        <div
          v-for="(photo, index) in fotoSpesial"
          :key="photo"
          class="special-photo reveal"
          :style="{ '--delay': `${index * 0.2}s` }"
        >
          <img :src="photo" :alt="`Special birthday memory ${index + 1}`" loading="lazy" />
          <span>★ 0{{ index + 1 }}</span>
        </div>
      </div>

      <div class="special-letter reveal">
        <div class="mini-clouds">☁️　☁️　☁️</div>
        <p class="eyebrow">A WISH FOR YOUR NEXT ADVENTURE</p>
        <h3>Dream Big, Little Hero!</h3>
        <p>
          Semoga tahun ini membawa lebih banyak permainan seru, teman-teman baru,
          tawa yang tidak ada habisnya, dan pengalaman yang menyenangkan.
        </p>
        <p>
          Jadilah anak yang selalu berani bermimpi, baik hati kepada sesama,
          dan tidak pernah berhenti belajar hal-hal baru.
        </p>
        <p class="special-ending">The world is waiting for your magic! 🚀</p>
      </div>
      <div class="special-rocket" aria-hidden="true">🚀</div>
    </section>

    <!-- HALAMAN 5: PENUTUP -->
    <section class="ending section-padding" id="ending">
      <div class="ending-sky" aria-hidden="true">
        <span>⭐</span><span>✦</span><span>☁️</span><span>★</span><span>✧</span>
      </div>

      <div class="ending-content reveal">
        <p class="eyebrow">🎈 THE ADVENTURE CONTINUES...</p>
        <h2>
          With Love,
          <span>From Me 💙</span>
        </h2>

        <div class="sender-photo">
          <img :src="fotoPengirim" alt="Photo from the sender" loading="lazy" />
        </div>

        <p class="ending-message">
          Halaman penuh warna ini dibuat dengan sepenuh hati, khusus untuk merayakan
          hari istimewamu. Terima kasih sudah hadir membawa banyak senyum dan kebahagiaan.
          Tumbuhlah sehat, bahagia, dan jadilah jagoan yang membanggakan!
        </p>

        <p class="sender-name">{{ pengirim }}</p>
        <div class="heart-divider">⭐ ───────── 💙 ───────── ⭐</div>
        <p class="final-wish">HAPPY BIRTHDAY, LITTLE CHAMPION!</p>
        <div class="ending-icons">✈️　🚗　🎂　🎈　🚀</div>
        <p class="copyright">MADE WITH LOVE · JUST FOR YOU</p>
      </div>
      <div class="ending-car" aria-hidden="true">🏎️</div>
    </section>
  </main>

  <!-- LAYAR PEMBUKA -->
  <Transition name="intro">
    <div
      v-if="!introDibuka"
      class="intro-overlay"
      :class="{ 'is-closing': introMenutup }"
    >
      <div class="intro-cloud intro-cloud-left">☁️</div>
      <div class="intro-cloud intro-cloud-right">☁️</div>
      <div class="intro-plane">✈️</div>
      <div class="intro-content">
        <div class="intro-badge">🎉 A SPECIAL MISSION 🎉</div>
        <p class="intro-eyebrow">ATTENTION, LITTLE SUPERSTAR!</p>
        <h1 class="intro-title">
          READY?
          <span>LET'S CELEBRATE!</span>
        </h1>
        <p class="intro-description">
          Ada kejutan seru yang sudah menunggumu.
          Siapkan senyum terbaikmu dan mari mulai petualangan ulang tahun!
        </p>
        <button class="intro-button" @click="bukaSurprise">
          <span>OPEN YOUR SURPRISE</span>
          <span class="intro-arrow">🚀</span>
        </button>
        <p class="intro-footer">★ YOUR BIRTHDAY ADVENTURE STARTS HERE ★</p>
      </div>
      <div class="intro-road">🏎️ ━━━━━━━━━━━━━━━━━━━━━ 🚙</div>
    </div>
  </Transition>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Baloo+2:wght@400;500;600;700;800&family=Nunito:wght@400;500;600;700;800;900&display=swap');

:root {
  --navy: #12345b;
  --blue: #247ac4;
  --sky: #8ed8ff;
  --pale: #eaf8ff;
  --yellow: #ffd45e;
  --ink: #173653;
}

*, *::before, *::after { box-sizing: border-box; }

html {
  width: 100%;
  min-width: 320px;
  margin: 0;
  padding: 0;
  scroll-behavior: smooth;
  overflow-x: hidden;
}

body {
  width: 100%;
  min-width: 320px;
  min-height: 100vh;
  margin: 0 !important;
  padding: 0 !important;
  overflow-x: hidden;
  font-family: 'Nunito', sans-serif;
  color: var(--ink);
  background: #eaf8ff;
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

button { font-family: inherit; }
img { display: block; max-width: 100%; }

.birthday {
  position: relative;
  display: block;
  width: 100%;
  max-width: 100%;
  min-width: 0;
  min-height: 100vh;
  margin: 0;
  padding: 0;
  overflow: hidden;
  transition: filter 1s ease;
}

.birthday.is-muted { filter: brightness(.52) saturate(.7); }
.birthday section { position: relative; width: 100%; min-height: 100vh; margin: 0; }
.section-padding { padding: 105px max(7%, calc((100vw - 1180px) / 2)); }

/* Langit, awan, dan pesawat */
.sky-traffic { position: absolute; inset: 0; overflow: hidden; pointer-events: none; z-index: 4; }
.flying-plane {
  position: absolute;
  left: -100px;
  font-size: clamp(25px, 3vw, 42px);
  filter: drop-shadow(0 7px 5px #174b7720);
  animation: planeFly 20s linear infinite;
}
.floating-cloud { position: absolute; opacity: .65; font-size: 55px; animation: cloudDrift 32s linear infinite; }
.cloud-one { top: 8%; left: -100px; }
.cloud-two { top: 48%; right: -100px; animation-duration: 39s; animation-direction: reverse; }
.cloud-three { top: 78%; left: -130px; font-size: 38px; animation-duration: 44s; }

/* HERO */
.hero {
  position: relative;
  min-height: 100vh;
  min-height: 100svh;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 85px 20px 120px;
  text-align: center;
  background:
    radial-gradient(circle at 50% 30%, #ffffff 0, #ffffff90 25%, transparent 55%),
    linear-gradient(180deg, #8ed8ff 0%, #d9f3ff 57%, #f5fbff 100%);
  isolation: isolate;
}

.hero-content { position: relative; z-index: 5; width: 100%; max-width: 900px; margin: auto; animation: heroEnter 1s ease both; }
.hero-top-label, .hero-bottom-note { color: #28618f; font-size: 10px; font-weight: 900; letter-spacing: 3px; }
.label-star { color: #f3ad19; padding: 0 8px; }
.adventure-badge {
  display: inline-block;
  margin: 27px 0 16px;
  padding: 9px 18px;
  border: 2px dashed #5ba7d9;
  border-radius: 30px;
  background: #ffffffb8;
  color: #28618f;
  font-size: 11px;
  font-weight: 900;
  letter-spacing: 1px;
  animation: badgeBounce 2.5s ease-in-out infinite;
}

.hero-title {
  display: flex;
  flex-direction: column;
  margin: 0;
  color: var(--navy);
  font-family: 'Baloo 2', cursive;
  font-size: clamp(70px, 12vw, 140px);
  font-weight: 800;
  line-height: .82;
  letter-spacing: -3px;
  text-shadow: 0 7px 0 #ffffff, 0 12px 22px #276a9b20;
}
.hero-title span { color: #2385cc; text-shadow: 0 6px 0 #ffffff, 0 12px 22px #276a9b25; }

.name-ribbon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 13px;
  max-width: 95%;
  margin: 29px auto 0;
  padding: 10px 23px;
  border-radius: 50px;
  background: var(--yellow);
  box-shadow: 0 6px 0 #e9ad31, 0 12px 22px #225b8420;
  transform: none;
}
.name-ribbon p { margin: 0; color: #173653; font-family: 'Baloo 2', cursive; font-size: clamp(16px, 2.5vw, 24px); font-weight: 800; }
.hero-description { max-width: 520px; margin: 23px auto 0; color: #315b7d; font-size: 14px; line-height: 1.9; font-weight: 700; }

/* Kue */
.cake-area { height: 175px; margin: 12px auto 5px; display: flex; align-items: flex-end; justify-content: center; }
.cake { position: relative; width: 205px; display: flex; align-items: center; flex-direction: column; filter: drop-shadow(0 10px 8px #174a7520); }
.candles { position: absolute; top: -55px; z-index: 4; display: flex; align-items: flex-end; gap: 22px; }
.candle { position: relative; width: 12px; height: 49px; }
.candle-stick { width: 100%; height: 100%; border: 1px solid #ffffff; border-radius: 4px; background: repeating-linear-gradient(45deg, #ffffff 0 5px, #3d9cdd 5px 10px); }
.flame { position: absolute; top: -22px; left: 1px; width: 11px; height: 20px; border-radius: 50% 50% 40% 40%; background: #ffb52e; box-shadow: 0 0 15px #ffb52e, 0 0 28px #ffdc77; transform-origin: bottom; animation: flicker .55s ease-in-out infinite alternate; }
.candle-two { height: 57px; }
.candle-three { height: 45px; }
.cake-top { z-index: 2; display: flex; justify-content: space-around; align-items: center; width: 155px; height: 28px; border: 3px solid #ffffff; border-radius: 50%; background: #7cc9f5; color: #fff; font-size: 15px; }
.cake-middle { display: flex; justify-content: space-around; align-items: center; width: 155px; height: 44px; margin-top: -7px; border-radius: 8px 8px 14px 14px; background: #2f8dcc; font-size: 17px; }
.cake-bottom { width: 185px; height: 42px; margin-top: -3px; border: 3px solid #ffffff; border-radius: 8px 8px 15px 15px; background: linear-gradient(90deg, #ffd66b, #ffedaa, #ffd66b); }
.cake-plate { width: 205px; height: 11px; margin-top: -1px; border-radius: 50%; background: #23669c; }
.cake-sparkles { position: absolute; margin-top: -105px; font-size: 26px; animation: twinkle 1.2s infinite alternate; }

.blow-button {
  border: 0;
  border-radius: 50px;
  padding: 15px 26px;
  background: linear-gradient(135deg, #ffcf4e, #ffad35);
  color: #173653;
  box-shadow: 0 6px 0 #d88c21, 0 12px 25px #225b8430;
  font-size: 12px;
  font-weight: 900;
  letter-spacing: .5px;
  cursor: pointer;
  transition: transform .25s, box-shadow .25s;
}
.blow-button:hover:not(:disabled) { transform: translateY(-4px) scale(1.03); box-shadow: 0 10px 0 #d88c21, 0 16px 28px #225b8430; }
.blow-button:disabled { opacity: .9; cursor: default; }
.wish-message { margin: 15px auto 0; color: #176da9; font-size: 14px; font-weight: 900; animation: heroEnter .5s ease both; }
.hero-bottom-note { margin-top: 32px; font-size: 9px; }
.hero-bottom-note span { color: #e7a72b; padding: 0 8px; animation: arrowBounce 1s infinite; }

.hero-stars span { position: absolute; z-index: 1; color: #ffffff; text-shadow: 0 2px 8px #398cc2; animation: twinkle 1.8s infinite alternate; }
.hero-stars span:nth-child(1) { top: 17%; left: 12%; font-size: 38px; }
.hero-stars span:nth-child(2) { top: 30%; right: 13%; font-size: 28px; animation-delay: .4s; }
.hero-stars span:nth-child(3) { bottom: 18%; left: 9%; font-size: 30px; animation-delay: .8s; }
.hero-stars span:nth-child(4) { bottom: 30%; right: 10%; font-size: 40px; animation-delay: 1s; }
.hero-stars span:nth-child(5) { top: 12%; right: 30%; font-size: 20px; animation-delay: .3s; }

.hero-balloon { position: absolute; z-index: 2; bottom: 17%; font-size: 45px; animation: balloonFloat 4s ease-in-out infinite; }
.balloon-one { left: 7%; }
.balloon-two { right: 7%; animation-delay: 1s; }
.balloon-three { left: 18%; bottom: 35%; font-size: 28px; animation-delay: 2s; }

.road-scene { position: absolute; right: 0; bottom: 0; left: 0; height: 57px; overflow: hidden; background: #315b78; border-top: 7px solid #ffffff; }
.road-line { position: absolute; top: 23px; left: 0; width: 200%; border-top: 4px dashed #ffffff; animation: roadMove 1.2s linear infinite; }
.road-car {
  position: absolute;
  z-index: 2;
  top: -23px;
  font-size: 42px;
  transform: scaleX(-1);
  animation: carDrive 12s linear infinite;
}

.car-two {
  top: -14px;
  font-size: 33px;
  transform: scaleX(-1);
  animation-duration: 17s;
  animation-delay: -6s;
}

/* Heading */
.section-heading { width: 100%; text-align: center; margin: 0 auto 60px; }
.eyebrow { margin: 0 0 15px; color: #3688bd; font-size: 10px; font-weight: 900; letter-spacing: 3px; }
.section-heading h2 { margin: 0; color: var(--navy); font-family: 'Baloo 2', cursive; font-size: clamp(39px, 5vw, 62px); font-weight: 800; line-height: 1.1; }
.section-heading h2 span { color: #2789ce; }
.section-heading > p:last-child { margin-top: 15px; color: #63819a; font-size: 13px; font-weight: 700; }

/* Memories */
.memories { display: flex; flex-direction: column; justify-content: center; background: linear-gradient(180deg, #f5fbff, #dff3ff); }
.photo-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 25px; width: 100%; max-width: 1100px; margin: auto; }
.polaroid { position: relative; min-width: 0; padding: 12px 12px 25px; border: 1px solid #d5edfb; border-radius: 8px; background: #ffffff; box-shadow: 0 13px 30px #174e7515; transform: none; transition: transform .35s, box-shadow .35s; }
.polaroid:nth-child(even) { transform: none; }
.polaroid:hover { z-index: 2; transform: rotate(0) translateY(-9px); box-shadow: 0 20px 35px #174e7525; }
.polaroid-tape { position: absolute; z-index: 2; top: -9px; left: 38%; width: 65px; height: 19px; background: #ffdb75b8; transform: rotate(-5deg); }
.polaroid-image { width: 100%; height: 235px; overflow: hidden; border-radius: 4px; background: #c9eaff; }
.polaroid img { width: 100%; height: 100%; object-fit: cover; transition: transform .5s; }
.polaroid:hover img { transform: scale(1.07); }
.polaroid p { margin: 15px 0 8px; color: #245d87; text-align: center; font-family: 'Baloo 2', cursive; font-size: 15px; font-weight: 800; }
.photo-number { display: block; color: #80a8c4; text-align: center; font-size: 8px; font-weight: 900; letter-spacing: 2px; }
.memory-footer { margin-top: 55px; color: #276c9d; text-align: center; font-family: 'Baloo 2', cursive; font-size: 22px; font-weight: 800; }
.memory-footer span { color: #f3b52c; }
.memory-vehicle {
  position: relative;
  width: max-content;
  margin: 30px auto 0;
  font-size: 36px;
  animation: trainMove 7s linear infinite;
}
/* Story */
.story { display: flex; flex-direction: column; justify-content: center; background: linear-gradient(140deg, #d6f0ff, #f4fbff); }
.story-content { display: grid; grid-template-columns: 1fr 1fr; align-items: center; gap: 70px; width: 100%; max-width: 1050px; margin: auto; }
.story-photo { position: relative; height: 490px; transform: none; }
.story-photo img { width: 100%; height: 100%; object-fit: cover; border: 12px solid #ffffff; border-radius: 13px; box-shadow: 0 18px 40px #174e7520; }
.photo-sticker { position: absolute; top: -23px; right: -22px; display: grid; width: 62px; height: 62px; place-items: center; border: 5px solid #fff; border-radius: 50%; background: var(--yellow); color: #1c6091; font-size: 28px; }
.photo-caption { position: absolute; right: 15px; bottom: 15px; padding: 7px 13px; border-radius: 20px; background: #ffffffdf; color: #1b5e8e; font-size: 10px; font-weight: 900; }
.story-letter { color: #456984; font-size: 13px; line-height: 2; }
.letter-decoration { color: #2378b2; font-family: 'Baloo 2', cursive; font-size: 23px; font-weight: 800; }
.story-letter h3, .special-letter h3 { margin: 15px 0 18px; color: var(--navy); font-family: 'Baloo 2', cursive; font-size: 34px; line-height: 1.2; }
.story-letter p { margin-bottom: 18px; }
.letter-sign { margin-top: 25px; color: #267bb5; font-family: 'Baloo 2', cursive; font-size: 21px; font-weight: 800; }
.story-plane { position: absolute; top: 12%; right: 5%; font-size: 43px; animation: planeWiggle 3s ease-in-out infinite; }

/* Special */
.special { display: flex; flex-direction: column; justify-content: center; background: #f5fbff; }
.special-photos { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 28px; width: 100%; max-width: 950px; margin: auto; }
.special-photo { position: relative; min-width: 0; height: 310px; padding: 10px; border: 1px solid #d5edfb; border-radius: 10px; background: #fff; box-shadow: 0 12px 30px #174e7515; }
.special-photo:nth-child(2) { transform: translateY(0); }
.special-photo:nth-child(1) { transform: none; }
.special-photo img { width: 100%; height: 100%; border-radius: 5px; object-fit: cover; }
.special-photo span { position: absolute; right: 17px; bottom: 17px; padding: 7px 11px; border-radius: 20px; background: var(--yellow); color: #173653; font-size: 10px; font-weight: 900; }
.special-letter { width: 100%; max-width: 700px; margin: 75px auto 0; color: #52728a; text-align: center; font-size: 13px; line-height: 2; }
.special-letter h3 { margin-bottom: 20px; }
.special-letter > p:not(.eyebrow) { margin-bottom: 15px; }
.special-ending { color: #267bb5; font-family: 'Baloo 2', cursive; font-size: 20px; font-weight: 800; }
.mini-clouds { margin-bottom: 15px; font-size: 25px; }
.special-rocket { position: absolute; right: 8%; bottom: 8%; font-size: 42px; animation: rocketFloat 3s ease-in-out infinite; }

/* Ending */
.ending { display: grid; min-height: 100vh; min-height: 100svh; place-items: center; background: linear-gradient(145deg, #b7e7ff, #e9f8ff 55%, #c8edff); text-align: center; }
.ending-content { position: relative; z-index: 2; width: 100%; max-width: 650px; }
.ending h2 { display: flex; flex-direction: column; margin: 0; color: var(--navy); font-family: 'Baloo 2', cursive; font-size: clamp(48px, 7vw, 82px); font-weight: 800; line-height: 1.05; }
.ending h2 span { color: #2789ce; }
.sender-photo { width: 165px; height: 165px; margin: 35px auto 25px; padding: 7px; border: 5px solid #ffffff; border-radius: 50%; background: var(--yellow); box-shadow: 0 10px 25px #174e7520; }
.sender-photo img { width: 100%; height: 100%; border-radius: 50%; object-fit: cover; }
.ending-message { max-width: 470px; margin: 20px auto; color: #456984; font-size: 13px; font-weight: 700; line-height: 2; }
.sender-name { margin-top: 25px; color: #247ab5; font-family: 'Baloo 2', cursive; font-size: 25px; font-weight: 800; }
.heart-divider { margin: 30px 0; color: #247ab5; letter-spacing: 3px; }
.final-wish { color: var(--navy); font-family: 'Baloo 2', cursive; font-size: 23px; font-weight: 900; }
.ending-icons { margin-top: 22px; font-size: 26px; animation: iconBob 2s ease-in-out infinite; }
.copyright { margin-top: 50px; color: #5487a8; font-size: 9px; font-weight: 900; letter-spacing: 3px; }
.ending-sky span { position: absolute; color: #ffffff; font-size: 35px; animation: twinkle 1.8s infinite alternate; }
.ending-sky span:nth-child(1) { top: 12%; left: 12%; }
.ending-sky span:nth-child(2) { top: 23%; right: 13%; animation-delay: .4s; }
.ending-sky span:nth-child(3) { bottom: 13%; left: 10%; }
.ending-sky span:nth-child(4) { bottom: 22%; right: 10%; animation-delay: .7s; }
.ending-sky span:nth-child(5) { top: 50%; left: 5%; animation-delay: 1s; }
.ending-car {
  position: absolute;
  bottom: 4%;
  left: -80px;
  font-size: 45px;
  transform: scaleX(-1);
  animation: carDrive 14s linear infinite;
}

/* Scroll reveal and confetti */
.reveal { opacity: 0; transform: translateY(38px); transition: opacity .85s ease, transform .85s ease; transition-delay: var(--delay, 0s); }
.reveal.show { opacity: 1; transform: translateY(0); }
.confetti-container { position: fixed; inset: 0; z-index: 10000; overflow: hidden; pointer-events: none; }
.confetti { position: absolute; top: -20px; width: 9px; height: 14px; animation: confettiFall 5s ease-in forwards; }
.confetti.circle { border-radius: 50%; width: 10px; height: 10px; }

/* Opening screen */
.intro-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  min-height: 100svh;
  width: 100%;
  max-width: 100%;
  padding: 25px;
  overflow: hidden;
  background:
    radial-gradient(circle at 50% 35%, #3f9bd2 0%, transparent 42%),
    linear-gradient(145deg, #12345b, #155d91 60%, #0d2d50);
  color: #ffffff;
  text-align: center;
}
.intro-content { position: relative; z-index: 2; width: min(100%, 850px); max-width: 850px; margin-inline: auto; animation: heroEnter 1s ease both; }
.intro-badge { display: inline-block; padding: 9px 16px; border: 1px dashed #ffffff9c; border-radius: 30px; background: #ffffff18; color: #ffe18b; font-size: 10px; font-weight: 900; letter-spacing: 2px; }

.intro-eyebrow { margin: 10px 0 18px; color: #aee2ff; font-size: 10px; font-weight: 900; letter-spacing: 4px; }
.intro-title { display: flex; flex-direction: column; margin: 0; color: #ffffff; font-family: 'Baloo 2', cursive; font-size: clamp(53px, 10vw, 112px); font-weight: 800; line-height: .95; text-shadow: 0 6px 0 #0a2b4a; }
.intro-title span { color: #ffdb68; }
.intro-description { max-width: 440px; margin: 24px auto 30px; color: #d8efff; font-size: 13px; font-weight: 700; line-height: 1.9; }
.intro-button { display: inline-flex; align-items: center; justify-content: center; gap: 17px; padding: 16px 28px; border: 0; border-radius: 50px; background: linear-gradient(135deg, #ffdf70, #ffb83e); color: #173653; box-shadow: 0 6px 0 #c98622, 0 12px 30px #001c3530; font-size: 11px; font-weight: 900; letter-spacing: 1.5px; cursor: pointer; transition: transform .25s, box-shadow .25s; }
.intro-button:hover { transform: translateY(-5px) scale(1.03); box-shadow: 0 11px 0 #c98622, 0 18px 35px #001c3530; }
.intro-arrow { font-size: 19px; }
.intro-footer { margin-top: 48px; color: #9bc9e8; font-size: 9px; font-weight: 900; letter-spacing: 3px; }
.intro-cloud { position: absolute; opacity: .75; font-size: 75px; animation: cloudDrift 25s linear infinite; }
.intro-cloud-left { top: 12%; left: -100px; }
.intro-cloud-right { right: -110px; bottom: 18%; animation-duration: 30s; animation-direction: reverse; }
.intro-plane { position: absolute; top: 18%; left: -90px; font-size: 45px; animation: planeFly 16s linear infinite; }
.intro-road { position: absolute; right: 0; bottom: 5%; left: 0; color: #ffffffa8; font-size: 24px; white-space: nowrap; animation: roadMove 7s linear infinite; }
.intro-leave-active { transition: opacity .9s ease, transform .9s ease; }
.intro-leave-to { opacity: 0; transform: scale(1.08); }
.intro-overlay.is-closing { pointer-events: none; }

/* Animations */
@keyframes heroEnter { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
@keyframes planeFly { from { transform: translateX(-120px) translateY(0) rotate(-4deg); } 50% { transform: translateX(55vw) translateY(-25px) rotate(2deg); } to { transform: translateX(calc(100vw + 150px)) translateY(0) rotate(-3deg); } }
@keyframes cloudDrift { from { transform: translateX(-10vw); } to { transform: translateX(calc(100vw + 200px)); } }
@keyframes kidHop { 0%, 100% { transform: translateX(-50%) translateY(0) rotate(-2deg); } 50% { transform: translateX(-50%) translateY(-13px) rotate(2deg); } }
@keyframes wave { 0%, 100% { transform: rotate(-22deg); } 50% { transform: rotate(25deg); } }
@keyframes badgeBounce { 0%, 100% { transform: translateY(0) rotate(-1deg); } 50% { transform: translateY(-5px) rotate(1deg); } }
@keyframes flicker { from { transform: rotate(-8deg) scale(1); } to { transform: rotate(8deg) scale(1.12); } }
@keyframes balloonFloat { 0%, 100% { transform: translateY(0) rotate(-5deg); } 50% { transform: translateY(-22px) rotate(6deg); } }
@keyframes twinkle { from { opacity: .45; transform: scale(.8) rotate(-10deg); } to { opacity: 1; transform: scale(1.15) rotate(12deg); } }
@keyframes arrowBounce { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(5px); } }
@keyframes roadMove { from { transform: translateX(0); } to { transform: translateX(-50%); } }
@keyframes carDrive { from { left: -110px; } to { left: calc(100% + 110px); } }
@keyframes speechFloat { 0%, 100% { translate: 0 0; } 50% { translate: 0 -6px; } }
@keyframes trainMove {
  from {
    transform: translateX(-45vw) scaleX(-1);
  }
  to {
    transform: translateX(45vw) scaleX(-1);
  }
}
@keyframes planeWiggle { 0%, 100% { transform: translate(0, 0) rotate(-8deg); } 50% { transform: translate(-25px, 12px) rotate(8deg); } }
@keyframes rocketFloat { 0%, 100% { transform: translateY(0) rotate(-8deg); } 50% { transform: translateY(-22px) rotate(8deg); } }
@keyframes iconBob { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-7px); } }
@keyframes confettiFall { to { transform: translateY(110vh) rotate(720deg); opacity: 0; } }

/* Tablet */
@media (max-width: 900px) {
  .section-padding { padding: 85px 6%; }
  .photo-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 22px; }
  .story-content { grid-template-columns: 1fr; gap: 40px; }
  .story-photo { height: 420px; max-width: 500px; width: 100%; margin: auto; }
  .story-letter { max-width: 650px; margin: auto; }
  .special-photos { gap: 15px; }
  .special-photo { height: 240px; }
}

/* Handphone */
@media (max-width: 550px) {
  .birthday section { min-height: 100vh; }
  .section-padding { padding: 78px 6%; }
  .hero { padding: 65px 15px 95px; }
  .hero-title { font-size: clamp(62px, 17vw, 86px); letter-spacing: -2px; }
  .hero-top-label { font-size: 8px; letter-spacing: 1.7px; }
  .adventure-badge { font-size: 9px; padding: 8px 12px; }
  .name-ribbon { gap: 7px; padding: 8px 13px; }
  .name-ribbon p { font-size: 15px; }
  .hero-description { max-width: 350px; padding: 0 8px; font-size: 12px; }
   .boy-adventure { transform: scale(.82); margin-top: 8px; margin-bottom: -18px; }
  .cake-area { margin-top: 3px; }
  .hero-stars span:nth-child(1) { left: 4%; }
  .hero-stars span:nth-child(2) { right: 4%; }
  .hero-stars span:nth-child(3) { left: 3%; }
  .hero-stars span:nth-child(4) { right: 3%; }
  .hero-balloon { font-size: 30px; }
  .balloon-one { left: 2%; }
  .balloon-two { right: 2%; }
  .blow-button { max-width: 95%; padding: 14px 17px; font-size: 10px; }
  .hero-bottom-note { font-size: 8px; letter-spacing: 1.5px; }
  .section-heading { margin-bottom: 42px; }
  .section-heading h2 { font-size: 39px; }
  .section-heading > p:last-child { font-size: 12px; }
  .photo-grid { gap: 14px; }
  .polaroid { padding: 8px 8px 17px; }
  .polaroid-image { height: 155px; }
  .polaroid p { font-size: 12px; }
  .photo-number { font-size: 7px; letter-spacing: 1px; }
  .memory-footer { margin-top: 40px; font-size: 17px; }
  .story-photo { height: 330px; }
  .story-letter h3, .special-letter h3 { font-size: 29px; }
  .story-letter { font-size: 12px; }
  .special-photos { gap: 8px; }
  .special-photo { height: 150px; padding: 5px; }
  .special-photo:nth-child(2) { transform: translateY(0); }
  .special-photo span { right: 7px; bottom: 7px; padding: 5px 7px; font-size: 8px; }
  .special-letter { margin-top: 55px; font-size: 12px; }
  .special-ending { font-size: 17px; }
  .ending h2 { font-size: 49px; }
  .sender-photo { width: 140px; height: 140px; }
  .ending-message { padding: 0 8px; font-size: 12px; }
  .final-wish { font-size: 19px; }
  .copyright { margin-top: 38px; }
  .intro-title { font-size: clamp(48px, 14vw, 72px); }
  .intro-description { padding: 0 10px; font-size: 12px; }
  .intro-eyebrow { font-size: 8px; letter-spacing: 2px; }
  .intro-button { padding: 15px 20px; font-size: 9px; }
  .intro-cloud { font-size: 45px; }
  .intro-plane { font-size: 30px; }
  .intro-road { font-size: 16px; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
  .reveal { opacity: 1; transform: none; }
}
</style>
