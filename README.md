# ziyaaa-birthday
document.getElementById("surpriseBtn")
.addEventListener("click",()=>{

const photo = document.getElementById("surprisePhoto");
const msg = document.getElementById("surpriseMessage");

photo.classList.remove("hidden");
msg.classList.remove("hidden");

gsap.fromTo(
"#surprisePhoto",
{
opacity:0,
scale:0,
rotation:-15
},
{
opacity:1,
scale:1,
rotation:0,
duration:1.5,
ease:"back.out(1.7)"
}
);

gsap.fromTo(
"#surpriseMessage",
{
opacity:0,
y:50
},
{
opacity:1,
y:0,
duration:1.5
}
);

});#surprisePhoto{
    margin-top:20px;
}

#surprisePhoto img{
    width:280px;
    height:350px;
    object-fit:cover;
    border-radius:20px;
    border:4px solid #ff66cc;
    box-shadow:0 0 30px #ff66cc;
}<div id="surprisePhoto" class="hidden">
    <img src="ziya.jpg" alt="ZIYA">
</div>

<div id="surpriseMessage" class="hidden">
    🌹 You are Amazing, Beautiful & Special 🌹
    <br><br>
    ❤️ Happy Birthday ZIYA ❤️
</div>
