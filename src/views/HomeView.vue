<template>  
<div>
    <div>
    <h1>Burgers</h1>
    <Burger v-for="burger in burgers"
            v-bind:burger="burger" 
            v-bind:key="burger.name"/>
    </div>
    <div id="map" v-on:click="addOrder">
    click here
    </div>
</div>

</template>

<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'

const socket = io("localhost:3000");

function MenuItem(name, img_url, kcal, gluten, lactose){
  this.name = name;
  this.img_url = img_url;
  this.kcal = kcal;
  this.gluten = gluten;
  this.lactose = lactose;

  return this.name + this.img_url + this.kcal + this.gluten + this.lactose;
};

const burgers = [new MenuItem("Classic burger", "1MD031-lab-2026/burgerdudes.jpeg", 500, true, true),
                new MenuItem("Chicken burger", "1MD031-lab-2026/chicken burger.avif", 400, true, true),
                new MenuItem("MEGA burger", "1MD031-lab-2026/mega burger.jpeg", 10000, true, true)
    ];


export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addOrder: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
      socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: event.clientX - 10 - offset.x,
                                           y: event.clientY - 10 - offset.y },
                                orderItems: ["Beans", "Curry"]
                              }
                 );
    }
  }
}
</script>

<style>
  #map {
    width: 300px;
    height: 300px;
    background-color: red;
  }
</style>