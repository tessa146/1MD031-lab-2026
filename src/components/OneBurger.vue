<template>
<div class="wrapper">
  <div class="box a">

    <h3> Classic Burger </h3>

    <img src="/Users/tessa/Desktop/VScode/1MD031-lab-2026/pictures/burgerdudes.jpeg" alt="classic burger" width=200 height="200" title="Classic burger">
        
      <div> 
        <br> Våran klassiska burgare innehållandes: <br> <br>           
            
            <ul>
              <li>Bröd från svenskt korn, innehåller <span class="allergens"> Gluten </span>, <br>
                  glutenfritt bröd: +15 kr <br>
                  kan innehålla spår av <span class="allergens">Nötter och Soja</span> </li>

              <li>Ost från österikiska frigående får, innehåller <span class="allergens">Laktos</span></li>

              <li>110% bästaste nötköttet, innehåller även <span class="allergens"> Ägg</span> <br>
                    och potatisstärkelse</li>

              <li>Grönsaker: Inga grönsaker, endast manlighet</li>

            </ul>
            
        </div>
    </div>
  </div>

  <div>
    {{ burger.name }}:  {{ burger.kcal }} kcal
  </div>
</template>


<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>

div{
    text-align: center;
    padding: 5pt;
}

ul {
    display: grid;
    grid-template-rows: repeat(auto-fill);
    gap: 1em;
    padding: 5pt;
    text-align: left;
}

.wrapper {
     display: grid;
     grid-gap: 10px;
 }

.box {
     background-color: #a7b1f7;
     color: #000000;
     border-radius: 5px;
     padding: 20px;
     font-size: 110%;
     border: 3pt, dotted, yellowgreen;

}

 .a {
     grid-column: 1;
 }
</style>