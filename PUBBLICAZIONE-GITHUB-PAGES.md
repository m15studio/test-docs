# 📘 Come Pubblicare su GitHub Pages

Guida completa per pubblicare la tua documentazione su GitHub Pages.

## Indice
1. [Prerequisiti](#prerequisiti)
2. [Metodo 1: Pubblicazione Rapida (Branch gh-pages)](#metodo-1-pubblicazione-rapida)
3. [Metodo 2: Pubblicazione con Jekyll](#metodo-2-pubblicazione-con-jekyll)
4. [Configurazione Dominio Personalizzato](#dominio-personalizzato)
5. [Aggiornare la Documentazione](#aggiornare-la-documentazione)

---

## Prerequisiti

Prima di iniziare:

- [ ] Account GitHub attivo
- [ ] Git installato sul tuo computer
- [ ] Repository GitHub creato (pubblico o privato)

---

## Metodo 1: Pubblicazione Rapida

Il modo più semplice per pubblicare le tue guide.

### Passo 1: Prepara i file

Struttura consigliata del repository:

```
il-mio-progetto/
├── README.md              # Indice principale
├── guida-esempio.md       # Le tue guide
├── images/                # Cartella per gli screenshot
│   ├── login.png
│   ├── dashboard.png
│   └── ...
└── _config.yml           # Configurazione Jekyll (opzionale)
```

### Passo 2: Crea il repository

**Opzione A: Da riga di comando**

```bash
# Naviga nella cartella del progetto
cd il-mio-progetto

# Inizializza Git
git init

# Aggiungi tutti i file
git add .

# Fai il primo commit
git commit -m "Prima versione documentazione"

# Collega al repository GitHub (sostituisci con il tuo URL)
git remote add origin https://github.com/tuousername/il-mio-progetto.git

# Carica i file
git push -u origin main
```

**Opzione B: Carica tramite interfaccia GitHub**

1. Vai su GitHub.com
2. Clicca su **"New repository"**
3. Dai un nome al repository (es: `myapp-docs`)
4. Aggiungi una descrizione (opzionale)
5. Scegli **Public** (necessario per GitHub Pages gratuito)
6. Clicca **"Create repository"**
7. Carica i file tramite drag & drop o cliccando **"uploading an existing file"**

### Passo 3: Attiva GitHub Pages

1. Nel tuo repository, vai su **Settings** (⚙️ in alto)

2. Scorri verso il basso fino a **"Pages"** nel menu laterale

3. Nella sezione **"Source"**, seleziona:
   - **Branch:** `main` (o `master`)
   - **Folder:** `/ (root)` oppure `/docs` se hai messo i file in una sottocartella

4. Clicca **"Save"**

5. Aspetta 1-2 minuti, poi vedrai un messaggio verde:
   ```
   ✅ Your site is published at https://tuousername.github.io/il-mio-progetto/
   ```

### Passo 4: Verifica il sito

1. Clicca sul link o aprilo nel browser
2. Dovresti vedere il tuo README.md renderizzato come homepage

**Nota:** Se vedi ancora "404", aspetta qualche minuto. La prima pubblicazione può richiedere fino a 10 minuti.

---

## Metodo 2: Pubblicazione con Jekyll

Per un sito più personalizzato con temi e layout.

### Passo 1: Crea il file _config.yml

Crea un file `_config.yml` nella root del progetto:

```yaml
# Configurazione base
title: MyApp Documentation
description: Guide e tutorial per MyApp
baseurl: "/il-mio-progetto"  # Nome del tuo repository
url: "https://tuousername.github.io"

# Tema
theme: jekyll-theme-cayman  # Puoi cambiare tema

# Opzioni
markdown: kramdown
plugins:
  - jekyll-relative-links

# Navigazione
nav_links:
  - title: Home
    url: /
  - title: Guida Rapida
    url: /guida-esempio
  - title: FAQ
    url: /guida-esempio#faq
```

### Passo 2: Scegli un tema

**Temi supportati gratuitamente da GitHub:**

- `jekyll-theme-cayman` - Moderno e pulito
- `jekyll-theme-minimal` - Minimalista
- `jekyll-theme-slate` - Scuro, stile documentazione tecnica
- `jekyll-theme-architect` - Elegante
- `jekyll-theme-time-machine` - Retro

Visualizza tutti i temi: [pages.github.com/themes](https://pages.github.com/themes/)

### Passo 3: Personalizza il layout (opzionale)

Crea una cartella `_layouts` e aggiungi `default.html`:

```html
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{ page.title }} | {{ site.title }}</title>
  <link rel="stylesheet" href="{{ '/assets/css/style.css' | relative_url }}">
</head>
<body>
  <header>
    <h1>{{ site.title }}</h1>
    <p>{{ site.description }}</p>
  </header>

  <nav>
    {% for link in site.nav_links %}
      <a href="{{ link.url }}">{{ link.title }}</a>
    {% endfor %}
  </nav>

  <main>
    {{ content }}
  </main>

  <footer>
    <p>© 2026 MyApp. Aggiornato il {{ site.time | date: "%d/%m/%Y" }}</p>
  </footer>
</body>
</html>
```

### Passo 4: Aggiungi CSS personalizzato (opzionale)

Crea `assets/css/style.scss`:

```scss
---
---

@import "{{ site.theme }}";

// I tuoi stili personalizzati
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.warning {
  background-color: #fff3cd;
  border-left: 4px solid #ffc107;
  padding: 1rem;
  margin: 1rem 0;
}

.tip {
  background-color: #d1ecf1;
  border-left: 4px solid #17a2b8;
  padding: 1rem;
  margin: 1rem 0;
}
```

### Passo 5: Pubblica

```bash
git add .
git commit -m "Aggiunto Jekyll e personalizzazioni"
git push
```

GitHub riconosce automaticamente Jekyll e compilerà il sito.

---

## Dominio Personalizzato

Vuoi usare un dominio tipo `docs.miosito.com` invece di `username.github.io/repository`?

### Passo 1: Configura il dominio

1. Vai su **Settings** → **Pages** del tuo repository
2. Nella sezione **"Custom domain"**, inserisci il tuo dominio (es: `docs.miosito.com`)
3. Clicca **"Save"**
4. GitHub creerà automaticamente un file `CNAME` nel repository

### Passo 2: Configura il DNS

Nel pannello del tuo provider di domini, aggiungi questi record:

**Per sottodominio (docs.miosito.com):**
```
Type: CNAME
Name: docs
Value: tuousername.github.io
```

**Per dominio principale (miosito.com):**
```
Type: A
Name: @
Value: 185.199.108.153

Type: A  
Name: @
Value: 185.199.109.153

Type: A
Name: @
Value: 185.199.110.153

Type: A
Name: @
Value: 185.199.111.153
```

### Passo 3: Attiva HTTPS

1. Aspetta che la verifica DNS sia completata (può richiedere 24 ore)
2. Torna su **Settings** → **Pages**
3. Spunta **"Enforce HTTPS"**

✅ Il tuo sito sarà ora accessibile tramite `https://docs.miosito.com`

---

## Aggiornare la Documentazione

### Aggiungere nuove guide

1. Crea un nuovo file `.md` nella root o in una sottocartella
2. Scrivi la guida usando Markdown
3. Aggiorna il `README.md` con il link alla nuova guida

```bash
# Aggiungi i nuovi file
git add nuova-guida.md

# Commit
git commit -m "Aggiunta guida per funzionalità X"

# Pubblica
git push
```

Il sito si aggiornerà automaticamente in 1-2 minuti.

### Aggiungere screenshot

```bash
# Aggiungi le immagini
git add images/nuova-schermata.png

# Commit
git commit -m "Aggiunto screenshot configurazione"

# Pubblica
git push
```

Nei file Markdown, riferisciti alle immagini così:

```markdown
![Descrizione immagine](./images/nuova-schermata.png)
```

### Workflow consigliato

```bash
# 1. Fai modifiche locali
nano guida-esempio.md

# 2. Vedi cosa è cambiato
git status

# 3. Aggiungi modifiche
git add .

# 4. Commit con messaggio descrittivo
git commit -m "Aggiornata sezione FAQ"

# 5. Pubblica
git push

# 6. Verifica il sito dopo 1-2 minuti
```

---

## Ottimizzazione Immagini

Per mantenere il repository leggero:

### Comprimi le immagini prima di caricarle

**Online:**
- [TinyPNG](https://tinypng.com/) - PNG/JPG
- [Squoosh](https://squoosh.app/) - Vari formati

**Da riga di comando:**
```bash
# Installa ImageMagick
# Su macOS: brew install imagemagick
# Su Ubuntu: sudo apt install imagemagick

# Ridimensiona e comprimi
convert input.png -resize 1200x -quality 85 output.png
```

### Dimensioni consigliate

- **Screenshot full-page:** max 1200px di larghezza
- **Screenshot sezioni:** max 800px di larghezza  
- **Icone/piccole immagini:** max 400px
- **Formato:** PNG per UI, JPG per foto

---

## Checklist Pre-Pubblicazione

Prima di rendere pubblico il sito, verifica:

- [ ] Tutti i link interni funzionano
- [ ] Le immagini sono caricate e si vedono
- [ ] Il README.md è aggiornato con tutti i link
- [ ] Hai testato su mobile e desktop
- [ ] Hai rimosso informazioni sensibili (password, API key, ecc.)
- [ ] La formattazione Markdown è corretta
- [ ] Hai aggiunto `_config.yml` se usi Jekyll
- [ ] Il file `.gitignore` esclude file non necessari

---

## Troubleshooting

### Il sito mostra 404

**Cause comuni:**
- GitHub Pages non ancora attivato → Vai su Settings → Pages
- Serve tempo → Aspetta 10 minuti dopo la prima pubblicazione
- Branch sbagliato → Verifica che Settings → Pages punti a `main`

### Le immagini non si vedono

**Soluzioni:**
- Verifica i percorsi: usa `./images/nome.png` non `/images/nome.png`
- Controlla che le immagini siano committate: `git status`
- Nomi file case-sensitive: `Login.png` ≠ `login.png`

### Il tema non si applica

- Verifica `_config.yml` sia nella root
- Nome tema corretto in `theme:`
- Aspetta 2-3 minuti dopo il push

### Modifiche non si vedono

```bash
# Forza il refresh del browser
Ctrl+Shift+R (Windows/Linux)
Cmd+Shift+R (Mac)

# Oppure svuota la cache
```

---

## Risorse Utili

- [Documentazione GitHub Pages](https://docs.github.com/pages)
- [Jekyll Docs](https://jekyllrb.com/docs/)
- [Markdown Guide](https://www.markdownguide.org/)
- [Temi Jekyll](https://jekyllthemes.io/)

---

## Prossimi Passi

Una volta pubblicato il sito:

1. Condividi il link con il team
2. Aggiungi un badge README: 
   ```markdown
   [![Docs](https://img.shields.io/badge/docs-online-success)](https://tuousername.github.io/repository)
   ```
3. Configura Google Analytics (opzionale)
4. Aggiungi un form di feedback

---

**Buona documentazione! 📚✨**
