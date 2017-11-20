Dette er et eksempelprosjekt for å vise hvordan modulene i TestdataApp.Common fungerer, i tillegg til at det er her frontend-delen av applikasjonen finnes. 

Dette prosjektet kan danne grunnlaget for å lage ditt eget prosjekt. 

## Installasjon ##
Du må sannsynligvis endre hvor nuget-pakkene er lagret. Vi har lagret nuget-pakkene et bestemt sted i sourcecontrollen, men dette vil sannsynligvis ikke stemme for deg ("..\..\..\packages\"). Da må du endre i ExampleProject.csproj filen. 
Kjør en nuget-restore for å være sikker på at referansene er korrekt ("Update-Package -reinstall -project ExampleProject")

Du må også oppdatere referansen til Common i ExampleProject.sln. Denne står nå til "..\..\Common\Common.csproj", men dette er ikke riktig når du henter inn kilden fra GitHub. Riktig blir: "Testsenter.Testdata\Testsenter.Common\"

Du må også kjøre en "npm install" i folderen hvor gulpfile.js finnes på din maskin. Har du ikke npm, må du installere det. Etter dette vil du se "node_modules" mappen. 

Nå bør prosjektet kjøre. Merk at alle integrasjoner (databaser, index, brukeradministrering) er mocket ut. 

## Hva må du gjøre for å lage din egen applikasjon? ##

* Lag ditt eget index-objekt. Frontend håndterer en person-index, og en business-index: du kan se hvordan vi har løst dette i RegisterPersonModel.cs / RegisterBusinessModel.cs. Se mer informasjon her: https://docs.microsoft.com/en-us/azure/search/search-create-index-dotnet. Etter du har laget disse kan du opprette Controllerene som mangler (SearchController/TagController/SurveillanceController): se eksempelcontrollerene for referanse.

* Lag ditt eget filter-objekt. Dette objektet skal være en trestruktur, hvor en FilterGroup inneholder enten mange FilterItems eller en FilterGroup. Denne forteller frontend hvordan filterene skal struktureres, og hva de forskjellige filtrene har som søke-kriterier mot Azure Search. Se GrunndataPersonFilter for tips

* Lag din egen UserManager, som skal implmentere IUserManager. Denne håndterer brukere 

* Lag din egen ITeamProvider. Dette kan være en hardkodet klasse hvor alle teamene en bruker kan være knyttet til. 

* Lag din egen IDetailsProvider. Denne gir tilbake ytterligere informasjon, hvis påkrevd, når brukeren åpner en rad i frontend. Mao, for å finne mer informasjon enn det som er lagret på indeksen. Merk: Her er frontend veldig bootstrapet til vårt formål, så du må sannsynligvis skrive om dette for å passe dine behov. 

* Opprett en Storage-account i Azure. Denne kan holde databasene som kreves for å håndtere applikasjonen. Implementer IConstantProvider: denne gir tilbake database navn og nøkkel til din storageaccount ("DefaultEndpointsProtocol=https;AccountName={storagaccount_navn};AccountKey={storagaccount_key}" 

Du må lage deg en implementasjon av IDiHelper som gir tilbake de typene du lager på punktene over. Disse typene blir hooket opp i DiRegistrations.cs slik at applikasjonen håndterer dine typer. 

Testprosjektet vil forhåpentligvis gi deg svar på de fleste spørsmål. 
