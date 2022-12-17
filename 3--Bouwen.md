# Bouwen 

Ik wist al een beetje van de basis van JavaScript en heb een beetje van mijn voorkennis gebruikt om sommige dingen te maken. Ik heb hieronder een kleine uitleg van hoe ik het maken van de interacties heb aangepakt.

## 1 - Color Changes 🔮

Ik wilde mijn knoppen van kleur laten veranderen als je er 1 keer op klikt en ook als je er 2 keer op klikt. 

<img width="500" alt="Screenshot 2022-12-17 at 3 40 24 PM" src="https://user-images.githubusercontent.com/106411511/208247325-069e36b2-a8a5-4bfb-bd11-8fbfa15092a6.png">

<img width="375" alt="Screenshot 2022-12-17 at 3 40 02 PM" src="https://user-images.githubusercontent.com/106411511/208247314-63d7138d-4f90-4d20-9026-d2a1f21193d8.png">


Ik heb als eerste button gedeclareerd en vervolgens het juiste element geselecteerd. Ik wilde de link selecteren hiervoor dus ik heb gebruik gemaakt van `document.querySelectorAll("a");`

Ook heb ik gebruik gemaakt van `forEach` zodat het op alle linkjes toepast. Hierna heb ik een event listener toegevoegd met `button.addEventListener` ik heb gekozen voor `click`, omdat de interactie getriggered moet worden als de gebruiker op het element klikt. 

Vervolgens heb ik in mijn CSS even de aanpassingen voor de kleuren toegevoegd. En door `button.classList.add("blue")` heb ik ervoor gezorgd dat de kleur veranderd. Hierdoor word de knop blauw wanneer je erop klikt. 

Om de knop roze te maken heb ik in plaats van `click` , `dblclick` gebruikt.

## 2 Animatie: Frontend

Ik heb op de eerste knop (frontend) een animatie toegepast. Als er op de knop word gedrukt dan begint de knop te schudden, het schudden stopt als je nog een keer op de knop drukt. Vanwege de eerste interactie die er voor zorgt dat de knop blauw word als je erop klikt, wordt de nop ook nog eens blauw. 

<img width="422" alt="Screenshot 2022-12-17 at 8 07 04 PM" src="https://user-images.githubusercontent.com/106411511/208259052-958933c3-3568-4058-8cf6-6e556a1cc18c.png">
<img width="531" alt="Screenshot 2022-12-17 at 8 06 51 PM" src="https://user-images.githubusercontent.com/106411511/208258997-01bd4a9b-3787-4623-ae2b-dd9402df6f34.png">




