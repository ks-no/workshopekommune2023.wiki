# Velkommen til workshop Fiks tjenester på eKommune 2023

### Konfigurer kommunen

1. Dere skal alle få utlevert en lapp med fødselsnummer på en testbruker. Denne vil nå være administrator på en ny kommune i test.
Testbrukere kan logge inn med testid. 
2. Logg inn på https://forvaltning.fiks.test.ks.no med testid. ![TestID](testid.png)
3. Velg konfigurasjon.
4. Velg kommunen din.
5. Fyll ut fakturainformasjon med fiktiv informasjon. epost kan f.eks være din epost eller emil@lonneberget.se

### Bli kjent med konfigurasjonssiden

1. Se innstillinger
2. se på tilganger (her finner du oversikt over alle administratorer)
   1. Velg "tilgang til aktivitetslogg"
   2. Legg til din testbruker
3. Se på aktivitetslogg, gjør et søk
4. Se på avtaler
5. Se oversikten over tjenester.

### Hva er en integrasjon
Integrasjon er innlogging for en applikasjon slik som idporten er innlogging for personer. Integrasjoner kan en gi tilgang til på akkurat samme måte som en kan
gi tilgang til personer.

Her lager vi en integrasjon som du kan velge å gi tilgang til andre tjenester senere.

1. Velg "integrasjoner"
2. Trykk "Opprett ny integrasjon"
3. Velg et navn, f.eks "Min kule fagsystem"
4. Orgnr er orgnret som blir brukt mot maskinporten, dette anbefaler vi er enten kommunen sitt orgnr hvis applikasjonen driftes av kommunen, eller orgnr til leverandøren som drifter applikasjonen. Her kan dere bruke f.eks 999888777 
5. Velg en fin liten beskrivelse.
6. Trykk "opprett og generer passord"
7. Nå får en opp "Integrasjon-ID" Og "Integrasjonspassord" Disse må legges inn i konfigurasjonen i applikasjonen som skal logge inn med dette.

### Sett opp tjenester og ta disse i bruk

Her er en liste over tjenester en kan ta i bruk, og deloppgaver for hver tjeneste. En må ikke følge listen men kan fritt velge hva en ønsker.

1. [Opprett SvarUT konto og send forsendelser gjennom SvarUt](SvarUT)
2. [Ta i bruk Fiks melding: del dokument og del en fil](Deldokument)
3. [Ta i bruk Fiks melding: Sms og send smser (smser blir ikke sendt fra testmiljøet)](Sms)
4. [Ta i bruk Fiks melding: eDialog send et brev via edialog.](edialog) (krever at SvarUT er er gjort)
5. [Ta i bruk Fiks register, lag en rolle for søk i folkeregisteret og søk etter en person. Ta ut inntekts data for en person ](register)
6. [Ta i bruk min kommune, legg ut forsendelser fra SvarUT, konfigurer en tjeneste, konfigurer en lenke på en eiendom. (krever at SvarUT er er gjort)](Minkommune)


