Ik wist al een beetje van de basis van JavaScript en heb een beetje van mijn voorkennis gebruikt om sommige dingen te maken. Ik heb hieronder een kleine uitleg van hoe ik het maken van de interacties heb aangepakt.

# 1 - Color Changes

<img width="471" alt="Screenshot 2022-12-17 at 3 23 17 PM" src="https://user-images.githubusercontent.com/106411511/208246599-c78a0d82-dc2e-40dc-8c3b-92ec3b527940.png">

Ik heb als eerste button gedeclareerd en vervolgens het juiste element geselecteerd. Ik wilde de link selecteren hiervoor dus ik heb gebruik gemaakt van `document.querySelectorAll("a");`

Ook heb ik gebruik gemaakt van `forEach` zodat het op alle linkjes toepast. Hierna heb ik een event listener toegevoegd met `button.addEventListener` ik heb gekozen voor klik, omdat de interactie getriggerd moet worden als de gebruiker op het element klikt.

