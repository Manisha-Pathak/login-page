<!DOCTYPE html>
<html lang="en">
  <head>
  	<meta charset="UTF-8">
  	<meta name ="viewport" content="width=device-width,initial-scaled=1.0">
  	<title> Modern login page</title>
  	<style>
  		/*1. Resetting Margin & Fonts*/
  		*{
  			margin: 0;
  			padding: 0;
  			box-sizing: border-box;
  			font-family: 'Segoe UI',Geneva,Verdana,sans-serif;
  		}
  		/* 2. Full Page Background(Dark & Blueish Glow)*/
  		body{
  			display:flex;
  			justify-content: center;
  			align-items: center;
  			min-height: 100vh;
  			background: radial-gradient(circle at top,#14213d,#0b0f19);
  			background-color: #0b0f19;
  			overflow: hidden;
  		}
  		/*Main Login Card (Glassmorphism Effect) */
  		.login-container{
  			width: 380px;
  			padding: 40px 30px;
  			background: rgba(255,255,255,0.03);/* transulant / halka glass look */
  			border:1px solid rgba(0, 212, 255, 0.25) ;
  			border-radius: 20px;
  			box-shadow: 0 15px 35px rgba(0, 0, 0, 0.7),inset 0 0 15px rgba(0, 212, 255, 0.05);
  		backdrop-filter: blur(12px);
  		text-align: center;	
  		}
  		/* 4. Heading "Login"(Cyan Gradient Glow) */
  		.login-container h2{
  			font-size: 2.8rem;
        font-weight: 600;
        margin-bottom: 35px;
        letter-spacing: 1px;
        /*Gradient Text Effect*/
        background: linear-gradient(135deg, #00f0ff, #00a8ff);
        -webkit-background-clip:text;
        -webkit-text-fill-color:transparent;
  		}
      /*Input Feild ke ander ki degine */
      .input-group input {
        width: 100%;
        padding: 16px 20px 16px 50px;/*left se space taaki icon ke uppar text na aye*/
        background: transparent;
        border: 1px solid rgba(255, 255, 255, 0.15);
        border-radius: 30px;
        color:#ffffff;
        font-size: 1rem;
        outline: none;
        transition: 0.3s ease;
      }
      /* Input ke liye placeholder ka colour halka karne ke liye*/
      .input-group .icon{
        position: absolute;
        right: 20px;
        color: #00d4ff;
        cursor: pointer;
        opacity: 0.7;
      }
      /* 6. Remember Me & Forget Password Row*/
      .option-row{
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 25px;
        font-size: 0.9rem;
      }

      .remember-me{
        color:#94a3b8;
        display: flex;
        align-items: center;
        gap: 8px;
        cursor: pointer;
      }
      .remember-me input {
        accent-color: #00a8ff;
        cursor: pointer;
      }
      .forgot-pass{
        color: #00a8ff;
        text-decoration: none;
        transition: 0.3s;
      }
      .forgot-pass:hover {
        text-decoration: underline;
      }
      /* Cyan Gradient Login Button */
      .login-btn {
        width: 100%;
        padding: 15px;
        background: linear-gradient(90deg, #00c6ff 0%,#00ffcc 100%);
        border: none;
        border-radius: 30px;
        color: #f172a;/* Dark text jaisa*/
        font-size: 1.2rem;
        font-weight: 600;
        cursor: pointer;
        transition: 0.3s ease;
        margin-bottom: 20px;
        box-shadow: 0 4px 15px rgba(0, 242, 254, 0.2);
      }
      .login-btn:hover {
        box-shadow: 0 0 25px rgba(0, 255, 204, 0.6);
        transform: scale(1.01);
      }
      /* 8. Register text Link */
       .register-text{
        color: #94a3b8;
        font-size: 0.9rem;
        margin-bottom: 35px;
       }
       .register-text a{
        color: #00ffcc;
        text-decoration: none;
        font-weight: bold;
       }

       .register-text a:hover{
        text-decoration: underline;  
       }
       /* 9.Footer ("SWIPE FOR CODE")*/
       .footer-action{
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-top: 10px;
       }
       .footer-action .line{
        flex: 1;
        height: 1.5px;
        background: linear-gradient(90deg,#00d4ff,transparent);
        margin-right: 15px;
       }
       .footer-action .action-text{
        color: #00d4ff;
        font-size: 0.85rem;
        letter-spacing: 2px;
        font-weight: bold;
       }
       .footer-action .arrows{
        color: #00d4ff;
        margin-left: 15px;
        letter-spacing: -1px;
        font-size: 1.1rem;
        font-weight: bold;
       }

  	</style>
  	</head>
  	<body>
      <!--Main Body-->
  		<div class="login-container">
        <!--Heading-->
  			<h2>Login</h2>
        <!---Form Feild-->
  			<form action="#" onsubmit="event.preventDefault();">
          <!-- Username box-->
  				<div class="input-group">
  					<i class="fa-regular fa-user icon"></i>
  					<input type="text" placeholder="Username" required>
  				</div>
          <!-- Password Box-->
          <div class="input-group">
            <i class="fa-solid fa-lock icon"></i>
            <input type="password" placeholder="Password" required >
            <i class="fa-regular fa-eye toggle-password"></i>
            </div>
            <!--Check and Forget Text-->
  				<div class="option-row">
  					<lebel class="remember-me">
  						<input type="checkbox">
              <span>Remeber me</span>
  					</lebel>
  					<a href="#" class="forgot-pass">Forgot password?</a>
  				</div>
          <!--Botton-->
  				<button type="submit" class="login-btn">Login</button>

          <!--Register Text-->
  				<p class="register-text">Don't have an account? <a href="#">Register</a></p>
  			</form>

       <!-- Bottom Design Element (Swipe For Code)-->
  			<div class="footer-action">
  				<span class="line"></span>
  				<span class="action-text">SWIPE FOR CODE</span>
  				<span class="arrows">&gt;&gt;&gt;</span>
  			</div>

  		</div>
  	</body>
  	</html>
