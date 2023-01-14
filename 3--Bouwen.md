# Bouwen 

Ik wist al een beetje van de basis van JavaScript en heb een beetje van mijn voorkennis gebruikt om sommige dingen te maken. Ik heb hieronder een kleine uitleg van hoe ik het maken van de interacties heb aangepakt.

## Uitleg

<img width="787" alt="Screenshot 2023-01-15 at 12 39 31 AM" src="https://user-images.githubusercontent.com/106411511/212501794-5f6496e9-5cdd-4c08-aca2-d1af7a3b3b5a.png">

Ik heb ook even een uitleg op de pagina toegevoegd, zodat je wel weet wat je kan doen 😊

## 1 - Kleuren veranderen: Roze en Blauw 🔮

Ik wilde mijn knoppen van kleur laten veranderen als je er 1 keer op klikt en ook als je er 2 keer op klikt. 

![colorchange](https://user-images.githubusercontent.com/106411511/208261234-ab931f50-dd25-45d5-b7b2-4bfb225ce0a3.jpg)


Ik heb als eerste button gedeclareerd en vervolgens het juiste element geselecteerd. Ik wilde de link selecteren hiervoor dus ik heb gebruik gemaakt van `document.querySelectorAll("a");`

Ook heb ik gebruik gemaakt van `forEach` zodat het op alle linkjes toepast. Hierna heb ik een event listener toegevoegd met `button.addEventListener` ik heb gekozen voor `click`, omdat de interactie getriggered moet worden als de gebruiker op het element klikt. 

Vervolgens heb ik in mijn CSS even de aanpassingen voor de kleuren toegevoegd. En door `button.classList.add("blue")` heb ik ervoor gezorgd dat de kleur veranderd. Hierdoor word de knop blauw wanneer je erop klikt. 

Om de knop roze te maken heb ik in plaats van `click` , `dblclick` gebruikt.

## 2 - Animatie: Frontend 💗

Ik heb op de eerste knop (frontend) een animatie toegepast. Als er op de knop word gedrukt dan begint de knop te schudden, het schudden stopt als je nog een keer op de knop drukt. Vanwege de eerste interactie die er voor zorgt dat de knop blauw word als je erop klikt, wordt de nop ook nog eens blauw. Ook word het roze als je twee keer op de knop drukt.

![vibrate](https://user-images.githubusercontent.com/106411511/208261921-51dc0cad-043f-4e05-8c0d-fe577984e842.jpg)

Ik heb als eerst een animatie gemaakt in mijn CSS. Deze animatie zorgt voor het vibrate effect van de knop. 

Vervolgens heb ik met JavaScript ervoor gezorgd dat de animatie gebeurd wanneer je op frontend klikt. Ik heb als naam frontend gebruikt, zodat het voor mij duidelijk is om welke knop het gaat (Ik heb dit eigenlijk voor elke knop gedaan die aan de beurt was.) Ik heb frontend gedeclareerd met `let`. 

Daarna heb ik met `document.querySelector("a:nth-of-type(1)");` ervoor gezorgd dat het de eerste `<a>` had geselecteerd. En voor mijn event heb ik `frontend.addEventListener` gebruikt met `("click")`.

Ook heb ik een `frontend.addEventListener("animationend")` toegepast. Ik wist hier alleen van vanwege een voorbeeld maar ik heb nog een uitleg erover gelezen. [Uitleg: animationend](https://developer.mozilla.org/en-US/docs/Web/API/Element/animationend_event).

Vervolgens heb ik mijn function een naam gegeven, ik heb gekozen voor `vibrateHandler`. Door `classList.toggle("vibrate")` in de function te zetten zorgt het ervoor dat als je op de knop drukt de CSS animatie activeert. 

## 3 - Animatie: Design
Ik heb op de knop (design) een animatie toegevoegd. Als er op de knop word gedrukt maakt het een soort jelly beweging. Vanwege de eerste interactie die er voor zorgt dat de knop blauw word als je erop klikt, wordt de nop ook nog eens blauw. Ook word het roze als je twee keer op de knop drukt.

![c0de](https://user-images.githubusercontent.com/106411511/212501252-1b91ce15-9073-4e04-b25a-0869919705cd.png)

Ik heb eigenlijk de zelfde stappen uitgevoerd als de eerste knop met een animatie. Alleen heb ik de namen van de variabelen veranderd en een andere animatie gemaakt ervoor.


## 4 - Animatie: &
Ik heb op de knop (&) een animatie toegevoegd. Als er op de knop word gedrukt dan maakt de knop een flip naar boven. Vanwege de eerste interactie die er voor zorgt dat de knop blauw word als je erop klikt, wordt de nop ook nog eens blauw. Ook word het roze als je twee keer op de knop drukt.

![c0de2](https://user-images.githubusercontent.com/106411511/212501286-2f2afa4d-ba77-483d-a780-e9bcd15123b1.png)

Ik heb eigenlijk de zelfde stappen uitgevoerd als de eerste knop met een animatie. Alleen heb ik de namen van de variabelen veranderd en een andere animatie gemaakt ervoor. 

## 5 - Animatie: Development
Ik heb op de knop (development) een animatie toegevoegd. Als er op de knop word gedrukt dan blijft het bewegen als een soort hartslag. Als je er nog een keer op klikt dan stopt het. Vanwege de eerste interactie die er voor zorgt dat de knop blauw word als je erop klikt, wordt de nop ook nog eens blauw. Ook word het roze als je twee keer op de knop drukt.

![2](https://user-images.githubusercontent.com/106411511/212501537-73a6b51b-5377-4a70-afe0-f864e3a8963c.png)


Ik heb eigenlijk de zelfde stappen uitgevoerd als de eerste knop met een animatie. Alleen heb ik de namen van de variabelen veranderd en een andere animatie gemaakt ervoor.

## 6 - Animatie: Sprint 5
Ik heb op de knop (sprint 5) een animatie toegevoegd. ls er op de knop word gedrukt dan veranderd de opacity van de knop heel even. Vanwege de eerste interactie die er voor zorgt dat de knop blauw word als je erop klikt, wordt de nop ook nog eens blauw. Ook word het roze als je twee keer op de knop drukt.

![3](https://user-images.githubusercontent.com/106411511/212501539-ebeeac18-3ac0-49d0-aecf-c40ea54b5831.png)

Ik heb eigenlijk de zelfde stappen uitgevoerd als de eerste knop met een animatie. Alleen heb ik de namen van de variabelen veranderd en een andere animatie gemaakt ervoor.

## 7 - Animatie: Fix

Ik heb op de knop (fix) een animatie toegevoegd. ls er op de knop word gedrukt veranderen de kleuren steeds, dit stopt ook weer als je er nog een keer op klikt.  Vanwege de eerste interactie die er voor zorgt dat de knop blauw word als je erop klikt, wordt de nop ook nog eens blauw. Ook word het roze als je twee keer op de knop drukt.

![4](https://user-images.githubusercontent.com/106411511/212501624-a2ecce12-e435-4cd9-bd3b-0b4368ce35ae.png)


Ik heb eigenlijk de zelfde stappen uitgevoerd als de eerste knop met een animatie. Alleen heb ik de namen van de variabelen veranderd en een andere animatie gemaakt ervoor.

## 8 - Reset

Ik wilde wel dat je alles in een keer terug kon krijgen naar de normale staat. Dus heb ik een reset toegevoegd die je activeert als je op de spatiebalk drukt

![reset](https://user-images.githubusercontent.com/106411511/212501687-1581421b-b438-4622-b814-16e07b3170c9.png)

Ik heb hiervoor even opgezocht hoe je een pagina kan laten refreshen met javascript, omdat het andere manieren die ik had geprobeerd steeds niet werkte. 

