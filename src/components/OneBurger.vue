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
        <button v-on:click=decreaseOrder()>
            -
        </button>
        
        <p> {{ amountOrdered }} </p>

        <button v-on:click=increaseOrder()>
            +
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
    this.amountOrdered++;
    this.$emit("orderModified", {name: this.burger.name, amount: this.amountOrdered});
},

decreaseOrder: function(){
    if (this.amountOrdered > 0){
      this.amountOrdered--;
      this.$emit("orderModified", {name: this.burger.name, amount: this.amountOrdered});
    }
  }
}
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>

div{
    padding: 5pt;
}

ul {
    display: grid;
}



.box {
     background-color: #a7b1f7;
     color: #000000;
     border-radius: 5px;
     padding: 5%;
     margin: 5%;
     font-size: 110%;
     border: 3pt, dotted, yellowgreen;

}

button{
  background-color: aquamarine;
  padding: 1%;
  height: 7%;
  width: 6%;
  margin: 3%;
  
}

.modifyOrder{
  display: flex;
  flex-direction: row;
  justify-content: center;
  
}

</style>