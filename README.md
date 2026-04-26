[index.html](https://github.com/user-attachments/files/27105495/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RISC — CHAT LIVE</title>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800;900&family=Share+Tech+Mono&display=swap" rel="stylesheet">
<link href="https://fonts.cdnfonts.com/css/vcr-osd-mono" rel="stylesheet">
<script src="https://unpkg.com/react@18.3.1/umd/react.development.js" integrity="sha384-hD6/rw4ppMLGNu3tX5cjIb+uRZ7UkRJ6BPkLpg4hAu/6onKUg4lLsHAs9EBPT82L" crossorigin="anonymous"></script>
<script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js" integrity="sha384-u6aeetuaXnQ38mYT8rp6sbXaQe3NL9t+IBXmnYxwkUI2Hw4bsp2Wvmx4yRQF1uAm" crossorigin="anonymous"></script>
<script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js" integrity="sha384-m08KidiNqLdpJqLq95G/LEi8Qvjl/xUYll3QILypMoQ65QorJ9Lvtp2RXYGBFj1y" crossorigin="anonymous"></script>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { width: 100%; height: 100%; background: #000; overflow: hidden; }
  #root { width: 100%; height: 100%; }

  @keyframes scrollDates {
    0% { transform: translateX(0); }
    100% { transform: translateX(-50%); }
  }
  @keyframes scrollDatesReverse {
    0% { transform: translateX(0); }
    100% { transform: translateX(-50%); }
  }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(12px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes blink {
    0%, 100% { opacity: 1; }
    50% { opacity: 0; }
  }
  @keyframes scanline {
    0% { transform: translateY(-100%); }
    100% { transform: translateY(100vh); }
  }
  @keyframes glitch {
    0% { clip-path: inset(0 0 98% 0); transform: translateX(-4px); }
    10% { clip-path: inset(40% 0 50% 0); transform: translateX(4px); }
    20% { clip-path: inset(80% 0 10% 0); transform: translateX(-2px); }
    30% { clip-path: inset(20% 0 70% 0); transform: translateX(2px); }
    40% { clip-path: inset(60% 0 30% 0); transform: translateX(-4px); }
    50% { clip-path: inset(0 0 98% 0); transform: translateX(0); }
    100% { clip-path: inset(0 0 98% 0); transform: translateX(0); }
  }
  @keyframes pulse-reticle {
    0%, 100% { opacity: 0.15; transform: scale(1); }
    50% { opacity: 0.3; transform: scale(1.05); }
  }

  .bg-dates {
    position: fixed;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
    z-index: 0;
  }
  .dates-col {
    position: absolute;
    left: 0;
    display: flex;
    flex-direction: row;
    flex-wrap: nowrap;
    align-items: center;
    white-space: nowrap;
    font-family: 'VCR OSD Mono', 'Share Tech Mono', monospace;
    font-weight: 400;
    color: #fff;
    text-transform: uppercase;
    letter-spacing: 0.08em;
  }
  .dates-col.col1 { top: 5%; font-size: clamp(13px, 1.6vw, 20px); animation: scrollDates 160s linear infinite; opacity: 0.22; }
  .dates-col.col2 { top: 14%; font-size: clamp(11px, 1.2vw, 15px); animation: scrollDates 220s linear infinite; opacity: 0.10; animation-delay: -30s; }
  .dates-col.col3 { top: 23%; font-size: clamp(15px, 2vw, 24px); animation: scrollDates 140s linear infinite; animation-delay: -60s; opacity: 0.28; }
  .dates-col.col4 { top: 32%; font-size: clamp(11px, 1.2vw, 15px); animation: scrollDates 190s linear infinite; opacity: 0.08; animation-delay: -20s; }
  .dates-col.col5 { top: 41%; font-size: clamp(13px, 1.6vw, 20px); animation: scrollDates 170s linear infinite; animation-delay: -80s; opacity: 0.18; }
  .dates-col.col6 { top: 50%; font-size: clamp(10px, 1vw, 13px); animation: scrollDates 250s linear infinite; opacity: 0.06; animation-delay: -10s; }
  .dates-col.col7 { top: 59%; font-size: clamp(14px, 1.8vw, 22px); animation: scrollDates 180s linear infinite; opacity: 0.20; animation-delay: -45s; }
  .dates-col.col8 { top: 68%; font-size: clamp(10px, 1.1vw, 14px); animation: scrollDates 200s linear infinite; opacity: 0.09; animation-delay: -70s; }
  .dates-col.col9 { top: 77%; font-size: clamp(13px, 1.6vw, 20px); animation: scrollDates 155s linear infinite; opacity: 0.24; animation-delay: -15s; }
  .dates-col.col10 { top: 86%; font-size: clamp(11px, 1.3vw, 16px); animation: scrollDates 240s linear infinite; opacity: 0.07; animation-delay: -55s; }
  .dates-col.col11 { top: 93%; font-size: clamp(12px, 1.5vw, 18px); animation: scrollDates 175s linear infinite; opacity: 0.15; animation-delay: -35s; }

  .scanline {
    position: fixed;
    left: 0; right: 0;
    height: 2px;
    background: linear-gradient(transparent, rgba(255,255,255,0.04), transparent);
    animation: scanline 6s linear infinite;
    pointer-events: none;
    z-index: 1;
  }

  .reticle-bg {
    position: fixed;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    pointer-events: none;
    z-index: 0;
    animation: pulse-reticle 4s ease-in-out infinite;
  }
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel">
const { useState, useEffect, useRef } = React;

const DATES = [
  "7/3/26 LLEIDA — ORFEÓ LLEIDATÀ",
  "14/3/26 HOSPITALET — LETS FESTIVAL",
  "18/7/26 BARCELONA — SÓNAR FESTIVAL",
  "8/8/26 BARCELONA — BRUNCH ELECTRONIK FESTIVAL",
  "26/9/26 — TBA",
  "MORE TO COME",
];

const DATES_LINE = DATES.join("    ·    ");

// Fake pre-seeded messages
const SEED_MESSAGES = [
  { id: 1, user: "xXSniper99Xx", msg: "aquest shooter és una puta obra mestra", lang: "ca", time: 0 },
  { id: 2, user: "mercè_fan_bcn", msg: "the soundtrack hits different when you're in the zone 🎯", lang: "en", time: 1200 },
  { id: 3, user: "lleidater_brutal", msg: "tío el nivel 3 es imposible jaja me han matao 47 veces", lang: "es", time: 3000 },
  { id: 4, user: "electro_sniper", msg: "the hitbox on that boss is insane, took me forever", lang: "en", time: 5500 },
  { id: 5, user: "gamer_montana", msg: "la música de fons és perfecta per jugar de nit", lang: "ca", time: 7000 },
  { id: 6, user: "nightcrawler_X", msg: "alguien más esperando el concierto de barcelona??", lang: "es", time: 9000 },
  { id: 7, user: "sector_7_ghost", msg: "bro the map design is CRAZY, where do i find the hidden route", lang: "en", time: 11000 },
  { id: 8, user: "risc_addict", msg: "el gameplay és molt diferent a tot el que he jugat", lang: "ca", time: 13500 },
  { id: 9, user: "mercè_stan", msg: "los efectos de sonido me recuerdan al show en directo, brutal", lang: "es", time: 16000 },
  { id: 10, user: "underground_B", msg: "who else found the easter egg on stage 2?", lang: "en", time: 18000 },
  { id: 11, user: "gamer_tarragona", msg: "fa temps que no havia jugat res tan adictiu", lang: "ca", time: 20500 },
  { id: 12, user: "D4RKN3SS", msg: "el modo online está muy roto aún pero es adictivo", lang: "es", time: 23000 },
  { id: 13, user: "pixel_bruixa", msg: "waiting for the sonar show, this game is the perfect warmup", lang: "en", time: 25000 },
  { id: 14, user: "carxofa_99", msg: "el personatge principal és una bèstia total", lang: "ca", time: 27500 },
  { id: 15, user: "festivaler_bcn", msg: "alguien más tiene el tema final en bucle en spotify?", lang: "es", time: 30000 },
  { id: 16, user: "L4SER_VIBES", msg: "just unlocked the final weapon, the design is insane", lang: "en", time: 32000 },
  { id: 17, user: "riot_girl_08", msg: "cada nivell té una estètica diferent, molt treballat tot", lang: "ca", time: 34500 },
  { id: 18, user: "toxic_reactor", msg: "el storytelling es minimalista pero te engancha", lang: "es", time: 37000 },
];

// Recurring fake messages for ongoing simulation
const RECURRING_MESSAGES = [
  { user: "x_nomad_x", msg: "just joined, someone explain what's happening lol", lang: "en" },
  { user: "bcn_rave_kid", msg: "quant de temps falta per les entrades del sónar?", lang: "ca" },
  { user: "ghost_freq", msg: "el final boss te destruye el alma pero vale la pena", lang: "es" },
  { user: "hunter_404", msg: "the aesthetic of this game is unreal, love the visuals", lang: "en" },
  { user: "volta_gamer", msg: "he acabat la campanya en 8 hores, brutal", lang: "ca" },
  { user: "subzero_9", msg: "alguien más notó que la música cambia según tu posición?", lang: "es" },
  { user: "cipher_7", msg: "is there a co-op mode coming? i need to play this with friends", lang: "en" },
  { user: "dark_pixel_cat", msg: "la banda sonora és el millor que he escoltat en un joc", lang: "ca" },
  { user: "nomad_crew", msg: "los gráficos tienen ese filtro que me recuerda al shooter clásico", lang: "es" },
  { user: "freq_rider", msg: "brunch electronik festival gonna be mental, see you there", lang: "en" },
];

function CrosshairSVG({ size = 200, opacity = 0.12 }) {
  return (
    <svg width={size} height={size} viewBox="0 0 200 200" fill="none" xmlns="http://www.w3.org/2000/svg" style={{ opacity }}>
      <circle cx="100" cy="100" r="95" stroke="white" strokeWidth="1"/>
      <circle cx="100" cy="100" r="60" stroke="white" strokeWidth="0.8"/>
      <circle cx="100" cy="100" r="25" stroke="white" strokeWidth="0.8"/>
      <circle cx="100" cy="100" r="4" fill="white"/>
      <line x1="100" y1="0" x2="100" y2="70" stroke="white" strokeWidth="1"/>
      <line x1="100" y1="130" x2="100" y2="200" stroke="white" strokeWidth="1"/>
      <line x1="0" y1="100" x2="70" y2="100" stroke="white" strokeWidth="1"/>
      <line x1="130" y1="100" x2="200" y2="100" stroke="white" strokeWidth="1"/>
      <line x1="85" y1="85" x2="90" y2="90" stroke="white" strokeWidth="0.6"/>
      <line x1="115" y1="85" x2="110" y2="90" stroke="white" strokeWidth="0.6"/>
      <line x1="85" y1="115" x2="90" y2="110" stroke="white" strokeWidth="0.6"/>
      <line x1="115" y1="115" x2="110" y2="110" stroke="white" strokeWidth="0.6"/>
    </svg>
  );
}

function DatesBg() {
  const line1 = Array(12).fill(DATES_LINE).join("    ·    ");
  const line2 = Array(12).fill(DATES.slice().reverse().join("  ·  ")).join("    ·    ");
  const cols = [
    { cls: 'col1', content: line1 },
    { cls: 'col2', content: line2 },
    { cls: 'col3', content: line1 },
    { cls: 'col4', content: line2 },
    { cls: 'col5', content: line1 },
    { cls: 'col6', content: line2 },
    { cls: 'col7', content: line1 },
    { cls: 'col8', content: line2 },
    { cls: 'col9', content: line1 },
    { cls: 'col10', content: line2 },
    { cls: 'col11', content: line1 },
  ];
  return (
    <div className="bg-dates">
      {cols.map(({ cls, content }) => (
        <div key={cls} className={`dates-col ${cls}`}>
          <span>{content}</span>
          <span style={{paddingLeft:'4em'}}>{content}</span>
        </div>
      ))}
      {/* Center fade mask to protect form area */}
      <div style={{
        position:'absolute',
        left:'50%', top:'50%',
        transform:'translate(-50%,-50%)',
        width:'560px', height:'420px',
        background:'radial-gradient(ellipse at center, rgba(0,0,0,0.92) 40%, transparent 100%)',
        pointerEvents:'none',
      }} />
    </div>
  );
}

function LandingScreen({ onEnter }) {
  const [username, setUsername] = useState('');
  const [email, setEmail] = useState('');
  const [gdpr, setGdpr] = useState(false);
  const [errors, setErrors] = useState({});
  const [glitching, setGlitching] = useState(false);

  useEffect(() => {
    const t = setInterval(() => {
      setGlitching(true);
      setTimeout(() => setGlitching(false), 400);
    }, 5000);
    return () => clearInterval(t);
  }, []);

  const validate = () => {
    const e = {};
    if (!username.trim()) e.username = 'REQUIRED';
    if (!email.trim() || !email.includes('@')) e.email = 'INVALID EMAIL';
    if (!gdpr) e.gdpr = 'DEBES ACEPTAR PARA CONTINUAR';
    return e;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const errs = validate();
    if (Object.keys(errs).length) { setErrors(errs); return; }
    onEnter({ username: username.trim(), email: email.trim() });
  };

  const s = landingStyles;

  return (
    <div style={s.wrap}>
      <DatesBg />
      <div className="scanline" />
      <div className="reticle-bg">
        <CrosshairSVG size={Math.min(window.innerWidth, window.innerHeight) * 0.8} opacity={0.07} />
      </div>

      {/* Corner crosshairs */}
      <div style={{ position:'fixed', top: 24, left: 24, opacity:0.2 }}><CrosshairSVG size={60} opacity={1}/></div>
      <div style={{ position:'fixed', top: 24, right: 24, opacity:0.2 }}><CrosshairSVG size={60} opacity={1}/></div>
      <div style={{ position:'fixed', bottom: 24, left: 24, opacity:0.2 }}><CrosshairSVG size={60} opacity={1}/></div>
      <div style={{ position:'fixed', bottom: 24, right: 24, opacity:0.2 }}><CrosshairSVG size={60} opacity={1}/></div>

      <div style={s.center}>
        <div style={s.logoWrap}>
          <img
            src="uploads/RISC_Lettering.png"
            alt="RISC"
            style={{
              width: '100%',
              maxWidth: 520,
              filter: 'brightness(0) invert(1)',
              position: 'relative',
              zIndex: 2,
            }}
          />
          {glitching && (
            <img
              src="uploads/RISC_Lettering.png"
              alt=""
              style={{
                position:'absolute', inset:0,
                width:'100%', maxWidth:520,
                filter: 'brightness(0) invert(1)',
                animation: 'glitch 0.4s steps(1) forwards',
                opacity: 0.7,
                mixBlendMode: 'screen',
              }}
            />
          )}
        </div>

        <form onSubmit={handleSubmit} style={s.form} autoComplete="off">
          <div style={s.fieldWrap}>
            <input
              style={{...s.input, ...(errors.username ? s.inputErr : {})}}
              type="text"
              placeholder="USERNAME"
              value={username}
              onChange={e => { setUsername(e.target.value); setErrors(p => ({...p, username: null})); }}
              maxLength={24}
              spellCheck={false}
            />
            {errors.username && <span style={s.err}>{errors.username}</span>}
          </div>
          <div style={s.fieldWrap}>
            <input
              style={{...s.input, ...(errors.email ? s.inputErr : {})}}
              type="email"
              placeholder="GMAIL / EMAIL"
              value={email}
              onChange={e => { setEmail(e.target.value); setErrors(p => ({...p, email: null})); }}
            />
            {errors.email && <span style={s.err}>{errors.email}</span>}
          </div>
          <div style={s.fieldWrap}>
            <label style={s.gdprLabel}>
              <input
                type="checkbox"
                checked={gdpr}
                onChange={e => { setGdpr(e.target.checked); setErrors(p => ({...p, gdpr: null})); }}
                style={s.gdprCheck}
              />
              <span style={{...s.gdprText, ...(errors.gdpr ? {color:'rgba(255,60,60,0.9)'} : {})}}>
                Acepto recibir contenido exclusivo y novedades de MERCÈ. Mis datos no serán compartidos con terceros.
              </span>
            </label>
            {errors.gdpr && <span style={{...s.err, paddingLeft:'28px'}}>{errors.gdpr}</span>}
          </div>
          <button type="submit" style={s.btn} onMouseEnter={e => {
            e.target.style.background = '#fff';
            e.target.style.color = '#000';
          }} onMouseLeave={e => {
            e.target.style.background = 'transparent';
            e.target.style.color = '#fff';
          }}>
            CHAT LIVE
          </button>
        </form>

        <div style={s.datesStrip}>
          {DATES.map((d, i) => (
            <span key={i} style={s.dateItem}>{d}</span>
          ))}
        </div>
      </div>
    </div>
  );
}

const landingStyles = {
  wrap: {
    width: '100vw', height: '100vh',
    display: 'flex', alignItems: 'center', justifyContent: 'center',
    background: '#000',
    position: 'relative',
    overflow: 'hidden',
  },
  center: {
    position: 'relative',
    zIndex: 10,
    display: 'flex',
    flexDirection: 'column',
    alignItems: 'center',
    gap: '32px',
    width: '100%',
    maxWidth: 480,
    padding: '0 24px',
  },
  logoWrap: {
    position: 'relative',
    width: '100%',
    display: 'flex',
    justifyContent: 'center',
    marginBottom: '8px',
  },
  form: {
    display: 'flex',
    flexDirection: 'column',
    gap: '12px',
    width: '100%',
  },
  fieldWrap: {
    position: 'relative',
    display: 'flex',
    flexDirection: 'column',
    gap: '4px',
  },
  input: {
    background: 'transparent',
    border: '1px solid rgba(255,255,255,0.35)',
    borderRadius: 0,
    color: '#fff',
    fontFamily: "'Barlow Condensed', sans-serif",
    fontWeight: 700,
    fontSize: '18px',
    letterSpacing: '0.12em',
    textTransform: 'uppercase',
    padding: '14px 16px',
    outline: 'none',
    width: '100%',
    transition: 'border-color 0.2s',
  },
  inputErr: {
    borderColor: 'rgba(255,60,60,0.8)',
  },
  gdprLabel: {
    display:'flex', alignItems:'flex-start', gap:'10px',
    cursor:'pointer',
  },
  gdprCheck: {
    width:16, height:16,
    marginTop:2,
    accentColor:'#fff',
    flexShrink:0,
    cursor:'pointer',
  },
  gdprText: {
    fontFamily:"'Barlow Condensed', sans-serif",
    fontWeight:600,
    fontSize:'13px',
    letterSpacing:'0.06em',
    textTransform:'uppercase',
    color:'rgba(255,255,255,0.5)',
    lineHeight:1.4,
    transition:'color 0.2s',
  },
  err: {
    fontFamily: "'Barlow Condensed', sans-serif",
    fontWeight: 700,
    fontSize: '11px',
    letterSpacing: '0.1em',
    color: 'rgba(255,60,60,0.9)',
    paddingLeft: '4px',
  },
  btn: {
    background: 'transparent',
    border: '2px solid #fff',
    borderRadius: 0,
    color: '#fff',
    fontFamily: "'Barlow Condensed', sans-serif",
    fontWeight: 900,
    fontSize: '22px',
    letterSpacing: '0.22em',
    textTransform: 'uppercase',
    padding: '18px 16px',
    cursor: 'pointer',
    transition: 'background 0.15s, color 0.15s',
    marginTop: '8px',
  },
  datesStrip: {
    display: 'flex',
    flexDirection: 'column',
    alignItems: 'center',
    gap: '4px',
    marginTop: '8px',
    opacity: 0.38,
  },
  dateItem: {
    fontFamily: "'Barlow Condensed', sans-serif",
    fontWeight: 700,
    fontSize: '12px',
    letterSpacing: '0.12em',
    textTransform: 'uppercase',
    color: '#fff',
    textAlign: 'center',
  },
};

// ---- CHAT ----
function ChatScreen({ user }) {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState('');
  const [seeded, setSeeded] = useState(false);
  const scrollRef = useRef(null);
  const inputRef = useRef(null);
  const msgIdRef = useRef(1000);

  useEffect(() => {
    if (seeded) return;
    setSeeded(true);
    SEED_MESSAGES.forEach((m, i) => {
      setTimeout(() => {
        setMessages(prev => [...prev, { ...m, id: m.id, ts: new Date() }]);
      }, 800 + i * 2200);
    });
  }, []);

  useEffect(() => {
    const baseDelay = SEED_MESSAGES.length * 2200 + 3000;
    let idx = 0;
    const schedule = () => {
      const delay = 4000 + Math.random() * 8000;
      return setTimeout(() => {
        const m = RECURRING_MESSAGES[idx % RECURRING_MESSAGES.length];
        idx++;
        setMessages(prev => [...prev, {
          ...m,
          id: msgIdRef.current++,
          ts: new Date(),
        }]);
        timerRef.current = schedule();
      }, delay);
    };
    const t = setTimeout(() => {
      timerRef.current = schedule();
    }, baseDelay);
    return () => { clearTimeout(t); clearTimeout(timerRef.current); };
  }, []);

  const timerRef = useRef(null);

  // Auto-scroll
  useEffect(() => {
    if (scrollRef.current) {
      scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
    }
  }, [messages]);

  const sendMessage = () => {
    if (!input.trim()) return;
    setMessages(prev => [...prev, {
      id: msgIdRef.current++,
      user: user.username,
      msg: input.trim(),
      ts: new Date(),
      isMe: true,
    }]);
    setInput('');
    inputRef.current?.focus();
  };

  const handleKey = (e) => {
    if (e.key === 'Enter') sendMessage();
  };

  const s = chatStyles;

  return (
    <div style={s.wrap}>
      <div className="scanline" />

      {/* Header */}
      <div style={s.header}>
        <img src="uploads/RISC_Lettering.png" alt="RISC" style={s.headerLogo} />
        <div style={s.headerRight}>
          <span style={s.liveTag}>
            <span style={s.liveDot}></span>
            LIVE
          </span>
          <span style={s.headerUser}>{user.username}</span>
        </div>
      </div>

      {/* Dates marquee bar */}
      <div style={s.marqueeBar}>
        <div style={s.marqueeInner}>
          {[...DATES, ...DATES, ...DATES].map((d, i) => (
            <span key={i} style={s.marqueeItem}>{d} &nbsp;&nbsp;·&nbsp;&nbsp;</span>
          ))}
        </div>
      </div>

      {/* Messages */}
      <div style={s.messagesArea} ref={scrollRef}>
        <div style={s.messagesInner}>
          {messages.map((m) => (
            <div key={m.id} style={{
              ...s.msgRow,
              ...(m.isMe ? s.msgRowMe : {}),
              animation: 'fadeIn 0.3s ease forwards',
            }}>
              {!m.isMe && (
                <span style={s.msgUser}>{m.user}</span>
              )}
              {m.isMe && (
                <span style={s.msgUserMe}>{m.user}</span>
              )}
              <span style={{
                ...s.msgText,
                ...(m.isMe ? s.msgTextMe : {}),
              }}>{m.msg}</span>
              <span style={s.msgTime}>
                {m.ts instanceof Date ? m.ts.toLocaleTimeString('es', { hour: '2-digit', minute: '2-digit' }) : ''}
              </span>
            </div>
          ))}
          {messages.length === 0 && (
            <div style={s.empty}>
              <CrosshairSVG size={48} opacity={0.3} />
              <span style={{ fontFamily:"'Barlow Condensed'", color:'rgba(255,255,255,0.3)', fontSize:14, letterSpacing:'0.1em', marginTop:12 }}>CONNECTING...</span>
            </div>
          )}
        </div>
      </div>

      {/* Input */}
      <div style={s.inputArea}>
        <input
          ref={inputRef}
          style={s.chatInput}
          type="text"
          placeholder="ESCRIU UN MISSATGE..."
          value={input}
          onChange={e => setInput(e.target.value)}
          onKeyDown={handleKey}
          maxLength={200}
          autoFocus
        />
        <button style={s.sendBtn} onClick={sendMessage}
          onMouseEnter={e => { e.currentTarget.style.background='#fff'; e.currentTarget.style.color='#000'; }}
          onMouseLeave={e => { e.currentTarget.style.background='transparent'; e.currentTarget.style.color='#fff'; }}
        >
          <svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor">
            <path d="M2 10L18 2L14 10L18 18L2 10Z"/>
          </svg>
        </button>
      </div>
    </div>
  );
}

const chatStyles = {
  wrap: {
    width:'100vw', height:'100vh',
    display:'flex', flexDirection:'column',
    background:'#000',
    position:'relative',
    overflow:'hidden',
  },
  header: {
    position:'relative', zIndex:10,
    display:'flex', alignItems:'center', justifyContent:'space-between',
    padding:'12px 20px',
    borderBottom:'1px solid rgba(255,255,255,0.15)',
    background:'rgba(0,0,0,0.85)',
    backdropFilter:'blur(8px)',
  },
  headerLogo: {
    height:32,
    filter:'invert(1) brightness(2)',
  },
  headerRight: {
    display:'flex', alignItems:'center', gap:16,
  },
  liveTag: {
    display:'flex', alignItems:'center', gap:6,
    fontFamily:"'Barlow Condensed', sans-serif",
    fontWeight:900,
    fontSize:13,
    letterSpacing:'0.15em',
    color:'#fff',
    border:'1px solid rgba(255,255,255,0.4)',
    padding:'3px 10px',
  },
  liveDot: {
    width:7, height:7,
    borderRadius:'50%',
    background:'#ff3c3c',
    display:'inline-block',
    boxShadow:'0 0 6px #ff3c3c',
    animation:'blink 1s ease-in-out infinite',
  },
  headerUser: {
    fontFamily:"'Barlow Condensed', sans-serif",
    fontWeight:700, fontSize:14,
    letterSpacing:'0.12em', color:'rgba(255,255,255,0.6)',
    textTransform:'uppercase',
  },
  marqueeBar: {
    position:'relative', zIndex:10,
    borderBottom:'1px solid rgba(255,255,255,0.08)',
    overflow:'hidden',
    height:28,
    background:'rgba(255,255,255,0.03)',
  },
  marqueeInner: {
    display:'flex', alignItems:'center',
    animation:'scrollDates 25s linear infinite',
    whiteSpace:'nowrap',
    height:'100%',
  },
  marqueeItem: {
    fontFamily:"'Barlow Condensed', sans-serif",
    fontWeight:700, fontSize:11,
    letterSpacing:'0.1em', textTransform:'uppercase',
    color:'rgba(255,255,255,0.35)',
    padding:'0 4px',
  },
  messagesArea: {
    flex:1,
    overflowY:'auto',
    position:'relative', zIndex:10,
    padding:'16px 0 8px',
    scrollBehavior:'smooth',
  },
  messagesInner: {
    display:'flex', flexDirection:'column',
    gap:2,
    padding:'0 16px',
    minHeight:'100%',
    justifyContent:'flex-end',
  },
  msgRow: {
    display:'flex', alignItems:'baseline',
    gap:8,
    padding:'6px 10px',
    borderRadius:0,
    transition:'background 0.15s',
  },
  msgRowMe: {
    background:'rgba(255,255,255,0.05)',
    borderLeft:'2px solid rgba(255,255,255,0.5)',
  },
  msgUser: {
    fontFamily:"'Barlow Condensed', sans-serif",
    fontWeight:900, fontSize:13,
    letterSpacing:'0.08em', textTransform:'uppercase',
    color:'rgba(255,255,255,0.55)',
    minWidth:'fit-content',
    flexShrink:0,
  },
  msgUserMe: {
    fontFamily:"'Barlow Condensed', sans-serif",
    fontWeight:900, fontSize:13,
    letterSpacing:'0.08em', textTransform:'uppercase',
    color:'rgba(255,255,255,0.9)',
    minWidth:'fit-content',
    flexShrink:0,
  },
  msgText: {
    fontFamily:"'Share Tech Mono', monospace",
    fontSize:14,
    color:'rgba(255,255,255,0.8)',
    lineHeight:1.4,
    flex:1,
  },
  msgTextMe: {
    color:'#fff',
  },
  msgTime: {
    fontFamily:"'Barlow Condensed', sans-serif",
    fontSize:10,
    color:'rgba(255,255,255,0.2)',
    letterSpacing:'0.05em',
    flexShrink:0,
    alignSelf:'center',
  },
  empty: {
    flex:1, display:'flex', flexDirection:'column',
    alignItems:'center', justifyContent:'center',
    padding:'60px 0',
  },
  inputArea: {
    position:'relative', zIndex:10,
    display:'flex', alignItems:'center',
    gap:0,
    borderTop:'1px solid rgba(255,255,255,0.15)',
    background:'rgba(0,0,0,0.9)',
    padding:'12px 16px',
  },
  chatInput: {
    flex:1,
    background:'transparent',
    border:'1px solid rgba(255,255,255,0.2)',
    borderRight:'none',
    borderRadius:0,
    color:'#fff',
    fontFamily:"'Share Tech Mono', monospace",
    fontSize:14,
    padding:'12px 14px',
    outline:'none',
    letterSpacing:'0.04em',
  },
  sendBtn: {
    background:'transparent',
    border:'1px solid rgba(255,255,255,0.2)',
    borderLeft:'none',
    color:'#fff',
    cursor:'pointer',
    padding:'12px 16px',
    display:'flex', alignItems:'center', justifyContent:'center',
    transition:'background 0.15s, color 0.15s',
  },
};

function App() {
  const [user, setUser] = useState(null);
  const [transitioning, setTransitioning] = useState(false);

  const handleEnter = (userData) => {
    setTransitioning(true);
    setTimeout(() => {
      setUser(userData);
      setTransitioning(false);
    }, 600);
  };

  return (
    <div style={{
      width:'100vw', height:'100vh',
      opacity: transitioning ? 0 : 1,
      transition: 'opacity 0.6s ease',
    }}>
      {user
        ? <ChatScreen user={user} />
        : <LandingScreen onEnter={handleEnter} />}
    </div>
  );
}

ReactDOM.createRoot(document.getElementById('root')).render(<App />);
</script>
</body>
</html>
