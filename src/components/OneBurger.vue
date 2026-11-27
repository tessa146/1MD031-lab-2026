<template>

<div class="box">
    
  <h3> {{ burger.name }} </h3>

    <img v-bind:src="burger.img_url" width=200 height="200">
        
      <div> 
        {{ burger.description }} 
            
            <ul>
              <li>
                {{ burger.kcal }} kcal
              </li>

              <li v-if="burger.gluten">
                Innehåller <span class="allergens">Gluten</span>, glutenfritt bröd: +15 kr
              </li>

              <li v-if="burger.lactose">
                Innehåller <span class="allergens">Laktos</span>
              </li>

            </ul>
            
      </div>  
      <div class="modifyOrder">
        <button v-on:click=increaseOrder()>
            +
        </button>
        
        <p> {{ amountOrdered }} </p>

         <button v-on:click=decreaseOrder()>
            -
        </button>
    </div>
</div>  
</template>


<script>

export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
  data: function () {
  return {
    amountOrdered: 0,
  }
},

methods: {
  increaseOrder: function() {
  amountOrdered ++;
  console.log("hej");
},

decreaseOrder: function(){
  if (amountOrdered > 0){
    amountOrdered --;
    }
  }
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