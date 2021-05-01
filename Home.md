Welcome to the html-programs wiki!
<!DOCTYPE html>
<html>
<head>
	<title>loginform</title>
	
       <style>
          body{
	margin:0;
	padding:0;
	background:url(loginbg.png);
	background-size: cover;
}

.loginbox
{   
	position: absolute;
	width:470px;
	height:520px;
	top:50%;
	left:50%;
	transform: translate(-50%,-50%);
	background:rgb(0,0,50);
	color:#fff;
	margin:10px; 
	box-sizing: border-box;
}

.logo
{
	position: absolute;
	width:100px;
	background:#fff;
	height:100px;
	border-radius: 50%;
	top:-50px;
	left:calc(50% - 50px);
}

h1{
	margin-top:70px;
	padding: 0 0 20px;
	text-align: center;
	font-size: 22px;
	

}

.loginbox p
{
	font-weight: bold;
	padding: 10px;
	margin:0px;
}

.loginbox input
{

	width:90%;
	margin-bottom: 20px;
}

.loginbox input[type="text"] , input[type="password"]
{
	border:none;
	border-bottom: 1px solid #fff;
	background:transparent;
	height: 40px;
	margin-left: 10px;
	color: #fff;
	font-size: 16px;
}

.loginbox input[type="submit"]
{
	border:none;
	outline: none;
	font-size: 18px;
	margin-left: 20px;
	margin-top: 20px;
	border-radius: 25px;
	background:orange;
	height: 40px;
	padding: 5px;
	font-weight: bold;
}

.loginbox input[type="submit"]:hover
{
	background: rgb(0,0,200);
	cursor: pointer;
	color:#fff;

}

.loginbox a
{
	text-decoration: none;
	font-size: 16px;
	line-height: 20px;
	color:darkgrey;
}

.loginbox a:hover
{
 color: #ffc107;
}
</style>
</head>
<body>
      <div class="loginbox">
      	<img src="loginlogo.png" class="logo">
      	  <h1>LOGIN HERE</h1>
      	  <form>
      		<p>Username :</p>
      		<input type="text" name="" placeholder="Enter Username">
      		<p>Password:</p>
      		<input type="password" name="" placeholder="Enter password">
      		<input type="submit" value="Login" name=" "><br>
      		<a href="#">Lost your Password?</a><br>
      		<a href="#">Don't have an account?</a>
      	</form>



      </div>

</body>
</html>