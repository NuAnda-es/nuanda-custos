# NuAnda Custos

**Sicurezza della posta in Outlook.** NuAnda Custos controlla le email di Outlook e ti avvisa di quelle che sembrano una truffa: mittenti che si spacciano per altri, link che portano altrove, allegati mascherati e fatture con l'IBAN cambiato. Vedi un rischio da 0 a 100, i motivi e che cosa fare.

[Pagina del programma e prova gratuita di 3 giorni](https://nuanda2.com/it/software/nuanda-custos) · In spagnolo: [README.md](README.md) · In catalano: [README.ca.md](README.ca.md)

> In questo repository c'è la documentazione di NuAnda Custos: cosa fa, domande frequenti e segnalazioni di errori. Qui non si scarica il programma.

![NuAnda Custos](https://nuanda2.com/img/nuanda-custos-portada-it.webp)

## Che cos'è un'email di phishing

È un messaggio che si spaccia per qualcuno di cui ti fidi, per farti dare una password, aprire un file o pagare sul conto sbagliato. Le **email phishing** di oggi sono scritte bene e a colpo d'occhio sembrano vere. A tradirle sono i dettagli: una lettera cambiata nell'indirizzo, un link che dice una cosa e ne apre un'altra, una fretta insolita.

NuAnda Custos cerca questi segnali dentro Outlook. Non si limita a mettere un'etichetta: ti spiega che cosa ha visto, così decidi tu.

## Fatture false e IBAN cambiato

È una delle truffe che costano di più alle aziende. Arriva la fattura di un fornitore di sempre, con l'importo giusto e un avviso: «abbiamo cambiato banca». Il conto è del truffatore.

Custos legge i dati di pagamento nel testo, nei PDF e nelle immagini. Quando confermi il conto di un fornitore, lo ricorda. Se più avanti ne arriva uno diverso, te lo dice prima che tu paghi.

![Riepilogo di NuAnda Custos: rischio critico e segnali di pagamento dirottato in un'email con una fattura](https://nuanda2.com/img/nuanda-custos-frode-it.webp)

![Pagamenti e fatture in NuAnda Custos: cambio di conto annunciato e IBAN mai verificato](https://nuanda2.com/img/nuanda-custos-pagamenti-it.webp)

Prima di pagare su un conto nuovo, chiama sempre il fornitore a un numero che avevi già, mai a quello scritto in quell'email.

## Mittenti che ne imitano altri e link trappola

Un nome conosciuto non dimostra niente: chiunque può scriverlo. Contano l'indirizzo vero e i controlli di autenticazione. Custos guarda entrambe le cose e ti avvisa quando un dominio somiglia troppo a un altro, come rnicrosoft.com, con erre ed enne al posto della emme.

![Mittente e identità in NuAnda Custos: il dominio ne imita un altro e il mittente non è autenticato](https://nuanda2.com/img/nuanda-custos-mittente-it.webp)

![Link di un'email phishing in NuAnda Custos, con l'indirizzo che aprono davvero](https://nuanda2.com/img/nuanda-custos-collegamenti-it.webp)

Legge anche i codici QR nelle immagini, senza visitarli, e ti mostra l'indirizzo che nascondono.

## Come si legge il rischio

Il risultato è un numero da 0 a 100. Sotto ci sono i motivi, dal più grave al più lieve, e ognuno dice che cosa fare.

![Un'email normale controllata con NuAnda Custos, senza segnali di frode](https://nuanda2.com/img/nuanda-custos-email-normale-it.webp)

Se sai che un mittente è affidabile, puoi indicarlo e Custos ne tiene conto.

## Con quale Outlook funziona

- **Outlook classico per Windows.** Si installa un programma. Controlla le email quando arrivano e prima dell'invio, con qualsiasi account che hai in Outlook.
- **Outlook sul web, nuovo Outlook e Outlook per Mac.** Si aggiunge come componente. Controlla l'email aperta, nelle caselle Microsoft 365 e Outlook.com.
- **Outlook per Android.** È lo stesso componente: lo aggiungi in Outlook sul web e dopo qualche minuto compare sul telefono, con la stessa casella Microsoft 365 o Outlook.com. Apri l'email, tocca i tre puntini e scegli «Controlla con Custos».
- **Programma per Mac.** È a parte. Colleghi le tue caselle IMAP e, finché è aperto, controlla la posta in arrivo di tutte e ti avvisa quando arriva un'email pericolosa. Apre anche le email salvate come file .eml. Le caselle Microsoft 365 e Outlook.com non si collegano qui: per quelle si usa il componente, casella per casella. Serve un Mac con processore Apple (M1 o successivo) e macOS 13 o successivo.

Nel programma per Mac le caselle si collegano così:

1. Apri **NuAnda Custos** dalla cartella Applicazioni, non da Outlook: è un programma a parte.
2. Premi **«Collega le tue caselle»**.
3. Scrivi l’indirizzo e la password della casella, poi premi **«Collega»**. Gmail, iCloud e Yahoo chiedono una password per le app.
4. Per le altre caselle premi **«+ Aggiungi account»** nella colonna a sinistra.

Le email compaiono da sole: prima le ultime 60 di ogni casella, poi le nuove, con un controllo ogni minuto. Clicca su un’email per vedere il risultato.

È in italiano, spagnolo, catalano e inglese.

## Come iniziare in cinque minuti

1. **Chiedi la prova** con la tua email o scegli un piano.
2. **Apri il link** che ti inviamo e installa Custos nel tuo Outlook. La pagina ti guida in base alla versione che usi.
3. **Incolla il codice** nella pagina «Licenza» di Custos.
4. **Apri un'email** e guarda il risultato.

Se in azienda i componenti aggiuntivi li gestisce un amministratore, dovrà aggiungerlo quella persona. Se serve, la aiutiamo.

## Che cosa non fa Custos

Nessuno strumento riconosce tutte le truffe, ed è giusto dirlo chiaramente:

- Un rischio basso non è una garanzia. Se qualcosa non ti torna, chiedi conferma per telefono.
- Non sostituisce l'antivirus né le copie di sicurezza.
- In Outlook sul web, nel nuovo Outlook, in Outlook per Mac e in Outlook per Android il controllo parte quando apri il pannello: non controlla la casella da solo.
- In Outlook per Android non controlla l'autenticazione del mittente (SPF, DKIM e DMARC), e può non riuscire a controllare gli allegati e i codici QR. Custos ti dice che cosa non ha potuto verificare: prima di pagare, controlla quell'email sul computer.
- Il testo dentro le immagini si legge con un modello in inglese, quindi può sbagliare con gli accenti e le lettere speciali.

Se vuoi proteggere anche il sito, gli accessi e le copie, ce ne occupiamo noi con il servizio di cybersicurezza per aziende. E se gestisci siti per lavoro, guarda NuAnda Vigil.

## Le tue email restano a te

Custos analizza i messaggi sul tuo dispositivo. Quello che deve ricordare, come i mittenti conosciuti e i conti approvati, lo salva lì, cifrato, e puoi cancellarlo quando vuoi.

Per controllare la licenza, NuAnda riceve solo il codice, la versione del programma e un identificativo che non permette di risalire al tuo indirizzo.

## Cosa fa

- **Mittente e identità.** Confronta il nome con l'indirizzo vero, scopre i domini che ne imitano altri e legge gli esiti SPF, DKIM e DMARC.
- **Fatture e conti bancari.** Cerca gli IBAN nel testo, nei PDF e nelle immagini, e ti avvisa se un fornitore cambia conto.
- **Link e codici QR.** Mostra dove portano davvero, senza che tu debba aprirli.
- **Allegati mascherati.** Scopre i file che nascondono che cosa sono, per esempio un programma che sembra un PDF.
- **Motivi chiari.** Ogni avviso dice che cosa ha trovato, quanto è grave e che cosa conviene fare.
- **Analisi sul tuo dispositivo.** Le email e gli allegati non escono dal tuo computer per essere analizzati.

## Per chi è

Per aziende, studi, negozi ed enti pubblici che ricevono fatture e pagamenti via email, e per chiunque usi Outlook e voglia un secondo parere prima di fare clic. Non serve essere esperti di informatica.

## Sistemi

Windows, macOS, Android, Web

## Domande frequenti

**Funziona con Gmail o altre caselle?**  
In Outlook classico per Windows, sì: controlla qualsiasi account configurato. In Outlook sul web, nel nuovo Outlook, in Outlook per Mac e in Outlook per Android funziona solo con le caselle Microsoft: Microsoft 365 e Outlook.com, anche Hotmail, Live e MSN. In queste versioni non controlla gli account Gmail né gli altri che hai aggiunto a Outlook. Sul Mac puoi collegare questi altri account via IMAP nel programma a parte; Gmail, iCloud e Yahoo chiedono una password per le app.

**Posso usare Custos sul telefono?**  
Sì, in Outlook per Android. Non è un'app a parte: è il componente che aggiungi in Outlook sul web, e usa la stessa licenza della casella. I conti che approvi sul computer non compaiono sul telefono, perché restano salvati su ogni dispositivo.

**NuAnda può leggere le mie email?**  
No. L'analisi avviene sul tuo dispositivo: né il contenuto né gli allegati vengono inviati a NuAnda.

**Sostituisce l'antivirus?**  
No. L'antivirus protegge il computer dai programmi dannosi. Custos ti aiuta a riconoscere le email che cercano di ingannarti. Si completano a vicenda.

**Se il rischio è basso posso fidarmi?**  
Vuol dire che Custos non ha trovato segnali importanti, non che l'email sia sicura. Prima di pagare su un conto nuovo, chiedi sempre conferma per telefono.

**Che cosa succede alla fine dei 3 giorni di prova?**  
Custos smette di controllare le email e te lo dice. Non viene addebitato nulla. Se vuoi continuare, acquisti un piano e incolli il nuovo codice.

**Come si contano le caselle e i computer?**  
Con il componente aggiuntivo conta ogni casella, una volta sola, anche se la usi su più computer e sul telefono. Con il programma per Windows o Mac conta ogni computer.

**Posso spostare la licenza su un altro computer?**  
Sì. Scrivici e liberiamo quello precedente.

**Che differenza c'è tra i piani?**  
Solo il numero di caselle o computer. Le funzioni sono le stesse per tutti.

**Windows o Mac mostrano un avviso durante l'installazione: è normale?**  
Sì. I programmi di installazione non hanno ancora la firma di Microsoft né quella di Apple, e la prima volta il sistema può chiederti una conferma. Scaricali sempre dal link che ti inviamo per email. Con il componente aggiuntivo per Outlook sul web, il nuovo Outlook e Outlook per Mac non serve scaricare nessun programma.

**È un prodotto Microsoft?**  
No. Lo sviluppa NuAnda e funziona con Outlook. Microsoft e Outlook sono marchi di Microsoft.

## Novità

**Versione attuale: 0.5.0.** Tutte le versioni: [CHANGELOG.it.md](CHANGELOG.it.md).

### 0.5.0

- Sul Mac colleghi le tue caselle IMAP e Custos controlla la posta in arrivo di tutte, con un avviso quando arriva un’email pericolosa. Le password restano cifrate sul tuo Mac.
- Il controllo continua finché il programma è aperto, anche con la finestra chiusa. Le caselle Microsoft 365 e Outlook.com si controllano con il componente di Outlook.
- Prima di aggiornare sul Mac, esci da Custos con Cmd+Q.

### 0.4.0

- Outlook per Windows: elimini un’email con un solo clic, senza conferma. Il pulsante è in alto nel pannello, sotto gli avvisi di rischio e nella finestra che avvisa di un’email pericolosa.
- L’email non resta nella posta eliminata. Con Microsoft 365 il server può conservarla ancora per qualche giorno.

### 0.3.9

- L’esito del controllo antispam si vede sempre, e la pagina «Antispam» ne mostra i dettagli.
- Outlook per Windows: puoi eliminare l’email aperta senza che resti nel cestino. Custos ti chiede prima una conferma. Con Microsoft 365 il server può conservarla ancora per qualche giorno.

## Hai trovato un errore o vuoi una funzione?

Apri una segnalazione in [Issues](../../issues) indicando versione del programma, sistema e cosa è successo. Non inserire password né dati di accesso. Non pubblicare nelle Issues email, indirizzi né conti bancari reali.

---

© NuAnda SEO Consulting S.L. · [nuanda2.com/it/](https://nuanda2.com/it/)
