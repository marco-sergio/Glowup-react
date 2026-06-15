# GlowUp — Developer Handoff Document
**Stack attuale → Stack target: Vite + React (JS)**

---

## 1. Panoramica del progetto

GlowUp è un marketplace medico-estetico italiano che connette pazienti e medici estetici. L'app gestisce:
- Marketplace pubblico con ricerca semantica e mappa
- Dashboard medico (richieste, calendario, pazienti, chat, profilo pubblico, analytics)
- Dashboard paziente (prenotazioni, anamnesi, chat, pagamenti)
- Dashboard admin (gestione utenti, statistiche)
- IA "Gloria" integrata (assistente medico + chatbot paziente)

**Backend:** Supabase (PostgreSQL + Auth + Storage + Edge Functions)  
**Deploy attuale:** Netlify → `glowupdemo.netlify.app`  
**Repo:** `marco-sergio/Glowup`

---

## 2. Setup progetto Vite

```bash
npm create vite@latest glowup -- --template react
cd glowup
npm install
```

### Dipendenze da installare

```bash
npm install @supabase/supabase-js
npm install leaflet react-leaflet
npm install jspdf
npm install react-router-dom  # sostituisce il routing hash-based attuale
```

### Font (index.html)
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;1,400&family=Syne:wght@400;500;600;700&display=swap" rel="stylesheet">
```

---

## 3. Variabili d'ambiente

Creare file `.env` nella root:

```env
VITE_SUPABASE_URL=https://tmjrezixlbarryaiyhpg.supabase.co
VITE_SUPABASE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InRtanJleml4bGJhcnJ5YWl5aHBnIiwicm9sZSI6ImFub24iLCJpYXQiOjE3Nzg4Mjg5MTYsImV4cCI6MjA5NDQwNDkxNn0.HRQZmod5tXe97GXABDyL8QB_YGL6Tf3nccLpbLblWiE
```

Init Supabase (`src/lib/supabase.js`):
```js
import { createClient } from '@supabase/supabase-js'
export const sb = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_KEY
)
```

> ⚠️ La chiave attuale è la chiave `anon` pubblica di Supabase — va bene lato client con RLS attivo.

---

## 4. Struttura file suggerita

```
src/
├── lib/
│   └── supabase.js          # client supabase
├── constants/
│   ├── doctors.js           # array DOCTORS (mock)
│   ├── semanticMap.js       # SEMANTIC_MAP per ricerca
│   └── outcomes.js          # array OUTCOMES visita
├── styles/
│   └── global.css           # tutto il CSS attuale dal <style> tag
├── components/
│   ├── ui/                  # componenti base
│   │   ├── Av.jsx
│   │   ├── Stars.jsx
│   │   ├── Card.jsx
│   │   └── SecTitle.jsx
│   ├── shared/              # componenti condivisi
│   │   ├── Header.jsx
│   │   ├── UserMenu.jsx
│   │   ├── PatientStatsCard.jsx
│   │   ├── PatientSummaryBadge.jsx
│   │   ├── NoShowBadge.jsx
│   │   └── DailyReminderPopup.jsx
│   ├── marketplace/
│   │   ├── Marketplace.jsx
│   │   ├── DoctorCard.jsx
│   │   ├── DoctorPage.jsx
│   │   ├── DoctorProfileModal.jsx
│   │   ├── MapView.jsx
│   │   ├── DoveOpera.jsx
│   │   └── BookModal.jsx
│   ├── doctor/
│   │   ├── DocDashboard.jsx
│   │   ├── DocOverview.jsx
│   │   ├── DocCalendar.jsx
│   │   ├── DocRequests.jsx
│   │   ├── DocPatients.jsx
│   │   ├── DocChat.jsx
│   │   ├── DocChatThreads.jsx
│   │   ├── DocProfile.jsx
│   │   ├── DocSedi.jsx
│   │   ├── DocPortfolio.jsx
│   │   ├── DocPayments.jsx
│   │   ├── DocAnalytics.jsx
│   │   ├── DocGloriaAI.jsx
│   │   ├── SlotRiskPanel.jsx
│   │   ├── TreatmentNoteForm.jsx
│   │   ├── TreatmentNoteCard.jsx
│   │   ├── PatientTreatmentNotes.jsx
│   │   ├── PortfolioForm.jsx
│   │   ├── FolderUpload.jsx
│   │   ├── PaymentForm.jsx
│   │   ├── PaymentList.jsx
│   │   ├── SpecialtySelector.jsx
│   │   ├── ImageUploader.jsx
│   │   └── AddressAutocomplete.jsx
│   ├── patient/
│   │   ├── PatDashboard.jsx
│   │   ├── PatProfile.jsx
│   │   ├── PatAppointments.jsx
│   │   ├── PatPayments.jsx
│   │   ├── PatSaved.jsx
│   │   ├── PatPreferences.jsx
│   │   ├── PatChat.jsx
│   │   ├── ChatSystem.jsx
│   │   ├── AnamnesPage.jsx
│   │   └── AutoStartAnamnesi.jsx
│   ├── admin/
│   │   ├── AdminDashboard.jsx
│   │   ├── AdminOverview.jsx
│   │   ├── AdminUsers.jsx
│   │   ├── AdminDoctors.jsx
│   │   ├── AdminAppointments.jsx
│   │   └── AdminStats.jsx
│   └── gloria/
│       └── Gloria.jsx
├── utils/
│   └── reliability.js       # funzione calcReliability
├── pages/
│   ├── LoginPage.jsx
│   └── RegisterPage.jsx
└── App.jsx
```

---

## 5. Conversioni Babel → React standard

Il codice attuale usa pattern Babel-compatibili che vanno convertiti. Ecco le sostituzioni sistematiche:

### 5.1 useState senza destructuring → destructuring standard

```js
// ATTUALE (Babel)
var _nameState = useState(null);
var name = _nameState[0];
var setName = _nameState[1];

// TARGET (React standard)
const [name, setName] = useState(null);
```

### 5.2 Template literals annidati

```js
// ATTUALE
var label = "Ciao " + name + " hai " + count + " messaggi";

// TARGET
const label = `Ciao ${name} hai ${count} messaggi`;
```

### 5.3 Optional chaining

```js
// ATTUALE
var city = profile && profile.city ? profile.city : null;

// TARGET
const city = profile?.city ?? null;
```

### 5.4 Funzioni anonime → arrow functions

```js
// ATTUALE
items.filter(function(a){ return a.active; })

// TARGET
items.filter(a => a.active)
```

### 5.5 var → const/let

Sostituire tutti i `var` con `const` (se non riassegnato) o `let`.

### 5.6 String con newline letterali

```js
// ATTUALE (da evitare — Babel lo accetta, i bundler no)
var query = "SELECT *
FROM table";

// TARGET
const query = `SELECT *
FROM table`;
// oppure
const query = "SELECT *\nFROM table";
```

---

## 6. Routing

Il routing attuale è **hash-based manuale** (`window.location.hash`). Va sostituito con `react-router-dom`:

```jsx
// App.jsx con React Router
import { BrowserRouter, Routes, Route } from 'react-router-dom'

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Marketplace />} />
        <Route path="/medico/:id" element={<DoctorPage />} />
        <Route path="/login" element={<LoginPage />} />
        <Route path="/dashboard" element={<DocDashboard />} />
        <Route path="/paziente" element={<PatDashboard />} />
        <Route path="/admin" element={<AdminDashboard />} />
      </Routes>
    </BrowserRouter>
  )
}
```

---

## 7. CSS globale

Tutto il CSS è in un unico `<style>` tag nel file attuale. Va estratto in `src/styles/global.css` e importato in `main.jsx`:

```js
// main.jsx
import './styles/global.css'
```

Le variabili CSS (`:root { --gold: ...; }`) rimangono identiche — non richiedono modifiche.

---

## 8. Supabase — Tabelle esistenti

| Tabella | Descrizione |
|---|---|
| `profiles` | Utenti (type: `patient` / `doctor` / `admin`) |
| `doctor_profiles` | Dati estesi medico (bio, specialità, sedi, ecc.) |
| `appointments` | Prenotazioni con stato, esito visita, no-show |
| `treatment_notes` | Note trattamento per paziente |
| `portfolio` | Media portfolio medico |
| `payments` | Pagamenti |
| `visit_reviews` | Recensioni post-visita |
| `chat_threads` | Thread chat paziente-medico |
| `chat_messages` | Messaggi singoli |
| `waitlist_slots` | Slot a rischio con lista d'attesa |
| `waitlist_entries` | Candidati sostituti per slot |

**Storage bucket:** `Doctor media` (attenzione: D maiuscola, spazio — non trattino)

---

## 9. Edge Functions Supabase

| Funzione | Endpoint | Scopo |
|---|---|---|
| `gloria` | `/functions/v1/gloria` | Assistente AI (Anthropic API) |
| `anamnesi` | `/functions/v1/anamnesi` | Invio PDF anamnesi via email (Resend) |
| `geocode` | `/functions/v1/geocode` | Proxy Nominatim per geocodifica indirizzi |

---

## 10. Logica critica da preservare

### Calcolo affidabilità paziente (`src/utils/reliability.js`)
```js
export function calcReliability(appointments) {
  const INITIAL_CREDITS = 8
  const BASE_MAX = 10  // 8/10 = 80% partenza
  
  const esitati = appointments.filter(a => a.visit_outcome)
  if (esitati.length === 0) return { score: 80, credits: INITIAL_CREDITS, maxCredits: BASE_MAX, esitati: 0 }
  
  let delta = 0
  esitati.forEach(a => {
    if (a.visit_outcome === 'noshow') delta -= 2          // peso doppio
    else if (a.visit_outcome === 'noshow_warned') delta -= 1
    else delta += 1
  })
  
  const credits = INITIAL_CREDITS + delta
  const maxCredits = BASE_MAX + esitati.length
  const score = Math.max(0, Math.round((credits / maxCredits) * 100))
  return { score, credits, maxCredits, esitati: esitati.length }
}
```

**Regole:**
- Parte da 80% (8/10) per ogni paziente nuovo — buffer che assorbe il 1° no-show senza mandarlo in rosso
- No-show senza preavviso: **−2 crediti**
- No-show con preavviso (`noshow_warned`): **−1 credito**
- Visita completata (qualsiasi altro esito): **+1 credito**
- Appuntamenti senza esito **non influenzano** il punteggio
- I pesi non vanno mai mostrati in UI — solo la percentuale finale

### Soglie semaforo affidabilità
```js
// Verde
reliability >= 80
// Giallo
reliability >= 50 && reliability < 80
// Rosso
reliability < 50
```

### Esiti visita (OUTCOMES)
```js
export const OUTCOMES = [
  { id: 'great',          label: 'Bene, abbiamo fissato un secondo incontro', icon: '✅', color: '#2dc889' },
  { id: 'doubtful',       label: 'Dubbioso se procedere',                     icon: '🤔', color: '#5b8dee' },
  { id: 'budget',         label: 'Problema di budget',                         icon: '💶', color: '#c8a96e' },
  { id: 'noshow_warned',  label: 'Non si è presentato ma aveva avvisato',      icon: '📞', color: '#e06b4a' },
  { id: 'noshow',         label: 'Non si è presentato e non ha avvisato',      icon: '⚠️', color: '#c45535' },
  { id: 'rescheduled',    label: 'Abbiamo accordato una nuova data',           icon: '📅', color: '#3d6fd4' },
  { id: 'other',          label: 'Altro',                                       icon: '📝', color: '#9b7fd4' },
]
```

### Snooze popup reminder visite
```js
// Al click "Dopo" o chiusura ✕
const snoozeUntil = Date.now() + (2 * 60 * 60 * 1000) // 2 ore
localStorage.setItem('glowup_reminder_snooze', String(snoozeUntil))

// Al controllo (ogni 2h + evento focus finestra)
const snooze = localStorage.getItem('glowup_reminder_snooze')
if (snooze && Date.now() < parseInt(snooze)) return // non mostrare
```

---

## 11. Variabili globali window (da refactorare)

Il codice attuale usa alcune variabili globali su `window` come bridge tra componenti. Da convertire in Context API o Zustand:

| Variabile | Scopo |
|---|---|
| `window._showReminder` | Trigger manuale popup reminder |
| `window._startAnamnesi(apptId, doc, user)` | Apre flow anamnesi |
| `window._openChat(doctorId, doctorName)` | Apre chat con medico |
| `window._currentUser` | Utente corrente (da spostare in Context) |
| `window._currentDocId` | Medico corrente su pagina pubblica |
| `window.gloriaTrack(type, data)` | Tracking eventi per Gloria AI |
| `window._gloriaListeners` | Subscriber agli eventi Gloria |

---

## 12. Note speciali

- **Ricerca semantica:** Non usa API esterne — si basa su un dizionario locale `SEMANTIC_MAP` (termini colloquiali → termini medici) per evitare CORS. Mantenere questo approccio.
- **Mappa:** Leaflet + OpenStreetMap, geocoding tramite Edge Function `geocode` (proxy Nominatim).
- **PDF Anamnesi:** generato client-side con jsPDF, poi inviato via Edge Function `anamnesi` con Resend.
- **Portfolio medico:** upload su Supabase Storage, bucket esatto: `"Doctor media"` (D maiuscola, spazio — non `doctor-media`).
- **Routing profilo pubblico medico:** attualmente `#/medico/[id]` → migrare a `/medico/[id]` con React Router.
- **Chat Gloria:** risponde automaticamente ai pazienti e scala al medico se la query è complessa. Edge Function `gloria` chiama Anthropic API lato server.
- **Profili:** la colonna `type` in `profiles` accetta solo: `'patient'`, `'doctor'`, `'admin'`.
- **RLS attivo** su tutte le tabelle — ogni query rispetta i permessi dell'utente loggato.
