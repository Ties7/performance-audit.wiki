# Ik ga onze Bieb en Bloei website testen.

## Lighthouse test
### Mobile: ![image](https://github.com/user-attachments/assets/cd70a040-69a2-4724-b0b0-f6edd6a23c3d)
### Desktop: ![image](https://github.com/user-attachments/assets/67272d33-2a9d-4658-89f6-55339e75a088)

* ![image](https://github.com/user-attachments/assets/ae2abaca-3219-469d-8c89-ae4409f25ab8)
Dit heeft te maken met de header img. Deze is gewoon veel te groot en daarom heeft dat een groot negatief effect op de performance van deze website.

* ![image](https://github.com/user-attachments/assets/e0d1f395-7089-4fb4-a91c-8771a1c54ad9)
Dit betekend dat de afbeeldingen groter zijn dan dat ze zijn op de website. Dit kan je voorkomen door je img te resizen.

* ![image](https://github.com/user-attachments/assets/64443fc5-a22b-4af2-a663-321192bbd7f9)
Dit betekend dat je geen vaste width of height meegeeft aan een plaatje. Hierdoor weet de browser nog niet hoeveel ruimte alles in gaat nemen.

Een paar dingen die er wel goed uitkwamen waren:
* Minify CSS
* Reduced unused JavaScript
* Eliminate render-blocking resources
* Enable text compression
* All text remains visible during webfont loads

## PageSpeed Insights
Wat mij meteen opviel is dat je hier meer informatie uit krijgt. 
Er komt bij prestaties hetzelfde uit als bij de lightouse test.
Verder worden er ook dingen over de toegankelijkheid, praktische tips en SEO gezegd. Dit is best heel erg nuttig, maar ik ga alleen in op de performance.

Het enige verschil is dat tussen desktop en mobile echt wel een verschil zit tussen het percentage wat je ook bij de lighthouse test zag. Op mobile is het 75% en op desktop 84%. Dit heeft simpelweg te maken met die grote image die op telefoon langer duurt om in te laden, omdat een telefoon minder snel is.

## WebPageTest
### Waterfall
![image](https://github.com/user-attachments/assets/a130dea0-989e-4abb-9246-84d70e0c9e55)
5. Dit gaat weer over dezelfde header image als die we hiervoor al gezien hadden.

7. Dit gaat over iets uit de JavaScript. Het is een 500 foutcode dus het heeft waarschijnlijk iets te maken met dat iets in de js niet bestaat maar wel gevraagd word. Alleen wat dan echt de fout is kan ik niet achter komen.

10. Hier gaat het over een font. Het probleem waarom het langer duurt om te laden is, omdat de font in een groot formaat staat. Het staat namelijk als .woff. Hier kan beter .ttf voor gebruikt worden om te zorgen dat het sneller gaat.

11. Dit gaat over een icon. Het is weer een 500 foutcode dus het heeft waarschijnlijk iets te maken met dat het niet bestaat. Zover ik weet word dat ook inderdaad niet op de website gebruikt. Ergens word de icon dus opgevraagd om getoond te worden, maar omdat hij niet bestaat lukt dat dan ook niet.