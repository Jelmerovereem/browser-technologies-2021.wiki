Welcome to the browser-technologies-2021 wiki!

## Opdracht 2 - Breek het web 💔 

1. Afbeeldingen  
   1. Verbinding is slecht dus gebruiker ziet afbeeldingen niet  
   Fix dit met `alt=""`
   Image placeholders zijn een manier om missende afbeeldingen te fixen.
   `alt=""` hoeft niet altijd. Alleen als het echt nodig is.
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

**Zijn er nadelen aan LocalStorage?**  
Ja, zeker wel, R.Degges legt uit in [Please Stop Using Local Storage](https://dev.to/rdegges/please-stop-using-local-storage-1i04) dat er een paar nadelen zijn:
* Je kan alleen strings opslaan in localStorage, waardoor gecompliceerdere data er niet echt in kan. Je zou `JSON.stringify()` kunnen gebruiken, "_but that's an ugly hack_".
* localStorage werkt synchroon, waardoor het laden van meerdere localStorage key's langzaam gaat en je applicatie kan vertragen.
* Web workers kunnen niet werken met localStorage, waardoor achtergrond processen(voor bijv performance) en chrome extensies niet samen kunnen werken met localStorage.
* Je kan max +/- 5MB opslaan in localStorage. Het is al redelijk vel, maar als je echt een applicatie hebt die intensief is met data of offline-werkend moet zijn, moet je wel een alternatief zoeken.
* Iedereen en elk JavaScript code kan bij de localStorage. Dus de beveiliging is heel laag.

In principe vallen de nadelen wel mee. Behalve bij het laatste punt, de beveiliging.
LocalStorage is op bijna geen een manier beveiligd, waardoor je **nooit** gevoelige informatie moet opslaan in localStorage, ook geen tijdelijke informatie.

**Wat gebeurt er met de website als ik LocalStorage uitzet?**  
[Thuisbezorgd.nl](https://www.thuisbezorgd.nl/) slaat je address op in localStorage, zodat je niet meer je address hoeft in te vullen.
Maar ze slaan ook je winkelwagen op voor de laatste winkel je hebt bezocht, waardoor je terug kan browsen nadat je iets hebt toegevoegd, maar als je dan later weer terug komt naar dat restaurant, staan nog wel de goede producten in je winkelwagen.
Als ik de localStorage clear en refresh staan de producten niet meer in de winkelwagen. Het address onthoudt tie wel.

Ik heb een eigen website waar ik localStorage gebruik voor de winkelwagen. Als je dit uitzet werkt de winkelwagen niet meer, **dit kan ik oplossen d.m.v. terug te vallen op server-sessions**.

**Goede fix**  
Zodra ik mijn localStorage clear en refresh op Coolblue, herschrijft de website de informatie weer terug. Het product(de laptop 💻) blijft ook gewoon in mijn wishlist, dit betekent dat ze dus waarschijnlijk een back-up plan voor hebben.
Als ik in chrome m'n cookies en localstorage uitschakel, dan is mijn wishlist wel echt leeg. Helaas kan chrome alleen cookies **en** localstorage uitschakelen, niet alleen localstorage.

### Muis/trackpad
Wat als je muis of trackpad niet beschikbaar is op je laptop/pc?  
Dan moet je het web gaan besturen d.m.v. je toetsenbord. Voor de echte nerds is dat natuurlijk daily practise, maar voor de "normale" mensen niet. Die hebben waarschijnlijk nog nooit de `tab` toets op hun toetsenbord gezien.⌨️

Een website navigeren met je toetsenbord doe je voornamelijk met de volgende toetsen:
* tab (navigeren door de algemene stukken)
* pijltjes toetsen (dieper op een stuk ingaan en scrollen)
* enter (iets openen of een link volgen / actie uitvoeren)
* esc (iets sluiten)

⚠️ ❗ **Dit verschilt per besturingssysteem!** ❗ ⚠️ 

Voor meer toetsen kijk op: [microsoft keyboard access](https://support.microsoft.com/en-us/topic/keyboard-shortcuts-for-access-70a673e4-4f7b-4300-b8e5-3320fa6606e2)

**Mogelijk voorkomende problemen**  
* Links die niet openen met enter, dus geen navigatie mogelijk
* Belangrijke elementen/acties verstopt onder dropdowns/tabs die niet accessable zijn
* De flow van de tabs is niet duidelijk. Of dat je helemaal naar onder moet tabben voor een belangrijke actie
* Tabs/elementen die niet zichtbaar zijn

**Wat zeggen andere mensen?**  
Chris Ashton heeft een dag het web gebruikt met alleen zijn keyboard. ([Hier](https://www.smashingmagazine.com/2018/07/web-with-just-a-keyboard/) beschrijft hij zijn avontuur [I Used The Web For A Day With Just A Keyboard](https://www.smashingmagazine.com/2018/07/web-with-just-a-keyboard/))

Hij zegt dat er 3 verschillende mensen zijn die zijn/haar toetsenbord gebruikt om te navigeren door het web:
* Mensen met een mobiliteit handicap die geen muis/trackpad kunnen gebruiken.
* Mensen met een zicht handicap die klik-elementen niet kunnen zien op een pagina.
* De awesome nerds die te cool zijn om een muis te gebruiken en keyboard-only door het leven surfen.

![Nerd gif](https://i.giphy.com/media/llKJGxQ1ESmac/giphy.webp)
![hackerman gif](https://i.giphy.com/media/QbumCX9HFFDQA/giphy.webp)

Chris bezoekt eerst youtube.com, die haalt al veel hoofdpijn weg d.m.v. een autofocus te zetten op hun core-functie(katten filmpjes zoeken? 😼).
Hij bezoekt nog veel meer websites en verteld waar het wel goed werkt en waar het beter kan.

**Hoe testen wij dit?**  
Gooi die muis maar uit het raam, zet je trackpad uit en surf you go! 🏄


Als ik op [thuisbezorgd.nl](https://www.thuisbezorgd.nl/) navigeer zie ik de focus-state heel slecht. Dus je ziet gewoon niet waar je op dat moment op focust, het werkt voor geen meter.  
![Thuisbezorgd tabben](https://user-images.githubusercontent.com/58043913/110806586-80036e80-8282-11eb-83a0-606bcdb405a4.gif)

[Coolblue](https://www.coolblue.nl/) doet het al een stuk beter, maar nog lang niet goed genoeg. Ze gebruiken mega-menu's voor de navigatie, alleen ik kan de links naar de categorie pagina's niet openen... Wat een ramp. Je moet ook helemaal door de zoekbalk heen tabben om verder te komen. Er zijn hier en daar een paar invisible-tabs, maar voor de rest gaat het prima. Op de home-page is er gelukkig nog een ander navigatie blok die wel werkt. Zodra je op een andere pagina bent dan de home-pagina heb je een ander soort navigatie bar, die werkt gelukkig wel met tabs en enter.  
![Coolblue tabben](https://user-images.githubusercontent.com/58043913/110807574-77f7fe80-8283-11eb-98cb-776469f91742.gif)

**Ultimate fix**  
Veel accessibility onderzoekers geven aan dat je je site gewoon toegankelijk moet maken voor mensen die keyboard-only werken en dat je dat dus gewoon op die manier moet ontwikkelen.
Om elementen tabbable te maken kan je `tabindex=""` gebruiken. Deze toegankelijkheid kan je nog verder uitbreiden met focus states. Je moet hier als ontwerpen en developer goed de scenario's uitdenken welke elementen belangrijk zijn en hoe de gebruiker de flow doorgaat.
Je kan ook custom keyboard shortcuts toevoegen met `aria-keyshortcuts=""`.


## Bronnen
* [Window.localStorage - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
* [Please, stop using local storage - R.Degges](https://dev.to/rdegges/please-stop-using-local-storage-1i04)
* [I Used The Web For A Day With Just A Keyboard](https://www.smashingmagazine.com/2018/07/web-with-just-a-keyboard/)