### Analyseren 🔎

In deze deeltaak wou ik de feedback verwerken van de opdrachtgevers.
Hun feedback was de pagina meer gepersonaliseerd maken mijn oplossing daarvoor was een inlog scherm maken.

### User story👥
`Userstory: Als ouder wil ik bij het openen van Mijn Vini Mini persoonlijk advies behorende bij de betreffende dag kunnen lezen, zodat de kans op een allergische reactie bij mijn kind kleiner wordt. `

### Ontwerpen📝
De schetsen had ik al gemaakt van de bijbehorende deeltaak fix the flow.
![tempImageeIcORM](https://user-images.githubusercontent.com/112856019/216160553-a42d1c0d-445e-46df-b9e1-6b92e214fab4.gif)
![tempImagepEhsEG](https://user-images.githubusercontent.com/112856019/216160558-4fb91258-c204-4555-b004-f29f09efa68a.gif)


### Bouwen 🛠️
**Doormiddel van een form heb ik de login scherm gemaakt.**

``` html
<div class="container">
		<h1 class="label">Welkom Login</h1>
		<form class="login_form" action="index 1.html" method="get" name="form" onsubmit="return validated()">
			<div class="font">Emailadres</div>
			<input autocomplete="off" type="text" name="email">
			<div id="email_error">Please fill up your Email</div>
			<div class="font font2">Password</div>
			<input type="password" name="password">
			<div id="pass_error">Please fill up your Password</div>
	        <button type="submit">Login</button>
		</form>
```

**In JS hebben ik doormiddel van document.getElementById de elementen van de form opgehaald.**

```js
    var email = document.forms['form']['email'];
    var password = document.forms['form']['password'];
    
    var email_error = document.getElementById('email_error');
    var pass_error = document.getElementById('pass_error');

```
**Ik heb de form een function validated gegeven waarmee de email en de wachtwoord een lengte verplichten lengte krijgen en als je email of je wachtwoord niet aan de eisen voldoenden krijg je een error.**

```js
    function validated(){
        if (email.value.length < 3) {
            email.style.border = "1px solid red";
            email_error.style.display = "block";
            email.focus();
            return false;
        }
        if (password.value.length < 3) {
            password.style.border = "1px solid red";
            pass_error.style.display = "block";
            password.focus();
            return false;
        }
```

### Integreren 🖊️

Mijn website staat online op GitHub.

### Usertest👩🏽‍💻
Ik heb de usertest gedaan met mijn zus en moeder ik heb de pagina voor hun geopend en gezegd je moet doen wat daar staat.
Het is gelukt ze konden inloggen zonder problemen ze waren een beetje in shock ze hebben geen account bij Vini Mini maar ze konden wel inloggen maar wat zijn niet wisten was maak niet uit wat je intypt e-mailadres of een naam zolang het minimaal 3 letters bevat kan je inloggen. 

### Feedback
Roelie en Amber hebben een usertest gedaan op mijn website en hebben hun feedback als issues gemaakt.
>https://github.com/zenitba/fix-the-flow-interactive-website/issues

**Feedback**
* De achtergrond is niet responsive en misschien als extra leuke animatie of transtion als je naar de andere pagina gaat.
* De overflow nog fixen

### Testen
Ik heb een lighthouse test uitgevoerd hier is de resultaat:

<img width="551" alt="Schermafbeelding 2023-03-19 om 15 25 29" src="https://user-images.githubusercontent.com/112856019/226184379-6458a4ff-877d-43cf-b01d-b70ae44ddeed.png">
