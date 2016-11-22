<!DOCTYPE html>
  <html>
    <head>
      <!--Import Google Icon Font-->
      <link href="http://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
      <!--Import materialize.css-->
      <link type="text/css" rel="stylesheet" href="css/materialize.min.css"  media="screen,projection"/>

      <!--Let browser know website is optimized for mobile-->
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
	  <script>
	 var list = [
	  {"iL":"https://www.cia.gov/library/publications/the-world-factbook/graphics/flags/large/ca-lgflag.gif",
		"tL":"Canada",
		"pL":"加拿大<br>上海",
		"hL":"https://www.google.com.tw/maps/place/%E5%8A%A0%E6%8B%BF%E5%A4%A7/@50.875352,-130.1476393,3z/data=!3m1!4b1!4m5!3m4!1s0x4b0d03d337cc6ad9:0x9968b72aa2438fa5!8m2!3d56.130366!4d-106.346771"},
	  {"iL":"https://www.cia.gov/library/publications/the-world-factbook/graphics/flags/large/ca-lgflag.gif",
		"tL":"Japan",
		"pL":"日本<br>矽谷",
		"hL":"https://www.google.com.tw/maps/place/%E6%97%A5%E6%9C%AC/@34.4712018,125.3698177,5z/data=!3m1!4b1!4m5!3m4!1s0x34674e0fd77f192f:0xf54275d47c665244!8m2!3d36.204824!4d138.252924"},
	  {"iL":"http://www.mofa.gov.tw/Upload/Sites/FlagUrlLink/32012246-cb8b-424b-8ba5-4a35445105f3.gif",
		"tL":"Japan",
		"pL":"大板<br>東京",
		"hL":"https://goo.gl/maps/vFybW94mxDS2"},
	  {"iL":"http://pic.pimg.tw/taiwanroc/49a24216d7ac5.png",
		  "tL":"Taiwan",
		  "pL":"台北<br>高雄",
		  "hL":"https://goo.gl/maps/4DARp3vbcMz"},
	  ];
	  var str='';
	  function f(){
		for(i = 0;i<list.length;i++){
			str += 	'<li class="collection-item avatar"><img src="'+list[i].iL+ '"alt="" class="circle">\
				<span class="title">'+list[i].tL+'</span>'+'<p>'+list[i].pL+'</p>\
				  <a href="'+list[i].hL+'" class="secondary-content"><i class="material-icons">grade</i></a></li>';
		}
	  document.getElementById("aaa").innerHTML = str;
	  }
	  
	  
	  </script>
	  
    </head>

    <body onload="f()">
      <!--Import jQuery before materialize.js-->
      <script type="text/javascript" src="https://code.jquery.com/jquery-2.1.1.min.js"></script>
      <script type="text/javascript" src="js/materialize.min.js"></script>
    <ul class="collection" id = "aaa">
	</ul>
	</body>
  </html>