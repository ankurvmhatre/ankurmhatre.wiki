<!DOCTYPE html>
<html lang="en">
<head>
<style>
header, footer {
    padding: 1em;
    color: white;
    background-color: black;
    clear: left;
    text-align: center;
}
</style>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
  <style>
  .carousel-inner > .item > img,
  .carousel-inner > .item > a > img {
      width: 50%;
      margin: auto;
  }
  </style>
</head>
<body>
<header><img src="images1.png"> </header>
<nav class="navbar navbar-inverse">
  <div class="container-fluid">
<div class="navbar-header">
<button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#myNavbar">
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
      </button>
      <a class="navbar-brand" href="#">sports.com</a>
    </div>
<div class="collapse navbar-collapse" id="myNavbar">
<ul class="nav navbar-nav navbar-right">
      <li class="active"><a href="#">Home</a></li>	
      <li><a href="3.html"><span class="glyphicon glyphicon-user"></span> Sign Up</a></li>
      <li><a href="2.html"><span class="glyphicon glyphicon-log-in"></span> Login</a></li>
    </ul>
</div>
</nav>

<div class="container">
  <br>
  <div id="myCarousel" class="carousel slide" data-ride="carousel">
   
    <ol class="carousel-indicators">
      <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
      <li data-target="#myCarousel" data-slide-to="1"></li>
      <li data-target="#myCarousel" data-slide-to="2"></li>
      <li data-target="#myCarousel" data-slide-to="3"></li>
    </ol>

   
    <div class="carousel-inner" role="listbox">

      <div class="item active">
        <img src="Cricket-3.jpg" alt="CRIC" width="300" height="200">
        <div class="carousel-caption">
          <h3>CRICKET</h3>
          <p>BAT AND BALL</p>
        </div>
      </div>

      <div class="item">
        <img src="the-ball-488717_960_720.jpg" alt="Chania" width="300" height="200">
        <div class="carousel-caption">
          <h3>BALL</h3>
          <p> BALL</p>
        </div>
      </div>
    
      <div class="item">
        <img src="badminton_racket.JPG" alt="BM" width="300" height="200">
        <div class="carousel-caption">
          <h3>badminton</h3>
          <p>badminton_racket</p>
        </div>
      </div>

      <div class="item">
        <img src="download.jpg" alt="BASEBALL" width="300" height="200">
        <div class="carousel-caption">
          <h3>BASEBALL</h3>
          <p>BALL</p>
        </div>
      </div>
  
    </div>

   
    <a class="left carousel-control" href="#myCarousel" role="button" data-slide="prev">
      <span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
      <span class="sr-only">Previous</span>
    </a>
    <a class="right carousel-control" href="#myCarousel" role="button" data-slide="next">
      <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
      <span class="sr-only">Next</span>
    </a>
  </div>
</div>
<div class="container-fluid bg-3 text-center">
  <h3 class="margin">Sports Information</h3><br>
  <div class="row">
    <div class="col-sm-4">
      <p>Cricket is a bat-and-ball game played between two teams of eleven players on a cricket field</p>
      <img src="cricket-2.jpg" class="img-responsive margin img-circle" style="width:100%" alt="Image">
    </div>
    <div class="col-sm-4">
      <p>Badminton is a racquet sport played using racquets to hit a shuttlecock across a net</p>
      <img src="images.jpg" class="img-responsive margin img-circle" style="width:100%" alt="Image">
    </div>
	<div class="col-sm-4">
      <p>Baseball is a bat-and-ball game played between two teams of nine players each, who take turns batting and fielding.</p>
      <img src="download (1).jpg" class="img-responsive margin img-circle" style="width:100%" alt="Image">
    </div>
    <div class="col-sm-4">
      <p>Football is a family of team sports that involve, to varying degrees, kicking a ball with the foot to score a goal.</p>
      <img src="1.jpg" class="img-responsive margin img-circle" style="width:100%" alt="Image">
    </div>
  </div>
</div>
<footer class="container-fluid text-center">
 <div class="container-fluid">
  <p>@sports <a href="http://www.espn.com">scores</a></p>
</div>
</footer>
</body>
</html>

