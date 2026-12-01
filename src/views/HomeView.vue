<template>  

    <header> 
        <img src="/pictures/background.png" id="background">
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
        
       <div class="form">
        
        <div>
        
            <h2> Fyll i dina uppgifter! </h2>
        <form>
        <p>
            <label for="name">Namn</label><br>
            <input v-model="name" type="text" id="name" required="required" placeholder="Namn">
        </p>
        
        <p>
            <label for="email">E-mail</label><br>
            <input v-model="email" type="email" id="email" required="required" placeholder="E-mail adress">
        </p>

        <p>
            <label for="payment_method">Betalningsmetod</label><br>
            <select v-model="payment_method" id="payment_method">
                <option>Credit Card</option>
                <option>Debit Card</option>
                <option>Apple Pay</option>
            </select>
        </p>


        <p>
            <label for="Female">Kvinna</label><br>
            <input v-model="gender" type="radio" id="female" value="Female">
        </p>
        
        <p>
            <label for="Male">Man</label><br>
            <input v-model="gender" type="radio" id="male" value="Male">
        </p>

          <p>
            <label for="other">Annat</label><br>
            <input v-model="gender" type="radio" id="other" value="Other">
        </p>

        <p>
            <label for="wish not to disclose">Vill inte ange</label><br>
            <input v-model="gender" type="radio" id="wish not to disclose" value="Prefer not to say" checked="checked">
        </p>

        

        <p>
            <textarea v-model="comments" id="comments" rows="10" cols="50" placeholder="Kommentarer" maxlength="500"></textarea>
        </p>    

        </form>
        </div>

        <div v-on:click="setLocation">
            <h2> Var ska vi leverera din beställning? </h2> 

            <div id="map">
            <img src="/pictures/polacks.jpg">
            <div v-bind:style="{left: location.x + 'px', top: location.y + 'px', position: 'absolute'}"> T </div>
            </div>

            

        </div>
     </div>

    </section>

    <button v-on:click=buttonEvent() type="submit">
        <img src="/pictures/send.jpeg" width="20">
            Submit order
    </button>

    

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
      order: {},
      name: "",
      email: "",
      payment_method: "Credit Card",
      gender: "",
      comments: "",
      location: { x: 0, y: 0},
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random()*100000);
    },
    addOrder: function (event) {
      var offset = {x: event.currentTarget.getBoundingClientRect().left,
                    y: event.currentTarget.getBoundingClientRect().top};
    this.location.x = event.offsetX -2; // mouse click coords relative to the target element
    this.location.y = event.offsetY -2; //-2 should account for size of the T
    
      socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: this.location.x, //matching coords exactly to location on map
                                           y: this.location.y },
                                orderItems: ["Beans", "Curry"]
                              }
                 );
    },

    setLocation: function(event){
        this.location.x = event.offsetX -2; // mouse click coords relative to the target element
        this.location.y = event.offsetY -2; 
    },
    buttonEvent: function() {
        console.log("name: " + this.name);
        console.log("email: " + this.email);
        console.log("payment method: " + this.payment_method);
        console.log("gender: " + this.gender);
        console.log("comments: " + this.comments);
        console.log(this.order);
         
        socket.emit("addOrder", { orderId: this.getOrderNumber(),
                                details: { x: this.location.x, //matching coords exactly to location on map
                                            y: this.location.y, 
                                            name: this.name,
                                            email: this.email,
                                            payment_method: this.payment_method,
                                            gender: this.gender,
                                            comments: this.comments},
                                orderItems: this.order
                              }
                 );
        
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

.form {
    display: grid;
     grid-template-columns: 50% 50%;
     grid-gap: 10px;
}

.allergens { 
    color: red;
    font-weight: bold
}

button:hover {
  color: blue;
}

/* style by id */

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
    text-align: center;
    width: 90%;
    height: 70vh;
    overflow: scroll;
    position: relative;
}

</style>