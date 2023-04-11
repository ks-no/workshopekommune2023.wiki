# SvarUt oppgave

1. Lage SvarUt konto
3. Sende brev via manuell forsendelse
4. Se om brevet er komt fram


## Lage SvarUt konto

1. Gå til https://forvaltning.fiks.test.ks.no/fiks-konfigurasjon/tjenester 
2. Ta i bruk SvarUt og signer avtale (Signer med testbrukeren din).
3. Opprett konto ![Opprett konto](svarut_konto.png)
4. Følg wizard
   1. Gi kontoen et navn
   2. Legg inn en fiktiv returadresse (orgnr trenger ikke stemme)
   3. Velg printleverandør, ingenting blir sendt til grafisk digital i test.
   4. Trykk opprett konto
   5. Forside tekst kan en legge inn hvis en ønsker
   6. Varling til altinn for å teste sending til altinn
   7. Digital postkasse til innbyggere, bruk ks sitt orgnr i test: 971032146. I produksjon må kommunen sjølv ha avtale med Digdir om bruk av digital post til innbyggere.
   8. Aktiver konto !!!! ![Aktiver konto](svarut_aktiver.png)
9. Velg fanen brukere ![Legg til bruker](svarut_brukere.png)
10. Legg til en bruker, bruk fødselsnummeret du fikk utlevert.
11. Gi brukeren tilgang til å lese og sende brev. ![Gi tilgang](svarut_tilgang.png)


## Sette opp test bruker for mottak

En må velge postkasse eller en kan bruke altinn. Hvis en ønsker å bruke altinn velger en ikke postkasse.
Gå til enten digipost eller eboks sine testmiljø å lag en konto:
* Digipost postkasse: https://www.difitest.digipost.no/
* eBoks postkasse: http://demo2-www.e-boks.no/default.aspx

Sjekk at postkasse er registrert i begge testmiljø:
https://brukerprofil-ver2.difi.no/minprofil/ og https://brukerprofil-ver1.difi.no/minprofil/

Digdir har 2 testmiljø for KRR og idporten, de forskjellige leverandørene bruker forskjellig testmiljø. Derfor må en sjekke i begge.

## Sende brev
1. Gå til SvarUt test https://test.svarut.ks.no/
2. Velg logg inn
3. I menyen på toppen velg "send forsendelse"
4. Velg send til en eller flere mottakere
5. Fyll inn en tittel
6. Last opp en pdf fil. Eventuelt bruk denne Small.pdf
7. Legg til mottaker, bruk fødselsnummer på testbruker og skriv inn en fiktiv adresse.
8. Trykk "Start utsending" ![Send](svarut_send.png)


## Se brevet i loggen

1. Velg forsendelser i menyen
2. Se om du finner forsendelsen du nettopp sendte. ![Forsendelser](svarut_forsendelser.png)

## Sjekk om brevet er komt fram

* Hvis du ikke valgte postkasse se i Altinn https://tt02.altinn.no
* Digipost postkasse: https://www.difitest.digipost.no/
* eBoks postkasse: http://demo2-www.e-boks.no/default.aspx