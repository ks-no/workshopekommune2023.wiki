# Send sms oppgave

Det blir ikke sendt SMS fra testmiljøet, vi faker utsending i test.

1. Lage sms konto
3. Send sms til en eller flere personer
4. Send sms til 50.000 personer

## Lag sms konto

1. Gå til https://forvaltning.fiks.test.ks.no/fiks-konfigurasjon/tjenester og aktiver tjenesten Fiks melding og signer tjenestevedlegg (Signer med testbrukeren din). (hvis dette ikke er gjort i andre oppgaver)
2. Velg konfigurere SMS-kontoer ![Sms konto](smskonto.png)
3. Opprett ny konto
4. Finn et passende navn
5. Velg en konteringskode, for fordeling av kostnader på konteringskoder (ikke nødvendig)
6. Skriv inn avsender. Avsender av en sms kan være et telefonnummer eller opptil 11 bokstaver.
7. Trykk "opprett konto"
8. Nå får en opp forskjellige faner, velg brukere
9. Legg til din testbruker som bruker.


## Send sms til noen få

1. Gå til https://forvaltning.fiks.test.ks.no
2. Velg Send SMS ![Send sms](sendsms.png)
3. Velg en konto hvis du har laget flere
4. Nå får du opp en liste over utsendelser. Listen vil være tom før du har sendt noen.
5. Trykk "opprett ny utsendelse"
6. Velg "legg til mottakere manuelt"
7. Nå kan du legge til fødselsnummer på testbrukere, eller du kan taste inn et telefonnummer. Bruk gjerne din testbruker og kanskje naboen sin.
8. Fyll ut tekst på smsen og trykk send. ![sms](smsmanuell.png)"
9. Nå ser en utsendelsen og kan trykke på vis status for å se hvor mange sms som er sendt.


## Send sms til mottakere med excel fil

1. Gå til https://forvaltning.fiks.test.ks.no
2. Velg Send SMS ![Send sms](sendsms.png)
3. Velg en konto hvis du har laget flere
4. Nå får du opp en liste over utsendelser. Listen vil være tom før du har sendt noen.
5. Trykk "opprett ny utsendelse"
6. Velg "Legg til mottakere med excel"
7. Her kan en laste ned mal for mottakere i excel. Fyll inn fødselsnummer og/eller telefonnummer i fila og last den opp igjen.
8. Eventuelt kan du bruke denne excel filen med [50.000](mottakere_50000.xlsx) fødselsnummer, eller excelfil med [10000](mottakere_10000.xlsx) telefonnummer
9. Når behandler brukere når 100% trykker du gå videre.
10. Nå kan en rydde opp i feil i mottaker listen, duplikate telefonnummer, ugyldige telefonnummer osv. ![sms](sms_feil.png)
11. Når listen er ryddet kan en gå videre. ![sms](sms1.png)
12. Fyll inn sms tekst og trykk send. ![sms](sms2.png)
13. Da blir smsene sendt, tid for en liten kaffe.

