# Min kommune oppgave

1. Legg ut forsendelser sendt via SvarUt
3. Lag en integrasjon for fagsystem som kan legge ut data.
4. Lag lenker på kommunale tjenester
5. Lag lenker på eiendom

## Legg ut forsendelser sendt via SvarUt

1. Gå til https://forvaltning.fiks.test.ks.no/fiks-konfigurasjon/tjenester og aktiver tjenesten "Minkommune: Innsyn" og signer tjenestevedlegg (Signer med testbrukeren din).
2. Finn integrasjon SvarUT og legg denne til. ![SvarUt](minkommune_svarut.png) SvarUt vil nå få tilgang til å legge ut forsendelser på min kommune. 
3. Trykk konfigurer på SvarUt ![SvarUT konfigurer](minkommune_svarut_konfigurer.png)
4. Nå kan du velge hvilke kontoer i SvarUt du vil se data fra. Aktiver kontoene du har laget før. Du skal da få opp hvor mange forsendelser som er lagt ut: ![Svarut Forsendelser](minkommune_svarut_forsendelser.png)
5. Gå til https://min.fiks.test.ks.no nå vil du kunne se forsendelser fra test kommunen din.

## Lag en integrasjon for fagsystem som kan legge ut data.

For at et Fagsystem skal kunne publisere data på min kommune må det ha lages en Integrasjon og denne må få tilgang til å legge ut data.
Vi har ikke noe fagsystem som kan koples opp så dette blir en litt teoretisk oppgave.

1. Gå til https://forvaltning.fiks.test.ks.no/fiks-konfigurasjon/tjenester og aktiver tjenesten "Minkommune: Innsyn" og signer tjenestevedlegg. (der som ikke du allerede har signert)
2. Velg "Opprett integrasjon"
3. Fyll ut et navn som identifiserer dette fagsystemet.
4. Fyll ut orgnr til maskinporten klienten. Dette vil som oftest være orgnr til den organisasjonen som drifter fagsystemet. Kommunens, eller leverandøren som drifter fagsystemet. I test nå kan du f.eks skrive 999999999
5. Skriv eventuelt en beskrivelse Og "gå videre"
6. Trykk "Opprett og generer passord"
7. Kopier "Integrasjons ID" og "Integrasjonspassord" og legge dette inn i det fiktive fagsystemet.
8. Trykk "Gå videre"
9. Gi fagsystemt tilgang "Innsyn-indeksering" Hvis det skal laste opp data til min kommune.

## Lag lenker på kommunale tjenester

1. Gå til https://forvaltning.fiks.test.ks.no/fiks-konfigurasjon/tjenester og aktiver tjenesten "Minkommune: Kommunale tjenester" og signer tjenestevedlegg.
2. Velg "Opprett lenke til kommuneale tjenester"
3. Her kan du legge inn en fin lenke, og bestemme om denne skal vises for personer eller organisajoner.
4. Lenke som er merket som favoritt vil få prioritet på framsida.
5. Gå til https://min.fiks.test.ks.no og se om du får opp lenkene under kommunale tjenester. (Kommunen som er valgt på framsida er basert på hvor du har mest data)

## Lag lenker på eiendom

Vi har dessverre ikke koplet opp eiendommer til testbrukerene så disse lenkene vil ikke vises i test.

1. Gå til https://forvaltning.fiks.test.ks.no/fiks-konfigurasjon/tjenester og aktiver tjenesten "Minkommune: Mine eiendommer" og signer tjenestevedlegg.
2. Velg "Legg til en lenke"
3. Fyll ut tekst og en url
4. Legg merke til at her kan du lage urler som fyller inn ider fra eiendomen du står på. F.eks vil 	http://www.bergenskart.no/braplan/index.jsp?sokeier={knr}&doMSearch=true&setKommune=true&gnr={gnr}&bnr={bnr}&fnr={fnr} automatisk vise planer for eiendomen i Bergen kommune. https://seeiendom.kartverket.no/eiendom/{knr}/{gnr}/{bnr}/{fnr}/{snr} Vil gå direkte til eiendommen i "se eiendom".