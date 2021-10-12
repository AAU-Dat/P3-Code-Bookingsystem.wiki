# Klasseaktiviteter
## Principper
_Tidligere har vi også forklaret de forskellige principper bag klasseaktiviteter som analyse af problem domænet._

I denne sektion klassificerer vi og abstraherer fra problemdomænet til at finde frem til nogle klasser. For at disse klasser kan være meningsfulde tildeler vi dem nogle hændelser.
* **Klassificer objekter i problem domænet** - Der skal laves relevante abstraktioner og virkeligheden skal undersøges. Fokusser på problem domænet og de forskellige opfattelser brugere har af det. Selve applikationsdomænet og systemet skal ikke beskrives
* **Karakteriser objekter igennem deres hændelser** - Hændelse definition: "Noget der sker øjebliklig som involvere et eller flere objekter". En hændelse er en abstraktion af en problemdomæne aktivitet eller proces, der udføres eller opleves af et eller flere objekter. Når hændelser er objekternes hovedkarakteristika, hvilken begivenhed vi introducerer, er kritisk vigtig. på den måde karakteriserer kundernes adfærd på en måde, der ignorerer andre begivenheder, som kunden er en del af.
* **Være åben, men udvælg med kritisk tankegang** - Begynd med at brainstorm hvilke klasser og hændelser der kan forekomme ind i klasse akvitiviteten. Efter det brainstorm der udført vælg de essentielle klasser og hændelser ud.

## Vigtige spørgsmål angående evaluering af klasser og hændelser 
### Klasser
* Er klassen eller hændelsen ind i system definitionen?
* Er klassen eller hændelsen relevant for problem-domænet?
* Kan vi identificere objekter ud fra klassen?
* Indeholder klassen unik information?
* Omfatter klassen flere objekter?
* Har klassen et passende og håndterbar antal af hændelser?
### Hændelser
* Er hændelsen øjeblikkelig?
* Er hændelsen atomar?
* Kan hændelsen blive identificeret når det sker?

## Klasse og hændelse liste
Gennem projektets udviklet har vi haft flere forskellige bud på hvad vores klasser og hændelser har skulle være. Følgende er nogle kandidater på klasser og hændelser vi har haft oppe og vende:
### Klasse kandidater
|     gæst    |            ophold           |  borgerforeningsmedlem  |
|:-----------:|:---------------------------:|:-----------------------:|
| reservation |    reservationsanmodning    |       medborgerhus      |
|   kalender  | betaling(depositum og leje) |      logind system      |
|  hjemmeside |          påmindelse         |      borgerforening     |
|    nøgle    |            ferie            |      indstillinger      |
|    besked   |           vagtplan          | ikke velkommende gæster |
|  kvittering |       under 18 gæster       |        rengøring        |
### Hændelse kandidater
|      anmodet      | redigeret |   flyttet  |
|:-----------------:|:---------:|:----------:|
|      godkendt     |   afvist  | annulleret |
|    resereveret    | indtastet |   betalt   |
|     kvitteret     |  påmindet | refunderet |
|     afsluttet     |    set    |  kontaktet |
| valgt (rengøring) |  fremvist | logget ind |
|     logget ud     |   lavet   |  blokeret  |
|      startet      | afleveret |  udleveret |
|     gennemført    |  rengjort |    sendt   |
## Event table
Der har været flere forskellige event table diskuteret gennem gruppens forløb, som der også har vist sig at være stor unighed om. Hvilket noget stammer fra vage udtryk og samtidig usikkerhed på hvad hændelser er, og hvordan de præcis interegrer med klasser. Dermed nogle af de første event tables:
| H \ K       | Reservation | Gæst | Borgerforening | Kalender | Betaling |
|-------------|:-----------:|:----:|:--------------:|:--------:|:--------:|
| Anmodet     |      ✓      |   ✓  |                |          |          |
| Godkendt    |      ✓      |      |        ✓       |          |          |
| Afvist      |      ✓      |      |        ✓       |          |          |
| Redigeret   |      ✓      |   ✓  |        ✓       |          |          |
| Annulleret  |      ✓      |   ✓  |        ✓       |          |     ✓    |
| Betalt      |             |      |                |          |     ✓    |
| Refunderet  |             |      |                |          |     ✓    |
| Kvitteret   |             |   ✓  |        ✓       |          |          |
| Registreret |      ✓      |      |                |     ✓    |          |
| Påmindet    |             |   ✓  |        ✓       |          |          |

| E \ C       | Gæst | Reservation | Depositum | Leje | Medborgerhuset | Borgerforeningen | Nøgle |
|-------------|------|-------------|-----------|------|----------------|------------------|-------|
| Reserveret  | ✓    | ✓           |           |      | ✓              |                  | ✓     |
| Betalt      |      |             | ✓         | ✓    |                |                  |       |
| Annullerede | ✓    | ✓           |           | ✓    |                | ✓                |       |
| Godkendt    | ✓    | ✓           |           |      |                | ✓                |       |
| Afvist      | ✓    | ✓           |           |      |                | ✓                |       |
| Påmindet    | ✓    |             |           |      |                | ✓                |       |
| Udleverede  |      |             |           |      | ✓              |                  | ✓     |
| Afleverede  |      |             |           |      | ✓              |                  | ✓     |
| Flytte      | ✓    | ✓           |           |      |                | ✓                |       |
| Anmodet     | ✓    | ✓           |           |      |                | ✓                |       |
| Refunderede |      |             | ✓         | ✓    |                |                  |       |
| Kvitterede  | ✓    | ✓           | ✓         | ✓    |                | ✓                |       |
| Afslutede   | ✓    | ✓           |           |      |                |                  |       |
