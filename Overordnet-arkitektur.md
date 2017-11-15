![Generell arkitektur](https://grunndataprod.blob.core.windows.net/attachments/testdata_arch.png)

Hovedpoenger:
- En webapplikasjon (ASP.NET WebApi2 / Angular4) tjener brukere via https i deres browser. Applikasjonen er deployet i Azure som en WebApp
- Data er lagret/indeksert i en Azure Search Service
- Data må regelmessig pushes til indeksen. Dette kan gjøres på forskjellige måter. Vi har god erfaring med å bruke WebJobs for dette, og kjøre disse hver natt. 


Dette repo inneholder kode for å realisere webapplikasjonen. Prosjektet ditt må selv opprette en applikasjon, men kan gjenbruke komponentene i dette repo. Repo inneholder også kode for å laste opp og hente ut data fra Azure Search Service på en effektiv måte. 
