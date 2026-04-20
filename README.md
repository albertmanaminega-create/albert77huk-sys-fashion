 <title> FASHION COATS</title>
        </head>
        <body>
            <nav>
                <ul>
                    <li><a href="#">Home</a></li>
                      <li><a href="#">Order</a></li>
                        <li><a href="#">Good</a></li>
                          <li><a href="#">Design</a></li>  
                            <li><a href="#">Order</a></li>
                </ul>
            </nav>
        </body>
        <style>
            *{
                margin :0;
                padding:0;
                font-family: Arial, Helvetica, sans-serif;
            }
            body{
                background-color: rgb(100, 100,100);
            }
            .tabs{
                display: flex;

                justify-content:space-around;
                padding: 20px;
                font-size: 14px;
                letter-spacing: 2px;
                background-color:rgb(8,18,34);
            }
            .tabs a:hover{
                text-decoration: none;
                color:rgb(90,208, 200);
                cursor:pointer;

            }
            .tabs a{
                color:#e1f7fa;
                text-decoration:none;
            }
            #pics{
                display: inline;
                justify-content: end;
            }
            .container{
                display: flex;
                justify-content: right;
                align-items: right;
                height: 80vh;
            }
            left{
                position: fixed;
                width: 400px;
            }
            .right{
                width: 40%;
                padding: 150px;
            }
            .right h1{
                font-size: 50px;
                font-weight: bold;
            }
            .right p{
                font-size: 16px;
            }
            .star{
                padding: 20px;
                margin: 10px;
            }
            .star span{
                font-size: 60px;
                color:gold;
            }
            .middle{
                display: inline-block;
                margin-top: 20px;
                padding: 15px 50px;
                background-color: rgb(95, 60, 14);
                color:rgb(4, 119, 157);
                text-decoration: none;
                font-weight: 600;
                border: radius 20px;
            }
            .middle:hover{
                background: yellow;
                color:beige;
            }
            .vertical{
                justify-content: space-around;
                position: absolute;
                padding: 20px;
                top:50%;
                right:10px;
                transform: rotate(90deg);
                font:200px;
                letter-spacing: 4px;
                color:rgb(238, 244, 245);
            }
            .image{
                display: flex;
                margin: 10px;
                justify-content: left;
                padding:50px;
                align-item:left;
            }
            button{
                margin-top: 20px;
                padding:15px 50px;
                background-color: antiquewhite;
                color:rgb(5, 119, 157);
                text-decoration: none;
                font-weight: 600;
                border-radius:20px;
                height:20px;
                width:80px;
            }
            button{
                background: hover{
                    background:red;
                    color:rgb(241,227,227);
                }
            }
            nav{
                background-color: chartreuse;
                padding: 1 rem;
            }
            nav ul{
                list-style-type: none;
                margin:0;
                padding:0;
                display:flex;
                justify-content: space-around;
            }
            nav ul li{
                display:inline;
            }
            nav ul li a{
                color:black;
                text-decoration: none;
                padding: 0.5rem 1rem;
                display: block;
            }
            nav ul li a:hover{
                background-color: #b72a46;
                border-radius: 5px;
            }
        </style>
        <div class="container">
            <img src="image3.jpg" alt="perfect summer coat" width="500" height="600"/>
            <img src="image4.jpg" alt="long geometric nlyon for men" width="500" height="600"/>
        </div>
        <div class="left">
            <h1>SUMMER COATS</h1>
            <p><b>good quality </b></p>
            <div class="stars">
                <h2>Stock with quality</h2>
                <span>&&&&</span>
            </div>
            <div class="middle">
            <a href="middle.html"class="middle">BUY NOW</a>
        </div>
        <div class="vertical">NEW NEW NEW NEW</div>
        </html>
