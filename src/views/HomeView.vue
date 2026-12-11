<template>
  <main class="stage">
    <div class="sky" aria-hidden="true">
      <span class="star s1"></span>
      <span class="star s2"></span>
      <span class="star s3"></span>
      <span class="star s4"></span>
      <span class="star s5"></span>
      <span class="star s6"></span>
    </div>

    <article class="card">
      <figure class="photo">
        <img :src="photo" alt="Picnic en la viña, entre parras y mantas">
      </figure>

      <section class="panel">
        <p class="kicker">Gift Card</p>

        <p class="dedicate">
          <span class="for">Para</span>
          <span
            ref="recipient"
            class="who"
            contenteditable="true"
            spellcheck="false"
            role="textbox"
            aria-label="Nombre de quien recibe la gift card"
            @keydown.enter.prevent
            @input="saveRecipient"
          ></span>
        </p>

        <p class="wish">Esta Navidad,</p>
        <h1>quiero regalarte una experiencia diferente...</h1>
        <p v-if="experienceName" class="name">{{ experienceName }}</p>

        <p class="detail">
          Un tour para dos personas, en MUJER ANDINA WINES, con degustación guiada por la enóloga fundadora de la viña.
        </p>

        <p class="sign">
          <span class="for">De</span>
          <span
            ref="sender"
            class="who"
            contenteditable="true"
            spellcheck="false"
            role="textbox"
            aria-label="Nombre de quien regala la gift card"
            @keydown.enter.prevent
            @input="saveSender"
          ></span>
        </p>
      </section>

      <div class="identity">
        <p class="motto">
          Los Andes son nuestra inspiración.<br>
          Las burbujas y el vino nuestra mayor motivación
        </p>
        <p class="about">
          Viña boutique familiar del Valle del Maipo, fundada en 2012 en Champa, Paine, especializada en espumantes de método tradicional con uvas orgánicas y en vinos de autor de cuatro terroirs chilenos. Dirigida por su enóloga fundadora, Andrea Jure Duarte. Reconocida como Mejor Viña Emergente en los Premios Enoturismo Chile de Corfo y por guías nacionales e internacionales. Empresa de capital mayoritariamente femenino certificada por Women Owned International.
        </p>
        <img class="seal" :src="seal" alt="Mujer Andina Wines">
      </div>

      <footer class="foot">
        <p class="place-line">
          <span class="address">Camino Aculeo Km 2,5, sector Mansel · Champa, Paine</span>
          <span class="routes">
            Cómo llegar
            <a
              href="https://www.google.com/maps/dir/?api=1&destination=Mujer%20Andina%20Wines%20Champa%20Paine"
              target="_blank"
              rel="noopener"
            >Google Maps</a>
            <a
              href="https://www.waze.com/ul?q=Mujer%20Andina%20Wines%20Champa&navigate=yes"
              target="_blank"
              rel="noopener"
            >Waze</a>
          </span>
        </p>

        <a
          class="wa"
          href="https://wa.me/56996450950?text=Hola%2C%20me%20regalaron%20una%20Gift%20Card%20de%20Mujer%20Andina%20Wines%20y%20quisiera%20coordinar%20la%20visita."
          target="_blank"
          rel="noopener"
        >
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M12.04 2C6.58 2 2.15 6.4 2.15 11.83c0 1.74.46 3.44 1.34 4.94L2 22l5.39-1.4a10.1 10.1 0 0 0 4.65 1.12h.01c5.46 0 9.89-4.4 9.89-9.83C21.94 6.4 17.5 2 12.04 2zm5.76 14.12c-.24.68-1.4 1.3-1.94 1.38-.5.08-1.12.11-1.81-.11-.41-.14-.95-.31-1.64-.61-2.89-1.25-4.77-4.16-4.91-4.35-.14-.19-1.16-1.54-1.16-2.94s.73-2.08 1-2.37c.26-.28.57-.35.76-.35h.55c.17 0 .41-.07.64.49.24.58.82 2 .89 2.15.07.14.12.31.02.5-.1.19-.14.31-.28.48-.14.17-.3.37-.42.5-.14.14-.28.29-.12.56.16.28.72 1.18 1.54 1.91 1.06.94 1.95 1.23 2.23 1.37.28.14.44.12.6-.07.17-.19.7-.81.88-1.09.19-.28.37-.23.62-.14.26.09 1.62.76 1.9.9.28.14.46.21.53.33.07.12.07.68-.17 1.36z"/>
          </svg>
          Comunícate aquí para coordinar tu visita durante enero
        </a>
      </footer>
    </article>
  </main>
</template>

<script>
import seal from '@/assets/logo-maw-blanco.png'

export default {
  name: 'HomeView',
  data() {
    return {
      seal,
      photo: `${process.env.BASE_URL}enoturismo.jpg`,
      experienceName: ''
    }
  },
  mounted() {
    const params = new URLSearchParams(window.location.search)
    const name = params.get('para')
    const from = params.get('de')
    if (name) this.$refs.recipient.textContent = name
    if (from) this.$refs.sender.textContent = from
  },
  methods: {
    saveRecipient(event) {
      this.saveField('para', event)
    },
    saveSender(event) {
      this.saveField('de', event)
    },
    saveField(key, event) {
      const value = event.target.textContent.replace(/\s+/g, ' ').trim()
      const url = new URL(window.location.href)
      if (value) url.searchParams.set(key, value)
      else url.searchParams.delete(key)
      window.history.replaceState(null, '', url)
    }
  }
}
</script>

<style scoped>
.stage {
  min-height: 100vh;
  min-height: 100dvh;
  display: grid;
  place-items: center;
  position: relative;
  padding: 28px 20px 48px;
  overflow: hidden;
  background:
    radial-gradient(circle at 12% 8%, rgba(232, 201, 138, 0.22), transparent 22%),
    radial-gradient(circle at 88% 18%, rgba(255, 244, 214, 0.14), transparent 18%),
    radial-gradient(circle at 70% 92%, rgba(232, 201, 138, 0.12), transparent 24%),
    linear-gradient(180deg, #1c4a36 0%, #143528 42%, #0e291f 100%);
}

.sky {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.star {
  position: absolute;
  width: 8px;
  height: 8px;
  background: #e7c98a;
  transform: rotate(45deg);
  filter: drop-shadow(0 0 4px rgba(231, 201, 138, 0.9));
}

.star::before,
.star::after {
  content: "";
  position: absolute;
  left: 50%;
  top: 50%;
  background: #f8e7c0;
  transform: translate(-50%, -50%);
}

.star::before {
  width: 1px;
  height: 220%;
}

.star::after {
  width: 220%;
  height: 1px;
}

.s1 { top: 46%; left: 5%; }
.s2 { top: 12%; right: 10%; width: 6px; height: 6px; }
.s3 { bottom: 14%; left: 12%; width: 6px; height: 6px; }
.s4 { top: 38%; left: 4%; width: 5px; height: 5px; }
.s5 { bottom: 22%; right: 18%; }
.s6 { top: 18%; left: 48%; width: 5px; height: 5px; }

.card {
  position: relative;
  z-index: 1;
  width: min(1040px, 100%);
  display: grid;
  grid-template-columns: 1.25fr 0.85fr;
  align-items: start;
  column-gap: 8px;
  background: transparent;
}

.photo {
  grid-column: 1;
  grid-row: 1;
  margin: 0;
  display: flex;
  flex-direction: column;
}

.photo img {
  width: 100%;
  height: auto;
  display: block;
  -webkit-mask-image:
    linear-gradient(to right, transparent 0%, #000 12%, #000 52%, transparent 98%),
    linear-gradient(to bottom, transparent 0%, #000 12%, #000 88%, transparent 100%);
  -webkit-mask-composite: source-in;
  mask-image:
    linear-gradient(to right, transparent 0%, #000 12%, #000 52%, transparent 98%),
    linear-gradient(to bottom, transparent 0%, #000 12%, #000 88%, transparent 100%);
  mask-composite: intersect;
}

.panel {
  grid-column: 2;
  grid-row: 1 / span 2;
  align-self: start;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  text-align: left;
  margin-top: 0;
  padding: 12px 8px 12px 0;
  color: #f4f7f1;
  background: transparent;
}

.seal {
  position: absolute;
  left: 0;
  top: calc(100% + 4px);
  width: 108px;
  height: auto;
  margin: 0;
  mix-blend-mode: screen;
}

.kicker {
  margin: 0 0 14px;
  font-family: "Raleway", sans-serif;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.42em;
  text-transform: uppercase;
  color: #e4c98a;
}

.dedicate {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin: 0 0 46px;
}

.for {
  font-family: "Great Vibes", cursive;
  font-size: clamp(28px, 2.6vw, 34px);
  font-weight: 400;
  line-height: 1;
  letter-spacing: 0;
  color: #f3e6c4;
}

.who {
  min-width: 12ch;
  min-height: 1.2em;
  font-family: "Cormorant Garamond", serif;
  font-style: italic;
  font-size: clamp(22px, 2vw, 26px);
  line-height: 1.15;
  color: #f4f7f1;
  outline: none;
  border-bottom: 1px solid rgba(228, 201, 138, 0.45);
}

.who:empty::before {
  content: "el nombre";
  color: rgba(244, 247, 241, 0.35);
}

.sign .who:empty::before {
  content: "tu nombre";
}

.sign {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin: 28px 0 0;
}

.wish {
  margin: 0;
  font-family: "Great Vibes", cursive;
  font-size: clamp(40px, 4vw, 52px);
  line-height: 0.9;
  color: #f3e6c4;
}

h1 {
  margin: 8px 0 0;
  max-width: 16ch;
  font-family: "Cormorant Garamond", serif;
  font-weight: 500;
  font-style: italic;
  font-size: clamp(26px, 2.6vw, 34px);
  line-height: 1.15;
}

.name {
  margin: 10px 0 0;
  font-family: "Cormorant Garamond", serif;
  font-style: italic;
  font-size: 20px;
  color: #e4c98a;
}

.detail {
  margin: 16px 0 0;
  max-width: 32ch;
  font-family: "Raleway", sans-serif;
  font-size: 13px;
  font-weight: 300;
  line-height: 1.55;
  color: rgba(244, 247, 241, 0.82);
}

.address {
  margin: 0;
  font-family: "Raleway", sans-serif;
  font-size: 10px;
  font-weight: 400;
  letter-spacing: 0.08em;
  line-height: 1.5;
  text-transform: uppercase;
  color: rgba(244, 247, 241, 0.55);
}

.foot {
  grid-column: 1 / -1;
  grid-row: 3;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
  margin-top: 4px;
  padding: 0 12px 8px;
  text-align: center;
}

.identity {
  position: relative;
  grid-column: 1;
  grid-row: 2;
  margin-top: 4px;
  padding: 0 10% 0 7%;
  text-align: left;
}

.motto {
  margin: 0;
  font-family: "Cormorant Garamond", serif;
  font-style: italic;
  font-size: clamp(18px, 2vw, 22px);
  line-height: 1.35;
  color: #f3e6c4;
}

.about {
  display: none;
  margin: 10px 0 0;
  font-family: "Raleway", sans-serif;
  font-size: 11px;
  font-weight: 300;
  line-height: 1.6;
  color: rgba(244, 247, 241, 0.62);
}

.place-line {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 8px 16px;
  margin: 0;
}

.routes {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin: 0;
  font-family: "Raleway", sans-serif;
  font-size: 10px;
  font-weight: 400;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(244, 247, 241, 0.5);
}

.routes a {
  color: #f3e6c4;
  text-decoration: none;
  border-bottom: 1px solid rgba(228, 201, 138, 0.45);
}

.wa {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin: 10px 0 0;
  max-width: none;
  font-family: "Raleway", sans-serif;
  font-size: 12px;
  font-weight: 400;
  font-style: italic;
  line-height: 1.4;
  color: rgba(244, 247, 241, 0.86);
  text-decoration: none;
}

.wa svg {
  width: 16px;
  height: 16px;
  flex: none;
  fill: #25d366;
}

@media (max-width: 1199px) {
  .stage {
    padding: 18px 16px 220px;
  }

  .card {
    position: static;
    grid-template-columns: 1fr;
    row-gap: 0;
  }

  .seal {
    position: absolute;
    left: 50%;
    top: auto;
    bottom: 24px;
    width: 132px;
    margin: 0;
    transform: translateX(-50%);
  }

  .photo,
  .panel,
  .identity,
  .foot {
    grid-column: 1;
  }

  .photo { grid-row: 1; }
  .panel {
    grid-column: 1;
    grid-row: 2;
    justify-self: center;
    align-self: start;
    align-items: center;
    text-align: center;
    width: min(34rem, 100%);
    padding: 12px 28px 16px;
  }
  .identity { grid-row: 3; }
  .foot { grid-row: 4; }

  .dedicate,
  .sign {
    justify-content: center;
  }

  .panel h1,
  .detail,
  .name {
    margin-left: auto;
    margin-right: auto;
  }

  .identity {
    position: static;
    margin-top: 18px;
    padding: 0 22px;
  }
}

@media (max-width: 800px) {
  .s5 {
    top: 38%;
    right: 8%;
    bottom: auto;
  }

  .stage {
    padding: 18px 8px 200px;
  }

  .seal {
    width: 108px;
    bottom: 22px;
  }

  .photo img {
    -webkit-mask-image:
      linear-gradient(to bottom, transparent 0%, #000 14%, #000 64%, transparent 100%),
      linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
    mask-image:
      linear-gradient(to bottom, transparent 0%, #000 14%, #000 64%, transparent 100%),
      linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
  }

  .panel {
    align-items: flex-start;
    justify-self: start;
    align-self: start;
    justify-content: flex-start;
    text-align: left;
    width: auto;
    padding: 4px 22px 12px;
  }

  .dedicate,
  .sign {
    justify-content: flex-start;
  }

  .wish {
    font-size: 42px;
  }
}
</style>
