Her gis et kort introduksjon til ressursene du finner i TestdataApp.Common prosjektet. Det vil muligens være lettere å forstå disse ressursene dersom du kjører opp TestProject og ser hvordan disse felleskomponenetene fungerer. 

## Controllers ##
Dette er controllerne som tar imot enten WebApi forespørsler (ApiController) eller asp-net mvc forespørsler (Controller). Noen av controllerne må utvides i ditt webapplikasjones-prosjekt for at de skal fungere fullverdig, mens andre kan brukes som de er.

* HomeController: Er MVC-controller som gir tilbake angular frontend. Fungerer out-of-the-box
* UserController: Administrerer bruker-forespørsler (login/logut/opprett bruker/etc). Fungerer out-of-the-box
* FilterController: Gir tilbake filter objektet, som frontend viser frem. Fungerer out-of-the-box
* SearchController: Tar imot søk fra frontend (både filtervalg og søkekriterier) og håndterer dette mot Azure Search Index. Denne controlleren må utvides i ditt prosjekt, fordi denne er avhengig av å vite objektsypen til Person-indexen og Business-indexen 
* DetailsController: Denne gir tilbake detaljer utover informasjonen som er lagret i indexen. Dette skjer når brukeren utvider en rad i søket. Fungerer out-of-the-box
* TagController: Håndterer tags på en index-entity. Denne controlleren må utvides i ditt prosjekt, fordi denne er avhengig av å vite objektsypen til Person-indexen og Business-indexen 
* SurveillanceController: Håndterer varsling på index objekter (overvåker endringer). Dette er et tillegg til selve søke-funksjonaliteten, og ikke påkrevd å ha. Denne controlleren må utvides i ditt prosjekt, fordi denne er avhengig av å vite objektsypen til Person-indexen 

Alle controllerne blir automatisk koblet opp i dependency-injection (di) klassen DiRegistrations.cs, som anbefales å bruke (Ref testprosjektet).


## IndexBuilding ##
Inneholder klassen UploadBase.cs, som kan brukes for å pushe data til Azure Search Index. Anbefalt er å ta porsjoner på 1000 entiteter og kalle TryPush1000(). 


## Models ##
Inneholder objekter for lagring (DbEntities), viewmodels (DTO). I tillegg er det vedlagt RegisterPersonModel og RegisterBusinessModel i Common som er våre typer som brukes mot indexen (Azure Search Service) - disse er vedlagt som eksempel


## Search ##
Inneholder logikk for å lagre objekter i indexen (AzureSearchService) er sentral


## DiRegistrations.cs / IDiHelper.cs / IConstantsProvider.cs ##
Denne klassen er sentral, fordi det er her DI blir satt opp. Denne kan brukes out-of-the-box. Men den er avhengig av IDiHelper, som gir tilbake dine typer slik at de mappes riktig. Mao, du må implementere IDiHelper og gi tilbake typene du vil bruke i applikasjonen. Det samme gjelder for IConstantsProvider - du må implmentere denne og gi tilbake konstanter som skal brukes i applikasjonen