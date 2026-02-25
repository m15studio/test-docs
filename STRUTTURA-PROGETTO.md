# 📁 Struttura Progetto - Riferimento Completo

Questa è la struttura completa consigliata per un progetto di documentazione su GitHub Pages.

## Struttura Base (Minima)

```
myapp-docs/
├── README.md                 # Homepage - indice guide
├── guida-esempio.md         # Prima guida
├── images/                  # Cartella screenshot
│   ├── login.png
│   └── dashboard.png
└── .gitignore              # File da ignorare
```

## Struttura Completa (Raccomandata)

```
myapp-docs/
│
├── README.md                          # 🏠 Homepage - indice principale
│
├── _config.yml                        # ⚙️ Configurazione Jekyll
│
├── .gitignore                         # 🚫 File da escludere dal repository
│
├── PUBBLICAZIONE-GITHUB-PAGES.md     # 📘 Istruzioni pubblicazione
│
├── CONTRIBUTING.md                    # 🤝 Guida per contributori (opzionale)
│
├── LICENSE                           # 📄 Licenza (opzionale)
│
├── images/                           # 📸 Tutte le immagini
│   ├── README.md                    # Guida gestione immagini
│   ├── login.png
│   ├── dashboard.png
│   ├── menu-progetti.png
│   ├── nuovo-progetto-form.png
│   ├── invita-membri.png
│   ├── settings-notifiche.png
│   ├── icons/                       # Sottocartella icone
│   │   ├── success.png
│   │   ├── warning.png
│   │   └── error.png
│   └── screenshots/                 # Screenshot organizzati per sezione
│       ├── account/
│       ├── progetti/
│       └── impostazioni/
│
├── guide/                            # 📚 Guide organizzate
│   ├── README.md                    # Indice guide
│   ├── inizio-rapido.md            # Quick start
│   ├── account-e-profilo.md        # Gestione account
│   ├── gestione-progetti.md         # Guide progetti
│   ├── collaborazione-team.md       # Lavoro di gruppo
│   └── impostazioni-avanzate.md    # Configurazioni pro
│
├── api/                              # 💻 Documentazione API (opzionale)
│   ├── README.md
│   ├── autenticazione.md
│   ├── endpoints.md
│   └── esempi.md
│
├── admin/                            # 👑 Guide amministratori (opzionale)
│   ├── README.md
│   ├── gestione-organizzazione.md
│   ├── ruoli-e-permessi.md
│   └── fatturazione.md
│
├── faq/                              # ❓ Domande frequenti
│   ├── README.md
│   ├── account.md
│   ├── progetti.md
│   └── troubleshooting.md
│
├── risorse/                          # 📦 Risorse extra
│   ├── video-tutorial.md
│   ├── template.md
│   └── integrazioni.md
│
├── changelog/                        # 📝 Storico modifiche (opzionale)
│   ├── README.md
│   ├── 2026-02.md
│   └── 2026-01.md
│
├── _layouts/                         # 🎨 Layout Jekyll personalizzati (opzionale)
│   ├── default.html
│   ├── guide.html
│   └── api.html
│
├── _includes/                        # 🧩 Componenti riutilizzabili (opzionale)
│   ├── header.html
│   ├── footer.html
│   ├── navigation.html
│   └── toc.html
│
├── assets/                           # 🎨 Asset statici (opzionale)
│   ├── css/
│   │   ├── style.scss
│   │   └── custom.css
│   ├── js/
│   │   └── search.js
│   └── fonts/
│       └── custom-font.woff2
│
└── _data/                            # 📊 Dati strutturati (opzionale)
    ├── navigation.yml               # Menu navigazione
    └── glossary.yml                 # Glossario termini
```

## Descrizione Cartelle

### 📄 File Root

| File | Scopo | Obbligatorio |
|------|-------|--------------|
| `README.md` | Homepage e indice | ✅ Sì |
| `_config.yml` | Config Jekyll | ⭐ Consigliato |
| `.gitignore` | Esclude file non necessari | ⭐ Consigliato |
| `LICENSE` | Licenza documentazione | ❌ Opzionale |

### 📁 Cartelle Principali

#### `/images/`
- **Scopo:** Tutti gli screenshot e immagini
- **Struttura:** Organizza per sezione o tipo
- **Formati:** PNG per UI, JPG per foto
- **Dimensioni:** Max 1200px larghezza

#### `/guide/`
- **Scopo:** Guide utente organizzate per argomento
- **Naming:** `nome-argomento.md` (minuscolo, con trattini)
- **Lunghezza:** 1 guida = 1 funzionalità/workflow
- **TOC:** Ogni guida dovrebbe avere un indice

#### `/api/`
- **Scopo:** Documentazione per sviluppatori
- **Include:** Autenticazione, endpoints, esempi codice
- **Formato:** Markdown con syntax highlighting

#### `/faq/`
- **Scopo:** Domande frequenti e troubleshooting
- **Organizzazione:** Per categoria o per frequenza
- **Formato:** Q&A o lista con collapse

#### `/_layouts/` e `/_includes/`
- **Scopo:** Personalizzare tema Jekyll
- **Quando:** Solo se hai bisogno di layout custom
- **Linguaggio:** HTML + Liquid (template Jekyll)

#### `/assets/`
- **Scopo:** CSS, JS, fonts personalizzati
- **Organizzazione:** Sottocartelle per tipo
- **Quando:** Se personalizzi molto il tema

## Esempi Naming Convenzioni

### ✅ File Markdown

```
guida-inizio-rapido.md
account-e-profilo.md
gestione-progetti-avanzata.md
api-autenticazione.md
faq-troubleshooting.md
```

### ✅ Immagini

```
login-screen.png
dashboard-overview.png
nuovo-progetto-modal.png
settings-notifications.png
api-endpoint-example.png
```

### ✅ Cartelle

```
/guide
/api
/faq
/images/screenshots
/images/icons
/assets/css
```

## Workflow Aggiunta Nuova Guida

```bash
# 1. Crea il file markdown
touch guide/nuova-funzionalita.md

# 2. Scrivi la guida con il tuo editor
code guide/nuova-funzionalita.md

# 3. Aggiungi screenshots necessari
cp ~/screenshots/*.png images/

# 4. Aggiorna README.md con link alla nuova guida
code README.md

# 5. Commit e push
git add .
git commit -m "Aggiunta guida nuova funzionalità"
git push

# 6. Verifica online dopo 1-2 minuti
```

## Scalabilità

### Progetto Piccolo (1-10 guide)
```
myapp-docs/
├── README.md
├── guida-1.md
├── guida-2.md
├── faq.md
└── images/
```

### Progetto Medio (10-50 guide)
```
myapp-docs/
├── README.md
├── guide/
│   ├── categoria-1/
│   ├── categoria-2/
│   └── categoria-3/
├── faq/
└── images/
```

### Progetto Grande (50+ guide)
```
myapp-docs/
├── README.md
├── guide/
│   ├── utenti/
│   ├── admin/
│   └── sviluppatori/
├── api/
├── faq/
├── changelog/
├── _layouts/
└── images/
```

## Template File Nuova Guida

Quando crei una nuova guida, usa questo template:

```markdown
# Titolo Guida

## Indice
- [Introduzione](#introduzione)
- [Prerequisiti](#prerequisiti)
- [Istruzioni](#istruzioni)
- [FAQ](#faq)

## Introduzione

Breve descrizione di cosa imparerai in questa guida.

**Tempo stimato:** X minuti

## Prerequisiti

- [ ] Requisito 1
- [ ] Requisito 2

## Istruzioni

### Passo 1: Titolo passo

Descrizione dettagliata...

![Screenshot passo 1](../images/step-1.png)

### Passo 2: Titolo passo

...

## FAQ

### Domanda frequente?

Risposta...

---

**Ultima modifica:** Data
**Versione:** 1.0
```

## Checklist Progetto Completo

Prima della pubblicazione:

- [ ] README.md con indice completo
- [ ] Tutte le guide hanno TOC interno
- [ ] Screenshot aggiunti e ottimizzati
- [ ] Links testati (nessun 404)
- [ ] _config.yml configurato
- [ ] .gitignore presente
- [ ] Mobile-friendly (testato su telefono)
- [ ] Grammatica e ortografia controllate
- [ ] Info sensibili rimosse
- [ ] License aggiunto (se necessario)

---

**Questa struttura è flessibile!** Adattala alle tue esigenze. Parti da una struttura semplice e espandi man mano che aggiungi contenuti.
