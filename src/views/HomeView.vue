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
            v-bind:key="burger.name"/>    
    </div>
    </nav>
    </section>


    <section id="information"> 
        <h2> Fyll i dina uppgifter! </h2>

        <form>
        <p>
            <label for="name">Name</label><br>
            <input type="text" id="name" name="name" required="required" placeholder="Name">
        </p>
        
        <p>
            <label for="email">E-mail</label><br>
            <input type="email" id="email" name="email" required="required" placeholder="E-mail address">
        </p>

        <p>
            <label for="address">Street</label><br>
            <input type="text" id="address" name="address" required="required" placeholder="Street">
        </p>

        <p>
            <label for="housenumber">House number</label><br>
            <input type="number" id="housenumber" name="housenumber" required="required" placeholder="House number">
        </p>

        <p>
            <label for="payment_method">Payment Method</label><br>
            <select id="payment_method" name="payment_method">
                <option select="selected">Credit Card</option>
                <option>Debit Card</option>
                <option>Apple Pay</option>
            </select>
        </p>


        <p>
            <label for="Female">Female</label><br>
            <input type="radio" id="female" name="gender" value="female">
        </p>
        
        <p>
            <label for="Male">Male</label><br>
            <input type="radio" id="male" name="gender" value="male">
        </p>

          <p>
            <label for="other">Other</label><br>
            <input type="radio" id="other" name="gender" value="other">
        </p>

        <p>
            <label for="wish not to disclose">Wish not to disclose</label><br>
            <input type="radio" id="wish not to disclose" name="gender" value="prefer_not_to_say" checked="checked">
        </p>

        

        <p>
            <textarea id="comments" name="comments" rows="4" cols="50" placeholder="Comments" maxlength="500"></textarea>
        </p>    

        
        </form>

    </section>

    <button type="submit">
        <img src="/Users/tessa/Desktop/VScode/1MD031-lab-2026/pictures/send.jpeg" width="20">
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

const burgers = [new MenuItem("Classic burger", "pictures/burgerdudes.jpeg", 500, true, true, "Vår klassiska burgare"),
                new MenuItem("Chicken burger", "pictures/chicken burger.avif", 400, true, true, "Krispigaste online kycklingburgare 2026"),
                new MenuItem("MEGA burger", "pictures/mega burger.jpeg", 10000, true, true, "Våran största burgare med spännande chiliöverraskning om du inte orkar äta upp")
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

@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Eater&display=swap');

body {
    font-size: 12pt;
    font-family: "arial";
}

p {
    color: black;
    text-align: start;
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
    padding: 20pt;
    font-size: 30pt;
}

section{
    border: 5pt, dotted, yellowgreen;
    padding: 10pt;
    margin: 2%;
    
}


nav{
    text-align: center;
    padding: 5pt;
}

button{
    margin: 15pt 0pt 30pt 100pt;
    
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

.box {
     background-color: #a7b1f7;
     color: #000000;

     padding: 20px;
     margin: 3%;
     font-size: 110%;
     border: 3pt, dotted, yellowgreen;

     grid-column-end: span 1;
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
    padding: 50pt;
}
</style>