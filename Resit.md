# Feedback
* Write readme
* Grades that the user gives to subjects must be larger
* Each page of the form must be in a fieldset instead of a form

***

## Grades that the user gives to subjects must be larger

### Before
```CSS
input[type=number]{
    font-size: 1em;
}
```

![image](https://github.com/DragonSake/browser-technologies-2223/assets/40611000/7ae79f75-9e77-4254-8e44-a1059f4dc64d)

![image](https://github.com/DragonSake/browser-technologies-2223/assets/40611000/38020cbd-fb76-4e66-bbf4-38b9ac717ab0)

### After
```CSS
input[type=number]{
    font-size: 1.5em;
}
```

![image](https://github.com/DragonSake/browser-technologies-2223/assets/40611000/ff3861ff-5915-443b-b50a-1c07b88da9a7)

![image](https://github.com/DragonSake/browser-technologies-2223/assets/40611000/31aad4d4-a04b-451c-8b9a-c571d89fdf3d)

***

## Each page of the form must be in a fieldset instead of a form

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
```

```