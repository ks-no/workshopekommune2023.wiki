# eDialog oppgave

Denne oppgaven krever at [SvarUt oppgaven](SvarUT) er utført.

1. Lage edialog mottaker
3. Sende brev til en edialog mottaker

## Lag edialog mottaker

1. Gå til https://forvaltning.fiks.test.ks.no/fiks-konfigurasjon/tjenester og aktiver tjenesten Fiks melding og signer tjenestevedlegg (Signer med testbrukeren din). (hvis dette ikke er gjort i andre oppgaver)
2. Velg konfigurere eDialob
3. Velg Opprett mottaker
4. Fyll inn orgnr, dette må være gyldig orgnr dette må en finne i tenor testdatabasen for testmiljøet. https://testdata.skatteetaten.no/web/testnorge/soek/brreg-er-fr ![Tenor](tenor.png)
5. Fyll inn en fiktiv adresse
6. Da er mottaker opprettet ![mottaker](mottaker.png)

## Sende inn forsendelse via eDialog

1. Bruk lenken du fikk opp på mottaker f.eks https://min.fiks.test.ks.no/s/zoqz I prod vil urlen være på formen https://min.kommune.no/s/<id_med_4tegn>
2. Fyll ut edialog innsendingen, velg selv hvilke data og hvilke filer du vil sende inn. ![innsending](innsendt.png)
3. Gå til svarut for å se hvor forsendelsen har tatt veien. https://test.svarut.ks.no
4. Velg forsendleser
5. For å begrense søket kan en velge edialog avsenderen. ![forsendelse](forsendelser.png)

Denne forsendelsen har nå mest sannsynlig havnet i altinn. Hvis dere lager er SvarInn mottaker system så kan de automatisk importeres i sak/arkiv systemet.
Lenken til edialog skjeamet kan en legge på eksisterende websider i kommunen.