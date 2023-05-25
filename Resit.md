# Monday 22 May 2023

## Feedback
* Write readme
* Grades that the user gives to subjects must be larger
* Each page of the form must be in a fieldset instead of a form

***

## Grades that the user gives to subjects must be larger

The grades that the user gives to the subjects were too small to read so I made it bigger by adding .5em to the font-size.

### Before
```CSS
input[type=number]{
    font-size: 1em;
}
```

<img src="https://github.com/DragonSake/browser-technologies-2223/assets/40611000/7ae79f75-9e77-4254-8e44-a1059f4dc64d" width="500" />

<img src="https://github.com/DragonSake/browser-technologies-2223/assets/40611000/38020cbd-fb76-4e66-bbf4-38b9ac717ab0" width="500" />

### After

```CSS
input[type=number]{
    font-size: 1.5em;
}
```

<img src="https://github.com/DragonSake/browser-technologies-2223/assets/40611000/ff3861ff-5915-443b-b50a-1c07b88da9a7" width="500" />

<img src="https://github.com/DragonSake/browser-technologies-2223/assets/40611000/31aad4d4-a04b-451c-8b9a-c571d89fdf3d" width="500" />

***

## Each page of the form must be in a fieldset instead of a form

My survey contains multiple forms which is not my intention. I want to make one form that contains multiple fieldsets.

### Before
```HTML
<form id="wafs">
</form>

<form id="cssttr">
</form>

<form id="pwa">
</form>

<form id="bt">
</form>

<form id="rtw">
</form>

<form id="hcd">
</form>
```

```CSS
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

### After

```HTML
<fieldset id="wafs">
</fieldset>

<fieldset id="cssttr">
</fieldset>

<fieldset id="pwa">
</fieldset>

<fieldset id="bt">
</fieldset>

<fieldset id="rtw">
</fieldset>

<fieldset id="hcd">
</fieldset>
```

```CSS
#personal:invalid a{
    background-color: grey;
    pointer-events: none;
    opacity: 30%;
}

fieldset:first-of-type{
    margin-top: 5em;
}

fieldset{
    margin: 5em;
    border: none;
    display: none;
}

fieldset#personal:target {
    display: block;
}

fieldset#wafs:target{
    display: block;
}

fieldset#cssttr:target{
    display: block;
}

fieldset#pwa:target{
    display: block;
}
fieldset#bt:target{
    display: block;
}

fieldset#rtw:target{
    display: block;
}

fieldset#hcd:target{
    display: block;
}
```

```JS
const allForms = document.querySelectorAll('fieldset');
```