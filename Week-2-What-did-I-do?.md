# Wednesday 29 March 2023

### Form

https://www.w3schools.com/html/html_forms.asp

```HTML
<input type="checkbox" id="Peter" name="Peter" value="Peter">
<label for="Peter">Peter Paul Koch</label>

<input type="checkbox" id="Vasilis" name="Vasilis" value="Vasilis">
<label for="Vasilis">Vasilis van Gemert</label>
```

***

### Email validation

https://html5-tutorial.net/form-validation/validating-email/

```HTML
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

<p>In welke week had je dit vak?</p>
<input type="text" id="week" name="week" value="Week 1 t/m week 3">
<p>Hoe moeilijk vond je de lesstof van dit vak? (1 = makkelijk 10 = moeilijk)</p>
<label for="cijfer">Cijfer</label>
<input type="number" id="cijfer" name="cijfer">
<p>Hoe moeilijk vond je de uitleg van dit vak? (1 = makkelijk 10 = moeilijk)</p>
<label for="cijfer">Cijfer</label>
<input type="number" id="cijfer" name="cijfer">
<p>Hoe goed snap je dit vak? (1 = slecht 10 = goed)</p>
<label for="cijfer">Cijfer</label>
<input type="number" id="cijfer" name="cijfer">

<input type="submit" value="Submit">
       </form>
    </main>  

  <script src="./scripts/js.js"></script>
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

***

### Dark-mode

https://web.dev/color-scheme/

https://stackoverflow.com/questions/72922557/light-dark-mode-in-html-without-css-only-html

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

***

### Forms on different pages

```CSS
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
***

### Save data

```JS
const allForms = document.querySelectorAll('form');
const maxForms = 7;

if (window.localStorage) {
 const allSubmitInputs = document.querySelectorAll('input[type="submit"]');

 allSubmitInputs.forEach(elem => {
  elem.classList.add("invisible");
	});

 var formData = {
 forms: {}
 }

 function generateJsonFromForm(formID) {
  var form = {}
  const elements = Array.from(document.querySelectorAll(`#${formID} input:not([type="submit"]), #${formID} select`));
  elements.forEach(elem => {
    const elementName = elem.getAttribute('name');
    const elementValue = elem.value;
    form[elementName] = elementValue;
   })

 formData.forms[formID] = form;

 const formJSON = JSON.stringify(form);
 return formJSON;
	}

 async function putFormDataInLocalStorage(key, formJSON) {
 window.localStorage.setItem(key, formJSON);
	}

 function putFormInputValuesBackFromLocalStorage() {
  allForms.forEach(elem => {
  const formID = elem.getAttribute('id');

  if (window.localStorage.getItem(formID)) {
   const localStorageData = JSON.parse(window.localStorage.getItem(formID));

   Object.keys(localStorageData).forEach(key => {
    const inputElement = document.querySelector(`#${formID} input[name="${key}"], #${formID} select[name="${key}"]`);
    inputElement.value = localStorageData[key];
				})
			}
		})
	}

   putFormInputValuesBackFromLocalStorage()

   allForms.forEach(elem => {
     elem.addEventListener('input', event => {
	const formID = elem.getAttribute('id');
	const formJSON = generateJsonFromForm(formID);
	putFormDataInLocalStorage(formID, formJSON);
		})
	})
}
```

***

### Steps

Right now I have the steps in text, because I wanted to let students who fill in the form know how many steps there are.

![screencapture-127-0-0-1-5500-2023-05-25-15_49_25](https://github.com/DragonSake/browser-technologies-2223/assets/40611000/e1ad0ba6-2777-4dc6-9a14-64a5d4ea5f83)

What I'm going to do if I have more time left

![image](https://github.com/DragonSake/browser-technologies-2223/assets/40611000/a31489c3-f49c-4581-b93c-708d64ed2e67)

![image](https://github.com/DragonSake/browser-technologies-2223/assets/40611000/fd444ee4-ad36-42b0-b94f-5833b5207814)

![image](https://github.com/DragonSake/browser-technologies-2223/assets/40611000/79f72ac1-0e12-43f3-a186-cd3e65bada5e)


