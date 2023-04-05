# Wednesday 29 March 2023

```HTML
<body>
    <main>
      <form>
        <h1>Enquête Minor Web Design & Development</h1>
          <fieldset>
            <legend>Personal information 1/7</legend>
            <ul>
              <li>
                <!-- <label for="name">Name:</label> -->
                <input type="text" id="name" name="name" placeholder="Name*" required>
              </li>
              <li> 
                <!-- <label for="studentnumber">Studentnumber:</label> -->
                <input type="text" id="studentnumber" name="studentnumber" placeholder="Studentnumber*" pattern="500[0-9]{6}" required>
              </li>
              <li> 
                <!-- <label for="email">Email:</label> -->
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

</html>
```