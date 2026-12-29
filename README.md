<div align="center">

<img src="img/ice-avatar.png" alt="ICE" width="96">

# ICE Armor Builder

**Suit builder per Ultima Online · Suit builder for Ultima Online**

[🇮🇹 Italiano](#-italiano) · [🇬🇧 English](#-english) · [⬇️ Download](../../releases/latest)

</div>

> ⭐ **Ti è utile? Lascia una stella!** È gratis e mi aiuta a capire se vale la pena continuare ad
> aggiornarlo.
>
> ⭐ **Find it useful? Leave a star!** It's free and helps me see whether it's worth keeping it
> updated.

---

## 🇮🇹 Italiano

### Cosa fa
Trova la migliore combinazione di armatura, gioielli e vestiti **tra i pezzi che hai già nelle
casse**. Tu scegli i bonus che vuoi, il programma cerca la suite.

- **Crea una suite da zero**, anche partendo da un pezzo a cui non vuoi rinunciare.
- **Migliora la suite che indossi**: ti dice cosa togliere e cosa mettere, senza far scendere i bonus
  che hai scelto di non perdere.
- **Cerca pezzi** nelle tue casse per nome, slot, seriale o bonus.
- **Lista dei desideri**: aggiungi un pezzo che non hai incollando lo screenshot del suo tooltip.
- **Se la suite non esiste**, ti mostra da 1 a 3 combinazioni possibili e cosa ti blocca.

È un programma per Windows, in italiano e in inglese. Non si installa e **lavora sul tuo PC**: i tuoi
CSV e le tue suite non vengono inviati a nessuno.

È pensato per lo shard **Dreams**: su altri shard i limiti dei bonus possono essere diversi, quindi
controlla i totali in gioco.

### Com'è fatto
<p align="center"><img src="img/it-risultati.png" alt="Risultati: la suite trovata con i totali" width="900"></p>

| Configurazione | Scegli i bonus | Migliora suite |
|:---:|:---:|:---:|
| <img src="img/it-configurazione.png" alt="Configurazione" width="290"> | <img src="img/it-bonus.png" alt="Scegli i bonus" width="290"> | <img src="img/it-migliora.png" alt="Migliora suite" width="290"> |

*I pezzi e il personaggio nelle immagini sono inventati.*

### Cosa ti serve
- **Windows 10 o 11**.
- **Microsoft WebView2 Runtime**: è già in Windows 11 e quasi sempre in Windows 10. Se manca, si
  scarica gratis dal sito Microsoft.
- **Uno a scelta tra ClassicAssist, Razor Enhanced e TazUO**, per creare i CSV in gioco. Gli script
  per tutti e tre sono già nello ZIP.

### Scarica e avvia
1. Apri la pagina [**Releases**](../../releases/latest) e scarica il file `ICE.Armor.Builder.vX.X.zip`.
   I file "Source code" li aggiunge GitHub da solo: non contengono il programma.
2. **Estrai lo ZIP** in una cartella. Non avviare l'exe da dentro lo ZIP.
3. Fai doppio clic su `ICE Armor Builder.exe`.

⚠️ Windows può mostrare **"Windows ha protetto il PC"**, perché il programma non ha una firma digitale
a pagamento. Se lo hai scaricato da questa pagina, clicca **Ulteriori informazioni** e poi **Esegui
comunque**. Anche qualche antivirus può segnalarlo per lo stesso motivo.

### Come si usa
1. **Crea i CSV in gioco.** Nello ZIP, apri la cartella del tuo assistant e copia i suoi tre script:

   | Assistant | Dove copiarli | Casse | Personaggio | Trova i pezzi |
   |---|---|---|---|---|
   | **ClassicAssist** | cartella `Macros` | `00 CA` | `01 CA` | `02 CA` |
   | **Razor Enhanced** | cartella `Scripts`, poi aggiungili dalla scheda degli script | `41 RECUO` | `43 RECUO` | `42 RECUO` |
   | **TazUO** | cartella `LegionScripts` | `00 TAZ` | `01 TAZ` | `02 TAZ` |

   - **Casse** legge i pezzi che hai nelle casse, tra cui il programma cerca la suite: **serve sempre**.
     Avvialo, clicca le casse una alla volta e premi **Esc** per finire.
   - **Personaggio** legge quello che indossi e le tue statistiche: **serve per "Migliora suite"**, mentre
     per creare una suite da zero è facoltativo. Togli buff e pozioni, poi avvialo: non c'è niente da
     cliccare.
   - **Trova i pezzi** si usa alla fine, quando hai salvato una suite: colora le casse che contengono i
     suoi pezzi (vedi il punto 5).
   - I primi due salvano i file nella cartella Download: `uo_items_…csv` e `uo_player_…csv`.
2. **Carica i file** nei riquadri **CSV Casse** e **CSV Player**. Il secondo serve solo se vuoi usare
   anche quello che indossi.
3. **Premi "Scegli i bonus"** e metti la spunta su quelli che ti interessano:

   | Scelta | Significato |
   |---|---|
   | Spunta + **Voglio** | obbligatorio, non scende sotto quel valore |
   | Spunta + Voglio + **Trattabile** | può scendere, il meno possibile |
   | Solo la spunta | più ce n'è, meglio è, fino al **Cap** |
   | Nessuna spunta | non conta |

4. **Premi "Trova equipaggiamento migliore"** e guarda la suite in **Risultati**. Cliccando un pezzo
   puoi toglierlo, cercare un sostituto o escluderlo; **← Indietro** annulla un passo alla volta.
5. **Trova i pezzi in gioco.** Premi **Salva suite**, poi avvia lo script **Trova i pezzi** vicino alle casse:
   legge da solo l'ultima suite salvata, colora le casse che contengono i pezzi e scrive cosa c'è in
   ognuna. Rilancialo per togliere il colore.
   - Per usare un'altra suite scrivi il suo nome in `NOME_SUITE`, in cima allo script.
   - Se non trova nessuna suite, apri il programma almeno una volta: è all'avvio che segna dove le tiene.

   💡 **Una cassa non torna del suo colore?** Rilancia lo script. Se resta colorata, **chiudi e riapri il
   client**: il colore è solo sul tuo schermo, le casse e i pezzi non vengono toccati.

Per migliorare la suite che indossi apri **Migliora suite**, carica il CSV del personaggio, spunta le
casse da controllare e premi **Cerca miglioramenti**.

### I tuoi dati
CSV e suite salvate stanno nella cartella `ICE Armor Builder - Dati`, accanto all'exe: copiala per
fare un backup. I CSV contengono i **seriali** dei tuoi oggetti, quindi non pubblicarli.

### Segnalazioni e contatti
Hai trovato un bug, hai un'idea o una domanda? Scrivimi su **Discord: `ice1603`**. Se è un bug, dimmi la
versione (è nel nome dello ZIP), quale assistant usi e cosa stavi facendo; uno screenshot aiuta (senza seriali).

### Licenza
Il programma è di **ICE**. Puoi scaricarlo e usarlo gratis **per uso personale**; non puoi modificarlo
o ridistribuirlo senza permesso. Condividere il link a questa pagina è sempre permesso. Dettagli in
[LICENSE](LICENSE); componenti di altri autori in [licenze](licenze/).

⚠️ Usa programma e script **rispettando le regole del tuo shard**. Sono forniti così come sono, senza
garanzie.

---

## 🇬🇧 English

### What it does
It finds the best combination of armour, jewellery and clothing **among the items already in your
containers**. You choose the bonuses you want, the program looks for the suit.

- **Build a suit from scratch**, even around a piece you don't want to give up.
- **Improve the suit you wear**: it tells you what to take off and what to put on, without lowering
  the bonuses you chose to keep.
- **Find pieces** in your containers by name, slot, serial or bonus.
- **Wishlist**: add a piece you don't own by pasting a screenshot of its tooltip.
- **If no suit matches**, it shows 1 to 3 possible combinations and what is holding you back.

It is a Windows program, in Italian and English. There is nothing to install and it **runs on your
PC**: your CSVs and suits are not sent to anyone.

It is built for the **Dreams** shard: bonus limits may differ on other shards, so check the totals in
game.

### What it looks like
<p align="center"><img src="img/en-risultati.png" alt="Results: the suit found, with its totals" width="900"></p>

| Setup | Choose the bonuses | Improve suit |
|:---:|:---:|:---:|
| <img src="img/en-configurazione.png" alt="Setup" width="290"> | <img src="img/en-bonus.png" alt="Choose the bonuses" width="290"> | <img src="img/en-migliora.png" alt="Improve suit" width="290"> |

*The items and the character in the pictures are made up.*

### What you need
- **Windows 10 or 11**.
- **Microsoft WebView2 Runtime**: already in Windows 11 and almost always in Windows 10. If it is
  missing, download it for free from the Microsoft website.
- **One of ClassicAssist, Razor Enhanced or TazUO**, to create the CSVs in game. The scripts for all
  three are included in the ZIP.

### Download and start
1. Open the [**Releases**](../../releases/latest) page and download `ICE.Armor.Builder.vX.X.zip`.
   GitHub adds the "Source code" files by itself: they do not contain the program.
2. **Extract the ZIP** to a folder. Don't start the exe from inside the ZIP.
3. Double-click `ICE Armor Builder.exe`.

⚠️ Windows may say **"Windows protected your PC"**, because the program has no paid digital signature.
If you downloaded it from this page, click **More info** and then **Run anyway**. Some antivirus
programs may flag it for the same reason.

The program always opens in Italian: click the **UK flag** at the top to switch to English.

### How to use it
1. **Create the CSVs in game.** In the ZIP, open your assistant's folder and copy its three scripts:

   | Assistant | Where to copy them | Containers | Character | Find the pieces |
   |---|---|---|---|---|
   | **ClassicAssist** | `Macros` folder | `00 CA` | `01 CA` | `02 CA` |
   | **Razor Enhanced** | `Scripts` folder, then add them from the scripts tab | `41 RECUO` | `43 RECUO` | `42 RECUO` |
   | **TazUO** | `LegionScripts` folder | `00 TAZ` | `01 TAZ` | `02 TAZ` |

   - **Containers** reads the items in your containers, where the program looks for the suit: **always
     needed**. Run it, click your containers one by one and press **Esc** to finish.
   - **Character** reads what you are wearing and your stats: **needed for "Improve suit"**, optional when
     building a suit from scratch. Remove buffs and potions, then run it: there is nothing to click.
   - **Find the pieces** comes last, once you have saved a suit: it colours the containers holding its
     pieces (see step 5).
   - The first two save their files in your Downloads folder: `uo_items_…csv` and `uo_player_…csv`.
2. **Load the files** in the **CSV Container** and **CSV Player** boxes. The second one is only needed
   if you also want to use what you are wearing.
3. **Press "Choose the bonuses"** and tick the ones you care about:

   | Choice | Meaning |
   |---|---|
   | Tick + **I want** | mandatory, never goes below that value |
   | Tick + I want + **Negotiable** | may go down, as little as possible |
   | Tick only | the more the better, up to the **Cap** |
   | No tick | ignored |

4. **Press "Find best suit"** and see the suit in **Results**. Click a piece to remove it, find a
   replacement or exclude it; **← Back** undoes one step at a time.
5. **Find the pieces in game.** Press **Save suit**, then run the **Find the pieces** script near your
   containers: it reads the last saved suit by itself, colours the containers holding its pieces and
   lists what is in each of them. Run it again to remove the colour.
   - To use another suit, write its name in `NOME_SUITE`, at the top of the script.
   - If it finds no suit, open the program at least once: it notes where it keeps them when it starts.

   💡 **A container doesn't get its colour back?** Run the script again. If it stays coloured, **close and
   reopen the client**: the colour is only on your screen, your containers and items are not touched.

To improve the suit you wear, open **Improve suit**, load your character's CSV, tick the containers to
check and press **Search improvements**.

### Your data
CSVs and saved suits are kept in the `ICE Armor Builder - Dati` folder, next to the exe: copy it to
make a backup. The CSVs contain the **serials** of your items, so don't publish them.

### Bug reports and contact
Found a bug, or have an idea or a question? Message me on **Discord: `ice1603`**. For a bug, tell me the
version (it is in the ZIP name), which assistant you use and what you were doing; a screenshot helps (without serials).

### License
The program belongs to **ICE**. You may download and use it for free **for personal use**; you may not
modify or redistribute it without permission. Sharing the link to this page is always allowed. Details
in [LICENSE](LICENSE); components by other authors in [licenze](licenze/).

⚠️ Use the program and the scripts **within your shard's rules**. They are provided as is, without
warranty.

---

<div align="center">

**Scripted by ICE** · ⭐ se ti è utile · ⭐ if it helps you

</div>
