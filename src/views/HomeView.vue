<template>  

    <header> 
        <img src="/Users/tessa/Desktop/VScode/1MD031-lab-2026/pictures/background.png" id="background">
        <h1>Välkommen till Burger Online</h1>
    </header>


    <section id="menuSection">  
    <nav>
        <h2> 
            Välj din burgare! 
        </h2>
    
    <div class="wrapper">  
    <Burger v-for="burger in menu"
            v-bind:burger="burger" 
            v-bind:key="burger.name"
            v-on:orderModified="addToOrder($event)"/>    
    </div>
    </nav>
    </section>

    <section id="information"> 
        <h2> Fyll i dina uppgifter! </h2>

        <form>
        <p>
            <label for="name">Name</label><br>
            <input v-model="name" type="text" id="name" required="required" placeholder="Name">
        </p>
        
        <p>
            <label for="email">E-mail</label><br>
            <input v-model="email" type="email" id="email" required="required" placeholder="E-mail address">
        </p>

        <p>
            <label for="address">Street</label><br>
            <input v-model="adress" type="text" id="address" required="required" placeholder="Street">
        </p>

        <p>
            <label for="housenumber">House number</label><br>
            <input v-model="housenumber" type="number" id="housenumber" required="required" placeholder="House number">
        </p>

        <p>
            <label for="payment_method">Payment Method</label><br>
            <select v-model="payment_method" id="payment_method">
                <option>Credit Card</option>
                <option>Debit Card</option>
                <option>Apple Pay</option>
            </select>
        </p>


        <p>
            <label for="Female">Female</label><br>
            <input v-model="gender" type="radio" id="female" value="female">
        </p>
        
        <p>
            <label for="Male">Male</label><br>
            <input v-model="gender" type="radio" id="male" value="male">
        </p>

          <p>
            <label for="other">Other</label><br>
            <input v-model="gender" type="radio" id="other" value="other">
        </p>

        <p>
            <label for="wish not to disclose">Wish not to disclose</label><br>
            <input v-model="gender" type="radio" id="wish not to disclose" value="prefer_not_to_say" checked="checked">
        </p>

        

        <p>
            <textarea v-model="comments" id="comments" rows="10" cols="50" placeholder="Comments" maxlength="500"></textarea>
        </p>    

        
        </form>

    </section>

    <button v-on:click=buttonEvent() type="submit">
        <img src="/Users/tessa/Desktop/VScode/1MD031-lab-2026/pictures/send.jpeg" width="20">
            Submit order
    </button>

    <div id="map" v-on:click="addOrder">
    click here </div>

    <footer> <!-- copyright --> 
        <hr>
        <p>Copyright &copy; 2026 BurgerOnline</p>
    </footer>





</template>

<script>
import menu from '../assets/menu.json'
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'

const socket = io("localhost:3000");

function MenuItem(name, img_url, kcal, gluten, lactose, description){
  this.name = name;
  this.img_url = img_url;
  this.kcal = kcal;
  this.gluten = gluten;
  this.lactose = lactose;
  this.description = description;

  return this;
};






export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      menu,
      order: [],
      name: "",
      email: "",
      adress: "",
      housenumber: "",
      payment_method: "Credit Card",
      gender: "",
      comments: ""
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
    },
    buttonEvent: function() {
        console.log("name: " + this.name);
        console.log("email: " + this.email);
        console.log("adress: " + this.adress);
        console.log("housenumber: " + this.housenumber);
        console.log("payment method: " + this.payment_method);
        console.log("gender: " + this.gender);
        console.log("comments: " + this.comments);
    },
    
    addToOrder: function(event){
        this.order[event.name] = event.amount;
        console.log(this.order);
    }
  }
  }
</script>


<style>

@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Eater&display=swap');

body {
    font-size: 12pt;
    font-family: "arial";
}

p {
    color: black;
    text-align: start;
    padding: 0% 0% 0% 2%;
}



header{
    text-align: center;
    height: 35vh;
    width: 96%;
    overflow: hidden;

    #background{
        width: 100%;
        opacity: 0.7; 
    }

    h1 {
        width: 70vw;
        text-align: center;
        font-family: "Eater";
        font-size: 36pt;
        color:rgb(255, 0, 114);
        position: absolute;
        margin-top: -85vh;
        margin-left: 13vw;
        
    }  
}

h2{
    text-align: center;
    padding: 2%;
    font-size: 30pt;
}

section{
    border: 5pt, dotted, yellowgreen;
    padding: 0%;
    margin: 2%;
    
}


nav{
    text-align: center;
    padding: 5pt;
}

button{
    margin: 0% 0% 1.5% 3%;
    
}

nav ul {
    gap: 1em;
    padding: 5pt;
    text-align: left;
}


/* style by class */

.wrapper {
     display: grid;
     grid-template-columns: 33% 33% 33%;
     grid-gap: 10px;
}




/* style by id */

.allergens { 
    color: red;
    font-weight: bold
}

button:hover {
  color: blue;
}

#menuSection{
    background-color: black;
    color: white;
}

#information{
    h2{
    text-align: start;
    font-size: 2em;
}}

#map{
    background-color: red;
    height: 300px;
    width: 300px;
    text-align: center;
}
</style>