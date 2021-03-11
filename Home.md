Welcome to the browser-technologies-2021 wiki!

## Opdracht 2 - Breek het web 💔 

1. Afbeeldingen  
   1. Verbinding is slecht dus gebruiker ziet afbeeldingen niet  
   Fix dit met `alt=""`
1. Custom fonts
   1. Custom fonts kunnen geblokkeerd worden.
   1. Fonts kunnen lang duren om ingeladen te worden.
   1. Icon fonts, als die niet laden, wat komt er dan te staan?
1. Kleur
   1. Kleurenblindheid bij mensen, maar ook bij apparaten(OS'en kunnen kleuren anders verwerken, browsers ook).
1. Muis/trackpad
   1. Zonder muis of touch. Dus met toetsenbord browsen.
1. Breedband internet
   1. Wat als je traag internet gebruikt?
1. JavaScript
   1. Wat als JavaScript uit staat of als niet alles in een broswer werkt.
1. Cookies
   1. ..
1. localStorage
   1. Wat als browser het niet ondersteund?


### localStorage
Met localStorage kan een website informatie opslaan zonder een vervaltijd. Dit wordt vaak gebruikt voor bijvoorbeeld winkelwagens en zoekopdrachten.
Deze data/informatie wordt opgeslagen in de localStorage. Dit staat in je browser.
Via de dev-tools van je browser kan je kijken wat er bij jou in de localStorage is opgeslagen per site.

1. Ga naar je gewenste website: [Ik kies coolblue](https://www.coolblue.nl/)
2. Voeg iets toe aan je winkelwagen, wishlist o.i.d.:  
![coolblue screenshot](https://user-images.githubusercontent.com/58043913/110788890-82100200-826f-11eb-932b-35236cf3a644.png)
3. Open je dev-tools: (In chrome d.m.v. `ctrl + shift + i`)
4. Navigaar naar het kopje _application_:
![image](https://user-images.githubusercontent.com/58043913/110789008-ae2b8300-826f-11eb-8222-65c7bcb8d2be.png)  
5. En dan onder Storage naar LocalStorage:  
![image](https://user-images.githubusercontent.com/58043913/110789129-d2875f80-826f-11eb-9e70-ffea249b735b.png)  
Bij coolblue zie je een key genaamd _wishList_ met daarin een value. Deze value heeft alle product id's die je in je wishlist hebt gestopt.
Coolblue slaat ook je vorige zoekwoorden op, bij _previousSearchValues_.

**Wat gebeurt er met de website(wishList) als ik LocalStorage uitzet?**  
Zodra ik mijn localStorage clear en refresh, herschrijft de website de informatie weer terug. De laptop blijft ook gewoon in mijn wishlist, dit betekent dat ze dus waarschijnlijk een back-up plan voor hebben.