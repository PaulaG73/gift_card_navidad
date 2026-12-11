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
      <div class="column">
      <figure class="photo">
        <img :src="photo" alt="Picnic en la viña, entre parras y mantas">
      </figure>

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

        <div class="wa-block">
          <p class="wa-note">Comunícate aquí para coordinar tu visita durante el mes de enero</p>
          <div class="wa-links">
            <a
              class="wa"
              href="https://wa.me/56996450950?text=Hola%2C%20me%20regalaron%20una%20Gift%20Card%20de%20Mujer%20Andina%20Wines%20y%20quisiera%20coordinar%20la%20visita."
              target="_blank"
              rel="noopener"
            >
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M12.04 2C6.58 2 2.15 6.4 2.15 11.83c0 1.74.46 3.44 1.34 4.94L2 22l5.39-1.4a10.1 10.1 0 0 0 4.65 1.12h.01c5.46 0 9.89-4.4 9.89-9.83C21.94 6.4 17.5 2 12.04 2zm5.76 14.12c-.24.68-1.4 1.3-1.94 1.38-.5.08-1.12.11-1.81-.11-.41-.14-.95-.31-1.64-.61-2.89-1.25-4.77-4.16-4.91-4.35-.14-.19-1.16-1.54-1.16-2.94s.73-2.08 1-2.37c.26-.28.57-.35.76-.35h.55c.17 0 .41-.07.64.49.24.58.82 2 .89 2.15.07.14.12.31.02.5-.1.19-.14.31-.28.48-.14.17-.3.37-.42.5-.14.14-.28.29-.12.56.16.28.72 1.18 1.54 1.91 1.06.94 1.95 1.23 2.23 1.37.28.14.44.12.6-.07.17-.19.7-.81.88-1.09.19-.28.37-.23.62-.14.26.09 1.62.76 1.9.9.28.14.46.21.53.33.07.12.07.68-.17 1.36z"/>
              </svg>
              +56 9 9645 0950
            </a>
            <a
              class="wa"
              href="https://wa.me/56998241579?text=Hola%2C%20me%20regalaron%20una%20Gift%20Card%20de%20Mujer%20Andina%20Wines%20y%20quisiera%20coordinar%20la%20visita."
              target="_blank"
              rel="noopener"
            >
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M12.04 2C6.58 2 2.15 6.4 2.15 11.83c0 1.74.46 3.44 1.34 4.94L2 22l5.39-1.4a10.1 10.1 0 0 0 4.65 1.12h.01c5.46 0 9.89-4.4 9.89-9.83C21.94 6.4 17.5 2 12.04 2zm5.76 14.12c-.24.68-1.4 1.3-1.94 1.38-.5.08-1.12.11-1.81-.11-.41-.14-.95-.31-1.64-.61-2.89-1.25-4.77-4.16-4.91-4.35-.14-.19-1.16-1.54-1.16-2.94s.73-2.08 1-2.37c.26-.28.57-.35.76-.35h.55c.17 0 .41-.07.64.49.24.58.82 2 .89 2.15.07.14.12.31.02.5-.1.19-.14.31-.28.48-.14.17-.3.37-.42.5-.14.14-.28.29-.12.56.16.28.72 1.18 1.54 1.91 1.06.94 1.95 1.23 2.23 1.37.28.14.44.12.6-.07.17-.19.7-.81.88-1.09.19-.28.37-.23.62-.14.26.09 1.62.76 1.9.9.28.14.46.21.53.33.07.12.07.68-.17 1.36z"/>
              </svg>
              +56 9 9824 1579
            </a>
          </div>
        </div>
      </footer>
      </div>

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
          Un tour con degustación guiada de cuatro galardonados espumantes y vinos de autor en viña Mujer Andina Wines, reconocida como Mejor Viña Emergente en los Premios Enoturismo Chile de Corfo y por guías nacionales e internacionales. Empresa certificada por Women Owned International.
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
        <p class="greeting">
          Feliz Navidad!
          <span class="glitter" aria-hidden="true">
            <span class="bit b1"></span>
            <span class="bit b2"></span>
            <span class="bit b3"></span>
            <span class="bit ray b4"></span>
            <span class="bit b5"></span>
            <span class="bit ray b6"></span>
            <span class="bit b7"></span>
            <span class="bit b8"></span>
          </span>
        </p>
      </section>

      <div class="identity">
        <p class="motto">
          Los Andes nuestra inspiración,<br>
          las burbujas y el vino nuestra mayor motivación.
        </p>
        <p class="about">
          Viña boutique familiar del Valle del Maipo, fundada en 2012 en Champa, Paine, especializada en espumantes de método tradicional con uvas orgánicas y en vinos de autor de cuatro terroirs chilenos. Dirigida por su enóloga fundadora, Andrea Jure Duarte. Reconocida como Mejor Viña Emergente en los Premios Enoturismo Chile de Corfo y por guías nacionales e internacionales. Empresa de capital mayoritariamente femenino certificada por Women Owned International.
        </p>
        <img class="seal" :src="seal" alt="Mujer Andina Wines">
        <p class="social">
          <a
            class="icon ig"
            href="https://www.instagram.com/mujerandinawines/"
            target="_blank"
            rel="noopener"
            aria-label="Instagram de Mujer Andina Wines"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <defs>
                <linearGradient id="ig-brand" x1="2" y1="22" x2="22" y2="2" gradientUnits="userSpaceOnUse">
                  <stop offset="0" stop-color="#fccc63"/>
                  <stop offset="0.35" stop-color="#f77737"/>
                  <stop offset="0.65" stop-color="#e1306c"/>
                  <stop offset="1" stop-color="#833ab4"/>
                </linearGradient>
              </defs>
              <rect x="3.2" y="3.2" width="17.6" height="17.6" rx="5" fill="none" stroke="url(#ig-brand)" stroke-width="1.7"/>
              <circle cx="12" cy="12" r="4" fill="none" stroke="url(#ig-brand)" stroke-width="1.7"/>
              <circle cx="17.3" cy="6.7" r="1" fill="url(#ig-brand)" stroke="none"/>
            </svg>
          </a>
          <a
            class="site"
            href="https://www.mujerandinawines.cl/"
            target="_blank"
            rel="noopener"
          >www.mujerandinawines.cl</a>
          <a
            class="icon fb"
            href="https://www.facebook.com/mujerandinawines"
            target="_blank"
            rel="noopener"
            aria-label="Facebook de Mujer Andina Wines"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M14.2 8.5V6.9c0-.7.2-1.2 1.3-1.2H17V3.1h-2c-2.5 0-3.6 1.2-3.6 3.4v2H9.2v2.7h2.2V21h3.2v-9.8h2.2l.3-2.7h-2.9z"/>
            </svg>
          </a>
        </p>
      </div>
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

.column {
  grid-column: 1;
  grid-row: 1;
  align-self: stretch;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  min-width: 0;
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
  grid-row: 1;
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
  position: static;
  width: 136px;
  height: auto;
  margin: 4px 0 -24px;
  mix-blend-mode: screen;
}

.social {
  position: static;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 18px;
  margin: 0;
  color: #f3e6c4;
}

.social .icon {
  display: flex;
  flex: none;
  color: inherit;
  text-decoration: none;
}

.social svg {
  width: 28px;
  height: 28px;
  display: block;
}

.social .fb svg {
  fill: #1877f2;
}

.site {
  font-family: "Raleway", sans-serif;
  font-size: 18px;
  font-weight: 400;
  letter-spacing: 0.02em;
  line-height: 1;
  color: inherit;
  text-decoration: none;
  white-space: nowrap;
  border-bottom: 1px solid rgba(228, 201, 138, 0.45);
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

.greeting {
  display: block;
  position: relative;
  width: fit-content;
  margin: 18px 0 0;
  font-family: "Great Vibes", cursive;
  font-size: 42px;
  line-height: 1;
  color: #7c1c2a;
  -webkit-text-stroke: 1.05px #7c1c2a;
  paint-order: stroke fill;
}

.glitter {
  position: absolute;
  inset: -8px -2px 0;
  pointer-events: none;
}

.bit {
  position: absolute;
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: #f8e7c0;
  box-shadow: 0 0 5px rgba(248, 231, 192, 0.95);
  animation: glitter 1.8s ease-in-out infinite;
}

.bit.ray {
  border-radius: 0;
  background: #e7c98a;
  transform: rotate(45deg);
}

.bit.ray::before,
.bit.ray::after {
  content: "";
  position: absolute;
  left: 50%;
  top: 50%;
  background: #f8e7c0;
  transform: translate(-50%, -50%);
}

.bit.ray::before {
  width: 1px;
  height: 220%;
}

.bit.ray::after {
  width: 220%;
  height: 1px;
}

.b1 { top: 6%; left: 12%; animation-delay: 0s; }
.b2 { top: 62%; left: 28%; width: 2px; height: 2px; animation-delay: 0.4s; }
.b3 { top: 18%; left: 46%; animation-delay: 0.9s; }
.b4 { top: 8%; left: 64%; width: 4px; height: 4px; animation-delay: 0.2s; }
.b5 { top: 70%; left: 58%; width: 2px; height: 2px; animation-delay: 1.2s; }
.b6 { top: 28%; left: 84%; width: 4px; height: 4px; animation-delay: 0.7s; }
.b7 { top: 48%; left: 94%; animation-delay: 1.5s; }
.b8 { top: 78%; left: 40%; width: 2px; height: 2px; animation-delay: 0.5s; }

@keyframes glitter {
  0%, 100% { opacity: 0.2; }
  50% { opacity: 1; }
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
  font-size: 12px;
  font-weight: 400;
  letter-spacing: 0.06em;
  line-height: 1.5;
  text-transform: uppercase;
  color: rgba(244, 247, 241, 0.55);
}

.foot {
  grid-column: 1;
  grid-row: 2;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  width: 100%;
  gap: 14px;
  margin-top: auto;
  margin-bottom: auto;
  padding: 0 8% 0 0;
  text-align: left;
}

.identity {
  position: relative;
  grid-column: 1 / -1;
  grid-row: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 28px;
  padding: 0;
  text-align: center;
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
  justify-content: flex-start;
  gap: 8px 16px;
  margin: 0;
}

.routes {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 10px;
  margin: 0;
  font-family: "Raleway", sans-serif;
  font-size: 12px;
  font-weight: 400;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: rgba(244, 247, 241, 0.5);
}

.routes a {
  color: #f3e6c4;
  text-decoration: none;
  border-bottom: 1px solid rgba(228, 201, 138, 0.45);
}

.wa-block {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  margin: 10px 0 0;
}

.wa-note {
  margin: 0;
  max-width: 28ch;
  font-family: "Raleway", sans-serif;
  font-size: 14px;
  font-weight: 400;
  font-style: italic;
  line-height: 1.4;
  color: rgba(244, 247, 241, 0.86);
}

.wa-links {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 6px;
}

.wa {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 10px;
  margin: 0;
  max-width: none;
  font-family: "Raleway", sans-serif;
  font-size: 14px;
  font-weight: 400;
  font-style: normal;
  letter-spacing: 0.02em;
  line-height: 1.4;
  color: rgba(244, 247, 241, 0.86);
  text-decoration: none;
}

.wa svg {
  width: 34px;
  height: 34px;
  flex: none;
  fill: #25d366;
}

@media (max-width: 1199px) {
  .stage {
    padding: 18px 16px 292px;
  }

  .greeting {
    font-size: 40px;
  }

  .column {
    display: contents;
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
    bottom: 28px;
    width: 160px;
    margin: 0;
    transform: translateX(-50%);
  }

  .social {
    position: absolute;
    left: 50%;
    top: auto;
    bottom: 26px;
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
  .foot {
    grid-row: 4;
    align-items: center;
    margin-top: 4px;
    margin-bottom: 0;
    padding: 0 12px 8px;
    text-align: center;
  }

  .place-line,
  .routes,
  .wa,
  .wa-block,
  .wa-links {
    align-items: center;
    justify-content: center;
  }

  .wa-note {
    max-width: 34ch;
  }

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
    margin-top: 0;
    padding: 0;
  }

  .motto {
    position: absolute;
    left: 50%;
    right: auto;
    width: min(28rem, calc(100% - 48px));
    bottom: 178px;
    transform: translateX(-50%);
    text-align: center;
  }
}

@media (max-width: 800px) {
  .s3 {
    top: auto;
    left: 18px;
    bottom: 40px;
  }

  .s5 {
    top: 38%;
    right: 8%;
    bottom: auto;
  }

  .stage {
    padding: 18px 8px 240px;
  }

  .motto {
    left: 20px;
    right: 20px;
    width: auto;
    bottom: 150px;
    transform: none;
  }

  .seal {
    width: 132px;
    bottom: 26px;
  }

  .social {
    bottom: 18px;
  }

  .photo img {
    -webkit-mask-image:
      linear-gradient(to bottom, transparent 0%, #000 14%, #000 64%, transparent 100%),
      linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
    mask-image:
      linear-gradient(to bottom, transparent 0%, #000 14%, #000 64%, transparent 100%),
      linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
  }

  .wish {
    font-size: 42px;
  }
}

@media (max-width: 700px) {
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

  .greeting {
    font-size: 48px;
    color: #a83248;
    -webkit-text-stroke: 0.4px #8e2a3c;
    text-shadow: 0 1px 1px rgba(40, 8, 12, 0.45);
  }
}
</style>
