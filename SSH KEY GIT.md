# SSH KEY GIT

**Obiettivo**: configurare Git in modo sicuro utilizzando **autenticazione SSH** (metodo raccomandato nel 2026) sul Git interno aziendale

#### 1. Configurazione iniziale di Git (identità globale)

Esegui questi comandi una sola volta sul tuo computer:

```shellscript
git config --global user.name "Mario Rossi"
git config --global user.email "mario.rossi@casagrande.vr.it"
```

Verifica con:

```shellscript
git config --global --list
```

#### 2. Generazione chiave SSH – Metodo raccomandato 2026

Usiamo **ed25519** (più sicuro, più veloce e con chiave più corta rispetto a RSA-4096). È lo standard de facto dal \~2022–2023 in poi.

Apri **Git Bash**, **PowerShell** o terminale Linux/macOS:

```shellscript
# Genera chiave ed25519 (consigliata)
ssh-keygen -t ed25519 -C "mattia.rossi@online.it"
```

Comportamento atteso:

* Percorso file: premi **Invio** → default `~/.ssh/id_ed25519`
* Passphrase: **premi Invio due volte** (nessuna passphrase per comodità quotidiana aziendale)

#### 3. Aggiungere la chiave pubblica su Git 

1. Visualizza la chiave pubblica (copia tutto il contenuto!)
   ```shellscript
   # Su Windows (Git Bash / PowerShell)
   cat ~/.ssh/id_ed25519.pub

   # Oppure percorso esplicito Windows
   cat "$HOME/.ssh/id_ed25519.pub"
   ```
2. Vai su: **[https://gitlab.online.it](https://gitlab.casagrande.vr.it)** → Icona profilo (in alto a destra) → **Preferences** / **Impostazioni** → **SSH Keys** (nel menu di sinistra)
3. Clicca **Add new key**
   * **Title**: metti qualcosa di riconoscibile es. “Laptop 2026”
   * **Key**: incolla **tutto** il contenuto (inclusi ssh-ed25519 e l’email finale)
   * **Usage type**: lascialo su Authentication Key (default)
   * Clicca **Add key**
4. Verifica connessione SSH

```
ssh -T git@gitlab.online.it
```

Messaggio atteso (qualcosa tipo): `Welcome to GitLab, @mrossi!`

Se appare **"Permission denied (publickey)"** → chiave non caricata correttamente o nome file sbagliato.

#### 5. Clonare un repository (conferma che SSH funziona)

```shellscript
git clone git@gitlab.online.it:gruppo-progetto/repo-esempio.git
```

Oppure se sei già dentro una cartella con repo HTTPS:

```shellscript
# Mostra URL attuale
git remote -v

# Cambia da HTTPS → SSH (metodo più comune)
git remote set-url origin git@gitlab.online.vr.it:gruppo-progetto/repo-esempio.git

# Verifica
git remote -v
```

#### Struttura file consigliata (dopo configurazione)

```
C:\Users\mrossi\
├── .ssh\
│   ├── id_ed25519          ← CHIAVE PRIVATA – MAI condividere!
│   ├── id_ed25519.pub      ← CHIAVE PUBBLICA – solo questa va su GitLab
│   └── known_hosts         ← viene popolato automaticamente
└── Desktop\
    └── progetti\
        └── casagrande\
            └── repo-esempio\   ← cartella clonata
```

#### Sicurezza – Punti chiave da ricordare

* **Mai** caricare `id_ed25519` (privata) da nessuna parte
* Cambia la passphrase o rigenera la chiave se sospetti compromissione del PC
* **Ruota le chiavi** ogni 12–24 mesi (best practice 2025–2026)
* Se usi più PC → genera una chiave diversa per ciascun dispositivo
* Disabilita eventuali vecchie chiavi RSA deboli quando possibile
