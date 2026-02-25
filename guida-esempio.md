# Guida Rapida - MyApp Dashboard

## Indice
- [Introduzione](#introduzione)
- [Prerequisiti](#prerequisiti)
- [Primo Accesso](#primo-accesso)
- [Creare un Nuovo Progetto](#creare-un-nuovo-progetto)
- [Invitare Membri del Team](#invitare-membri-del-team)
- [Gestire le Impostazioni](#gestire-le-impostazioni)
- [FAQ](#faq)
- [Risoluzione Problemi](#risoluzione-problemi)

---

## Introduzione

Benvenuto in **MyApp**! Questa guida ti aiuterà a iniziare rapidamente con le funzionalità principali della piattaforma.

MyApp è uno strumento di gestione progetti che ti permette di:
- ✅ Organizzare task e progetti
- 👥 Collaborare con il tuo team
- 📊 Monitorare i progressi in tempo reale

**Tempo di completamento:** circa 10 minuti

---

## Prerequisiti

Prima di iniziare, assicurati di avere:

- [ ] Un account MyApp attivo
- [ ] Un browser aggiornato (Chrome, Firefox, Safari, Edge)
- [ ] Permessi di amministratore (per alcune funzionalità)

> **💡 Suggerimento:** Se non hai ancora un account, [registrati qui](https://myapp.example.com/signup)

---

## Primo Accesso

### 1. Accedi alla piattaforma

1. Vai su [https://myapp.example.com](https://myapp.example.com)
2. Inserisci le tue credenziali:
   - **Email:** la tua email registrata
   - **Password:** la password scelta in fase di registrazione

![Schermata di login](./images/login.png)

3. Clicca su **"Accedi"**

### 2. Completa il profilo

Al primo accesso ti verrà chiesto di completare il tuo profilo:

1. Carica una foto profilo (facoltativo)
2. Inserisci il tuo nome completo
3. Seleziona il tuo ruolo
4. Clicca su **"Salva e Continua"**

![Completamento profilo](./images/profilo-setup.png)

> ⚠️ **Attenzione:** Il nome inserito sarà visibile a tutti i membri del team.

---

## Creare un Nuovo Progetto

### Passo 1: Accedi alla sezione Progetti

1. Dalla dashboard principale, clicca su **"Progetti"** nel menu laterale

![Menu progetti](./images/menu-progetti.png)

2. Clicca sul pulsante **"+ Nuovo Progetto"** in alto a destra

### Passo 2: Configura il progetto

Compila i seguenti campi:

| Campo | Descrizione | Obbligatorio |
|-------|-------------|--------------|
| Nome Progetto | Il titolo del tuo progetto | ✅ Sì |
| Descrizione | Una breve descrizione | ❌ No |
| Data Scadenza | Deadline del progetto | ❌ No |
| Template | Scegli un template predefinito | ❌ No |

![Form nuovo progetto](./images/nuovo-progetto-form.png)

### Passo 3: Scegli le impostazioni

Seleziona le opzioni desiderate:

- **Visibilità:**
  - 🌍 Pubblico (visibile a tutta l'organizzazione)
  - 🔒 Privato (solo membri invitati)
  
- **Notifiche:**
  - 🔔 Attiva notifiche email
  - 📱 Attiva notifiche push

### Passo 4: Crea il progetto

1. Rivedi tutte le informazioni inserite
2. Clicca su **"Crea Progetto"**
3. Verrai reindirizzato alla dashboard del nuovo progetto

![Progetto creato con successo](./images/progetto-creato.png)

✅ **Fatto!** Il tuo progetto è ora attivo.

---

## Invitare Membri del Team

### Metodo 1: Invito via Email

1. Apri il progetto dove vuoi aggiungere membri
2. Clicca su **"Impostazioni Team"** 
3. Nella sezione "Membri", clicca su **"+ Invita"**

![Pulsante invita membri](./images/invita-membri.png)

4. Inserisci gli indirizzi email (uno per riga o separati da virgola)
5. Seleziona il ruolo:
   - **Admin:** può modificare tutto
   - **Editor:** può creare e modificare contenuti
   - **Viewer:** può solo visualizzare

6. Clicca su **"Invia Inviti"**

### Metodo 2: Link di Invito

Per invitare più persone velocemente:

1. Clicca su **"Genera Link di Invito"**
2. Seleziona il ruolo predefinito per chi userà il link
3. Imposta (opzionale) una data di scadenza
4. Copia e condividi il link

```
https://myapp.example.com/invite/abc123xyz
```

> **💡 Suggerimento:** I link di invito possono essere revocati in qualsiasi momento dalla sezione "Link Attivi"

---

## Gestire le Impostazioni

### Impostazioni Account

Accedi alle impostazioni cliccando sul tuo avatar in alto a destra → **"Impostazioni"**

![Menu impostazioni](./images/menu-impostazioni.png)

#### Modifica Email o Password

1. Vai su **"Account"** → **"Sicurezza"**
2. Per cambiare email:
   - Clicca su "Modifica Email"
   - Inserisci la nuova email
   - Conferma tramite il link ricevuto via email

3. Per cambiare password:
   - Clicca su "Cambia Password"
   - Inserisci la password attuale
   - Inserisci e conferma la nuova password

#### Preferenze Notifiche

Personalizza quando e come ricevere le notifiche:

- [ ] Nuovi commenti sui tuoi task
- [ ] Modifiche ai progetti che segui
- [ ] Menzioni nei commenti
- [ ] Digest giornaliero/settimanale

![Preferenze notifiche](./images/notifiche-settings.png)

---

## FAQ

### Come posso eliminare un progetto?

Solo gli amministratori possono eliminare progetti. Vai su Impostazioni Progetto → Zona Pericolosa → Elimina Progetto.

⚠️ **L'eliminazione è permanente e non può essere annullata.**

### Posso recuperare un task eliminato?

Sì, i task eliminati rimangono nel **Cestino** per 30 giorni. Vai su Progetti → Cestino per recuperarli.

### Quanti membri posso invitare?

Dipende dal piano:
- **Free:** fino a 5 membri
- **Pro:** fino a 50 membri
- **Enterprise:** illimitati

### L'app funziona offline?

Parzialmente. Puoi visualizzare i dati già caricati, ma le modifiche saranno sincronizzate solo quando tornerai online.

---

## Risoluzione Problemi

### Non riesco ad accedere

**Sintomo:** Messaggio "Credenziali non valide"

**Soluzioni:**
1. Verifica di aver inserito l'email corretta
2. Controlla che Caps Lock sia disattivato
3. Prova il reset password cliccando su "Password dimenticata?"
4. Svuota la cache del browser

### Le notifiche non arrivano

**Sintomo:** Non ricevo email di notifica

**Soluzioni:**
1. Controlla la cartella Spam/Posta indesiderata
2. Verifica le impostazioni notifiche nel tuo profilo
3. Assicurati che l'email sia confermata
4. Aggiungi `noreply@myapp.example.com` ai contatti

### Upload lento o fallito

**Sintomo:** I file non si caricano

**Soluzioni:**
1. Verifica la connessione internet
2. Controlla la dimensione del file (max 100MB)
3. Formati supportati: PDF, JPG, PNG, DOCX, XLSX
4. Prova a ricaricare la pagina

---

## Hai bisogno di aiuto?

Se hai altre domande:

- 📧 Email: support@myapp.example.com
- 💬 Chat dal vivo: disponibile in app (icona in basso a destra)
- 📚 Documentazione completa: [docs.myapp.example.com](https://docs.myapp.example.com)
- 🎥 Video tutorial: [YouTube Channel](https://youtube.com/myapp)

---

**Ultima modifica:** 25 Febbraio 2026  
**Versione guida:** 1.0
