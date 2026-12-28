# NuAnda Custos

**Seguretat del correu a l'Outlook.** NuAnda Custos revisa els correus de l'Outlook i t'avisa dels que semblen un engany: remitents que es fan passar per altres, enllaços que porten a un altre lloc, adjunts disfressats i factures amb el compte bancari canviat. Veuràs un risc de 0 a 100, els motius i què has de fer.

[Pàgina del programa i prova gratuïta de 3 dies](https://nuanda2.com/programari/nuanda-custos) · En castellà: [README.md](README.md) · En italià: [README.it.md](README.it.md)

> En aquest repositori hi ha la documentació de NuAnda Custos: què fa, preguntes freqüents i avisos d'errors. Aquí no es descarrega el programa.

![NuAnda Custos](https://nuanda2.com/img/nuanda-custos-portada-ca.webp)

## Què és un detector de phishing

El phishing, o pesca de credencials, és un correu que es fa passar per algú de confiança perquè donis una contrasenya, obris un fitxer o paguis on no toca. Un **detector de phishing** revisa aquest missatge i busca els senyals que a primera vista s'escapen: una lletra canviada a l'adreça, un enllaç que diu una cosa i n'obre una altra, una pressa que no toca.

NuAnda Custos fa aquesta revisió dins de l'Outlook. No es limita a posar una etiqueta: t'explica què ha vist, perquè puguis decidir tu.

## Factures falses i comptes bancaris canviats

És un dels enganys més cars per a una empresa. Arriba la factura d'un proveïdor de sempre, amb l'import correcte i un avís: «hem canviat de banc». El compte és de l'estafador.

Custos llegeix les dades de pagament al text, als PDF i a les imatges. Quan confirmes el compte d'un proveïdor, el recorda. Si més endavant n'arriba un de diferent, t'ho diu abans que paguis.

![Resum de NuAnda Custos: risc crític i senyals de pagament desviat en un correu amb una factura](https://nuanda2.com/img/nuanda-custos-frode-ca.webp)

![Pagaments i factures a NuAnda Custos: canvi de compte anunciat i IBAN mai verificat](https://nuanda2.com/img/nuanda-custos-pagamenti-ca.webp)

Abans de pagar a un compte nou, truca sempre al proveïdor a un número que ja tenies, mai al que surt en aquell correu.

## Remitents que n'imiten d'altres i enllaços trampa

Un nom conegut no demostra res: qualsevol el pot escriure. El que compta és l'adreça real i si el missatge supera els controls d'autenticació. Custos mira totes dues coses i t'avisa quan un domini s'assembla massa a un altre, com rnicrosoft.com, amb erra i ena en lloc de ema.

![Remitent i identitat a NuAnda Custos: el domini n'imita un altre i el remitent no està autenticat](https://nuanda2.com/img/nuanda-custos-mittente-ca.webp)

![Enllaços d'un correu de phishing a NuAnda Custos, amb l'adreça que obren de debò](https://nuanda2.com/img/nuanda-custos-collegamenti-ca.webp)

També llegeix per tu els codis QR de les imatges, sense visitar-los, i t'ensenya l'adreça que amaguen.

## Com es llegeix el risc

El resultat és un número de 0 a 100. A sota hi ha els motius, del més greu al més lleu, i cadascun diu què has de fer.

![Un correu normal revisat amb NuAnda Custos, sense senyals de frau](https://nuanda2.com/img/nuanda-custos-email-normale-ca.webp)

Si saps que un remitent és de confiança, ho pots indicar i Custos ho té en compte.

## Amb quin Outlook funciona

- **Outlook clàssic per a Windows.** S'instal·la un programa. Revisa els correus quan arriben i abans d'enviar-los, amb qualsevol compte que tinguis a l'Outlook.
- **Outlook web, el nou Outlook i l'Outlook per a Mac.** S'afegeix com a complement. Revisa el correu que tens obert, en bústies de Microsoft 365 i Outlook.com.
- **Outlook per a Android.** És el mateix complement: l'afegeixes a l'Outlook web i, al cap d'uns minuts, apareix al telèfon amb la mateixa bústia de Microsoft 365 o Outlook.com. Obre el correu, toca els tres punts i tria «Comprova amb Custos».
- **Programa per a Mac.** Va a part. Connectes les teves bústies IMAP i, mentre és obert, revisa la safata d'entrada de totes i t'avisa quan arriba un correu perillós. També obre correus desats com a fitxers .eml. Les bústies de Microsoft 365 i Outlook.com no s'hi connecten: per a aquestes es fa servir el complement, bústia per bústia. Necessita un Mac amb processador Apple (M1 o posterior) i macOS 13 o posterior.

Al programa per a Mac, les bústies es connecten així:

1. Obre **NuAnda Custos** des de la carpeta Aplicacions, no des de l’Outlook: és un programa a part.
2. Prem **«Connecta les teves bústies»**.
3. Escriu l’adreça i la contrasenya de la bústia i prem **«Connecta»**. Gmail, iCloud i Yahoo demanen una contrasenya d’aplicació.
4. Per a les altres bústies, prem **«+ Afegeix un compte»** a la columna de l’esquerra.

Els correus apareixen sols: primer els últims 60 de cada bústia i després els nous, amb una comprovació cada minut. Fes clic en un correu per veure’n el resultat.

Està en català, castellà, italià i anglès.

## Com començar en cinc minuts

1. **Demana la prova** amb el teu correu o tria un pla.
2. **Obre l'enllaç** que t'enviem i instal·la Custos al teu Outlook. La pàgina et guia segons la versió que facis servir.
3. **Enganxa el codi** a la pàgina «Llicència» de Custos.
4. **Obre un correu** i mira el resultat.

Si a la teva empresa els complements els gestiona un administrador, l'haurà d'afegir aquesta persona. Si cal, l'ajudem.

## Què no fa Custos

Cap eina reconeix tots els enganys, i convé dir-ho clar:

- Un risc baix no és cap garantia. Si alguna cosa no et quadra, confirma-ho per telèfon.
- No substitueix l'antivirus ni les còpies de seguretat.
- A l'Outlook web, al nou Outlook, a l'Outlook per a Mac i a l'Outlook per a Android, el control comença quan obres el tauler: no revisa la bústia pel seu compte.
- A l'Outlook per a Android no comprova l'autenticació del remitent (SPF, DKIM i DMARC), i és possible que tampoc els adjunts ni els codis QR. Custos et diu què no ha pogut revisar: abans de pagar, comprova aquell correu a l'ordinador.
- El text de dins de les imatges es llegeix amb un model en anglès; per això pot fallar amb accents i lletres especials.

Si també vols protegir el web, els accessos i les còpies, ho fem nosaltres amb el servei de ciberseguretat per a empreses. I si gestiones webs com a professional, mira NuAnda Vigil.

## Els teus correus es queden amb tu

Custos analitza els missatges al teu dispositiu. El que necessita recordar, com ara els remitents coneguts i els comptes aprovats, ho desa allà, xifrat, i ho pots esborrar quan vulguis.

Per comprovar la llicència, NuAnda només rep el codi, la versió del programa i un identificador que no permet saber quina és la teva adreça.

## Què fa

- **Remitent i identitat.** Compara el nom amb l'adreça real, descobreix els dominis que n'imiten d'altres i llegeix els resultats SPF, DKIM i DMARC.
- **Factures i comptes bancaris.** Busca els IBAN al text, als PDF i a les imatges, i t'avisa si un proveïdor canvia de compte.
- **Enllaços i codis QR.** T'ensenya on porten de debò, sense que els hagis d'obrir.
- **Adjunts disfressats.** Detecta els fitxers que amaguen què són, per exemple un programa que sembla un PDF.
- **Motius clars.** Cada avís diu què ha trobat, quina gravetat té i què convé fer.
- **Anàlisi al teu dispositiu.** Els correus i els adjunts no surten del teu equip per analitzar-se.

## Per a qui és

Per a empreses, despatxos, comerços i administracions que reben factures i pagaments per correu, i per a qualsevol persona que faci servir l'Outlook i vulgui una segona opinió abans de fer clic. No cal saber d'informàtica.

## Sistemes

Windows, macOS, Android, Web

## Preguntes freqüents

**Funciona amb Gmail o altres correus?**  
A l'Outlook clàssic per a Windows, sí: revisa qualsevol compte que hi tinguis configurat. A l'Outlook web, al nou Outlook, a l'Outlook per a Mac i a l'Outlook per a Android funciona només amb bústies de Microsoft: Microsoft 365 i Outlook.com, també Hotmail, Live i MSN. En aquestes versions no revisa comptes de Gmail ni d'altres que hagis afegit a l'Outlook. Al Mac pots connectar aquests altres comptes per IMAP al programa a part; Gmail, iCloud i Yahoo demanen una contrasenya d'aplicació.

**Puc fer servir Custos al mòbil?**  
Sí, a l'Outlook per a Android. No és una aplicació a part: és el complement que afegeixes a l'Outlook web, i fa servir la mateixa llicència de la bústia. Els comptes que aproves a l'ordinador no apareixen al telèfon, perquè es desen a cada dispositiu.

**NuAnda pot llegir els meus correus?**  
No. L'anàlisi es fa al teu dispositiu, i ni el contingut ni els adjunts s'envien a NuAnda.

**Substitueix l'antivirus?**  
No. L'antivirus protegeix l'ordinador dels programes nocius. Custos t'ajuda a reconèixer els correus que intenten enganyar-te. Es complementen.

**Si el risc és baix, me'n puc refiar?**  
Vol dir que Custos no ha trobat senyals importants, no que el correu sigui segur. Abans de pagar a un compte nou, confirma-ho sempre per telèfon.

**Què passa quan s'acaben els 3 dies de prova?**  
Custos deixa de revisar els correus i t'ho diu. No es cobra res. Si vols continuar, compres un pla i enganxes el codi nou.

**Com es compten les bústies i els ordinadors?**  
Amb el complement compta cada bústia, una sola vegada, encara que la facis servir en diversos equips i també al telèfon. Amb el programa per a Windows o Mac compta cada ordinador.

**Puc passar la llicència a un altre ordinador?**  
Sí. Escriu-nos i alliberem l'anterior.

**Quina diferència hi ha entre els plans?**  
Només el nombre de bústies o ordinadors. Les funcions són les mateixes a tots.

**Windows o Mac mostren un avís quan instal·lo Custos, és normal?**  
Sí. Els instal·ladors encara no porten la signatura de Microsoft ni la d'Apple, i la primera vegada el sistema et pot demanar confirmació. Baixa'ls sempre des de l'enllaç que t'enviem per correu. Amb el complement per a l'Outlook web, el nou Outlook i l'Outlook per a Mac no cal baixar cap programa.

**És un producte de Microsoft?**  
No. El desenvolupa NuAnda i funciona amb l'Outlook. Microsoft i Outlook són marques de Microsoft.

## Novetats

**Versió actual: 0.5.0.** Totes les versions: [CHANGELOG.ca.md](CHANGELOG.ca.md).

### 0.5.0

- Al Mac connectes les teves bústies IMAP i Custos revisa la safata d’entrada de totes, amb un avís quan arriba un correu perillós. Les contrasenyes es desen xifrades al teu Mac.
- El control continua mentre el programa és obert, també amb la finestra tancada. Les bústies de Microsoft 365 i Outlook.com es revisen amb el complement de l’Outlook.
- Abans d’actualitzar al Mac, surt de Custos amb Cmd+Q.

### 0.4.0

- Outlook per a Windows: elimines un correu amb un sol clic, sense confirmació. El botó és a la part superior del tauler, sota els avisos de risc i a la finestra que avisa d’un correu perillós.
- El correu no es queda a la carpeta d’elements suprimits. Amb Microsoft 365, el servidor el pot conservar uns dies més.

### 0.3.9

- El resultat del control antispam es veu sempre, i la pàgina «Antispam» en mostra els detalls.
- Outlook per a Windows: pots eliminar el correu obert sense que es quedi a la paperera. Custos et demana abans una confirmació. Amb Microsoft 365, el servidor el pot conservar uns dies més.

## Has trobat un error o vols una funció?

Obre un avís a [Issues](../../issues) indicant la versió del programa, el sistema i què ha passat. No hi posis contrasenyes ni dades d'accés. No publiquis a Issues correus, adreces ni comptes bancaris reals.

---

© NuAnda SEO Consulting S.L. · [nuanda2.com](https://nuanda2.com)
