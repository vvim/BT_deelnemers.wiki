# Put all latitudes and longitudes in database

See [routetool project](https://github.com/vvim/routetool/) and the `lat-lng-b` [branch](https://github.com/vvim/routetool/tree/lat-lng-b).

## TODO:

* in `Buurtijd_deelnemers::on_pushButton_showMaps_clicked()` :  IF lat/lng are valid? what if they are NULL? QPushButton should not been enabled


When you look up a `deelnemer` in Google Maps, a button will be added: "toon alle leden".

So from all member, LAT and LNG should be known. Not so important for non-members. But still, we could distinguish them with different colors (are add the information in the speech bubble when you click on a marker)

We should add this in our BT_-code as well:
* When we click "show all members", we should run the function `void Form::on_pushButton_latlng_clicked()` as in the lat-lng-b branch
* but only for members? `SELECT * FROM t_deelnemers WHERE (lat is NULL or lng is NULL) AND lid = true LIMIT 15;`



# tooltips for Markers

don't use `title`, see https://developers.google.com/maps/documentation/javascript/examples/infowindow-simple

(can several infowindows open at the same time?)