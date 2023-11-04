 <!DOCTYPE html>

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div id="center"></div>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js" integrity="sha512-16esztaSRplJROstbIIdwX3N97V1+pZvV33ABoG1H2OyTttBxEGkTsoIVsiP1iaTtM8b3+hu2kB6pQ4Clr5yug==" crossorigin="anonymous" referrerpolicy="no-referrer"></script>
    <script src="script.js"></script>
</body>
</html>
-_____________________________________________________________________________________

*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
html, body{
    height: 100%;
    width: 100%;
}


#center{
        height: 400px;
        width: 700px;
        /* background-color: blueviolet; */
        top: 50%;
        left: 50%;
        position: absolute;
        transform: translate(-50%, -50%);
}
.imagediv{
    position: absolute;
    width: 150px;
    height: 200px;
    overflow: hidden;
}
.imagediv img{
    transform: translateY(100%);
    width: 100%;
    height: 100%;
    object-fit: cover;
}
____________________________________________________________________________________

const btn=document.querySelector("#throttle");

const throttleFunction=(func, delay)=>{
    let prev = 0; 
return (...args) => {
    let now = new Date().getTime(); 
    console.log(now-prev, delay); 

    if(now - prev> delay){ 
    prev = now;
    return func(...args);  
    }
}
}
document.querySelector("#center").addEventListener(
    "mousemove", 
    throttleFunction((dets)=>{
        var div = document.createElement("div");
        div.classList.add("imagediv");
        div.style.left = dets.clientX+ 'px';
        div.style.top = dets.clientY+ 'px';

        var img = document.createElement("img");
        img.setAttribute("src", "https://images.unsplash.com/photo-1698761879886-0ad922386193?auto=format&fit=crop&q=60&w=500&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxlZGl0b3JpYWwtZmVlZHwxNXx8fGVufDB8fHx8fA%3D%3D")
        div.appendChild(img);


        document.body.appendChild(div);

        gsap.to(img,{
            y: "0",
            ease : Power1,
            duration: .2
        });
        gsap.to(img,{
            y: "100%",
            delay: .7,
            ease: Power2,
            duration: .2
        });

        setTimeout(function(){
            div.remove();
        },2000)
}, 400)
);

