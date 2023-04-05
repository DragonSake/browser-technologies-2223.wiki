# Wednesday 29 March 2023

### Form

https://www.w3schools.com/html/html_forms.asp

### Email validation

https://html5-tutorial.net/form-validation/validating-email/

```HTML
<body>
    <main>
      <form>
        <h1>Enquête Minor Web Design & Development</h1>
          <fieldset>
            <legend>Personal information 1/7</legend>
            <ul>
              <li>
                <input type="text" id="name" name="name" placeholder="Name*" required>
              </li>
              <li> 
                <input type="text" id="studentnumber" name="studentnumber" placeholder="Studentnumber*" pattern="500[0-9]{6}" required>
              </li>
              <li> 
                <input type="email" id="email" name="email" placeholder="Email*" pattern="[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*$" required>
              </li>
            </ul>
          </fieldset>

          <div>
            <a href="#wafs">Volgende</a>
          </div>

          <fieldset>
            <legend>Web App from Scratch 2/7</legend>
            <p>Welke docenten had je voor dit vak?</p>
            <ul>
              <li>
                <input type="checkbox" id="Declan" name="Declan" value="Declan">
                <label for="Declan">Declan Rek</label>
              </li>
              <li> 
                <input type="checkbox" id="Guido" name="Guido" value="Guido">
                <label for="Guido">Guido Bouwman</label>
              </li>
              <li> 
                <input type="checkbox" id="Janno" name="Janno" value="Janno">
                <label for="Janno">Janno Kapritsias</label>
              </li>
              <li> 
                <input type="checkbox" id="Joost" name="Joost" value="Joost">
                <label for="Joost">Joost Faber</label>
              </li>
              <li> 
                <input type="checkbox" id="Justus" name="Justus" value="Justus">
                <label for="Justus">Justus Sturkenboom</label>
              </li>
              <li> 
                <input type="checkbox" id="Koop" name="Koop" value="Koop">
                <label for="Koop">Koop Reynders</label>
              </li>
              <li> 
                <input type="checkbox" id="Peter" name="Peter" value="Peter">
                <label for="Peter">Peter Paul Koch</label>
              </li>
              <li> 
                <input type="checkbox" id="Robert" name="Robert" value="Robert">
                <label for="Robert">Robert Spier</label>
              </li>
              <li> 
                <input type="checkbox" id="Sanne" name="Sanne" value="Sanne">
                <label for="Sanne">Sanne t Hooft</label>
              </li>
              <li> 
                <input type="checkbox" id="Suus" name="Suus" value="Suus">
                <label for="Suus">Suus ten Voorde</label>
              </li>
              <li> 
                <input type="checkbox" id="Vasilis" name="Vasilis" value="Vasilis">
                <label for="Vasilis">Vasilis van Gemert</label>
              </li>
            </ul>

            <p>In welke week had je dit vak?</p>
            <input type="text" id="week" name="week" value="Week 1 t/m week 3">
            <p>Hoe moeilijk vond je de lesstof van dit vak? (1 = makkelijk 10 = moeilijk)</p>
            <label for="cijfer" pattern="[0-9]">Cijfer</label>
            <input type="number" id="cijfer" name="cijfer">
            <p>Hoe moeilijk vond je de uitleg van dit vak? (1 = makkelijk 10 = moeilijk)</p>
            <label for="cijfer">Cijfer</label>
            <input type="number" id="cijfer" name="cijfer">
            <p>Hoe goed snap je dit vak? (1 = slecht 10 = goed)</p>
            <label for="cijfer">Cijfer</label>
            <input type="number" id="cijfer" name="cijfer">
          </fieldset>

          <input type="submit" value="Submit">
       </form>
    </main>  

  <script src="./scripts/js.js"></script>
</body>
```

***

# Thursday 30 March 2023

### Valid and invalid

```CSS
input[type=text]:valid {
    border-bottom: 3px solid rgb(75, 255, 175);
  }
  
input[type=text]:invalid {
    border-bottom: 3px solid red;
  }

input[type=text]:placeholder-shown:invalid {
    border-bottom: 3px solid black;
  }
```

### Dark-mode

```CSS
@media (prefers-color-scheme: dark) {
    body{
        background: rgb(37, 37, 37);
    }

    main {
        background-color: rgb(53, 53, 53);
    }

    h1{
        color: white;
    }

    legend{
        color: white;
    }

    input{
        color: white;
        background-color: rgb(53, 53, 53);
    }

    input[type=text]:valid{
        color: white;
        background-color: rgb(53, 53, 53);
    }

    a{
        background: rgb(37, 37, 37);
    }

    a:hover{
        background: rgb(30, 30, 30);
    }

    input[type=submit]{
        background: rgb(37, 37, 37);
    }

    input[type=submit]:hover{
        background: rgb(30, 30, 30);
    }
}
```

### Forms on different pages

```JS
form{
    display: none;
}

#personal:invalid a{
    background-color: grey;
    pointer-events: none;
    opacity: 30%;
}

form:first-of-type{
    margin-top: 5em;
}

fieldset{
    margin: 5em;
}

form#personal:target {
    display: block;
}

form#wafs:target{
    display: block;
}

form#cssttr:target{
    display: block;
}

form#pwa:target{
    display: block;
}
form#bt:target{
    display: block;
}

form#rtw:target{
    display: block;
}

form#hcd:target{
    display: block;
}
```

### Save data

```JS

if (window.localStorage) {

	// This is only all of the input submits in the individual forms, because the final one is a button
	const allSubmitInputs = document.querySelectorAll('input[type="submit"]');

	allSubmitInputs.forEach(elem => {
		elem.classList.add("invisible");
	});

	var formData = {
		forms: {}
	}

function putFormInputValuesBackFromLocalStorage() {
		// Take all forms from document
		// Check if the form's data is stored in localStorage already
		// If it is, put it back
		allForms.forEach(elem => {
			const formID = elem.getAttribute('id');
			if (window.localStorage.getItem(formID)) {
				/*
				The same format as a singular "form" element from formData above.
				*/
				const localStorageData = JSON.parse(window.localStorage.getItem(formID));
				// const elements = Array.form(document.querySelectorAll(`#${formID} input:not([type="submit"]), #${formID} select`));
				// elements.forEach(elem2 => {
				// 	if(elem2.)
				// })
				Object.keys(localStorageData).forEach(key => {
					// inputElement is the actual input/select element that "key" is the name of.
					const inputElement = document.querySelector(`#${formID} input[name="${key}"], #${formID} select[name="${key}"]`);

					inputElement.value = localStorageData[key];
				})
				
			}
```