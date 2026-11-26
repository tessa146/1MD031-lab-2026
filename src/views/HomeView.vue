<template>  

    <header> 
        <img src="/Users/tessa/Desktop/VScode/1MD031-lab-2026/pictures/background.png" id="background">
        <h1>Välkommen till Burger Online</h1>
    </header>

    <section id="burgers">  
    <nav>
        <h2> 
            Välj din burgare! 
        </h2>
        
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

      <div class="box b">

        <h3> Chicken Burger </h3>
        <img src="/Users/tessa/Desktop/VScode/1MD031-lab-2026/pictures/chicken burger.avif" alt="chicken burger" width="200" height="200" title="Chicken Burger">

          <div> Krispigaste online kycklingburgare <br>
            utnämnd årets krispburgare 2026 av krispmyndigheten. Innehåller:

            
              <ul>
                <li>Bröd: Krispigt och grilljerat, innehåller <span class="allergens">Gluten</span>, <br> 
                    glutenfritt bröd: +15 kr <br>
                    kan innehålla spår av <span class="allergens">Nötter, Ägg och Soja</span></li>

                <li>Ost från Frankrike, krämig och krispig innehåller <span class="allergens">Laktos</span></li>

                <li>100% frigående kyckling, ekologisk och väldigt krispig</li>

                <li>Grönsaker: Krisplök, Krispig tomat och Krispsallad</li>
              </ul>
            
          </div>
        
      </div>

      <div class="box c">
        <h3> MEGA Burger </h3>
        <img src="/Users/tessa/Desktop/VScode/1MD031-lab-2026/pictures/mega burger.jpeg" alt="mega burger" width="200" height="200" title="MEGA burger">
          <div> Våran största och läskigaste burgare <br>
            spännande överraskning om du inte orkar äta upp!! Innehåller:

            
              <ul>
                <li>Läskigt bröd med chiliöverraskning, innehåller <span class="allergens">Gluten</span> <br>
                    glutenfritt bröd: +15 kr (och +30 chiliöverraskning) <br>
                    kan innehålla spår av <span class="allergens">Nötter och Soja</span></li>

                <li>Ost från österikiska frigående får, innehåller <span class="allergens">Laktos</span></li>

                <li>100% frigående kyckling, ekologisk <br>
                    väldigt krispig och oväntad läskig överraskning </li>

                <li>Läskig coleslaw!</li>

              </ul>
            
          </div>
            </div>
        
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

@import url('https://fonts.googleapis.com/css2?family=Agbalumo&family=Cormorant:wght@700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Eater&display=swap');

body {
    font-size: 12pt;
    font-family: "arial";
}

main, section, footer {
    margin: 20pt;
}

header{
    text-align: center;
    margin: 15pt;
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


p {
    color: black;
    text-align: start;
}

div, nav{
    text-align: center;
    padding: 5pt;
}


section{
    border: 5pt, dotted, yellowgreen;
    padding: 10pt;
    
}

button{
    margin: 15pt 0pt 30pt 100pt;
    
}

/* nav ul li {
    display: inline-block;
    background-color: grey;
    padding: 1em;
    margin: 1em;
} */


nav ul {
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
     flex-direction: row;

}
  
.a {
     grid-column: 1;
 }
 .b {
     grid-column: 2;
 }
 .c {
     grid-column: 3;
 }

 
 

 
 
 

.Very-good {
    color: green;
}

.Master {
    color: green;
    font-weight: bold;
}

.allergens { 
    color: red;
    font-weight: bold
}

button:hover {
  color: blue;
}


#burgers{
    background-color: black;
    color: white;
}

#information{
    padding: 50pt;
}
</style>