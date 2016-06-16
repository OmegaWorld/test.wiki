
<div id="mapcontent" style="width:100%;height:100%">11</div>
<script>
alert(1);
window.handle = function () {

	var myCenter = new google.maps.LatLng(39.9, 116.3);
	var mapProp = {
	  	center: myCenter,
	  	zoom: 18,
	  	mapTypeId: google.maps.MapTypeId.ROADMAP
	};

	var map = new google.maps.Map(document.getElementById("mapcontent"),mapProp);

	var marker = new google.maps.Marker({
	  	position: myCenter,
	  	title:'Click to zoom'
	});
	marker.setMap(map);
}
</script>
<script src="http://ditu.google.cn/maps/api/js?key=AIzaSyC50RC3Vx0GT7vW8G8lLUxwqCbiOEawJR0&callback=handle"></script>
