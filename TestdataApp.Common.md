## Controllers ##
Dette er controllerne som tar imot enten WebApi forespørsler (ApiController) eller asp-net mvc forespørsler (Controller). Noen av controllerne må utvides i ditt webapplikasjones-prosjekt for at de skal fungere fullverdig, mens andre kan brukes som de er.

* HomeController: Er MVC-controller som gir tilbake angular frontend. Fungerer out-of-the-box
* UserController: Administrerer bruker-forespørsler (login/logut/opprett bruker/etc). Fungerer out-of-the-box
* FilterController: Gir tilbake filter objektet, som frontend viser frem. Fungerer out-of-the-box
* SearchController: Tar imot søk fra frontend (både filtervalg og søkekriterier) og håndterer dette mot Azure Search Index. Denne controlleren må utvides i ditt prosjekt, fordi denne er avhengig av å vite objektsypen til Person-indexen og Business-indexen 
* DetailsController: Denne gir tilbake detaljer utover informasjonen som er lagret i indexen. Dette skjer når brukeren utvider en rad i søket. Fungerer out-of-the-box
* TagController: Håndterer tags på en index-entity. Denne controlleren må utvides i ditt prosjekt, fordi denne er avhengig av å vite objektsypen til Person-indexen og Business-indexen 
* SurveillanceController: Håndterer varsling på index objekter (overvåker endringer). Dette er et tillegg til selve søke-funksjonaliteten, og ikke påkrevd å ha. Denne controlleren må utvides i ditt prosjekt, fordi denne er avhengig av å vite objektsypen til Person-indexen 