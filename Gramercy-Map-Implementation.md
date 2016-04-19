### Structure
Current setup includes the following items:

1. The HTML page where the map resides
2. A geoJSON file with property locations and fields for callouts: gramercy.geojson
3. A CSS file which overrides the default Mapbox styling of map elements (ie popups): mapboxoverride.css
4. Images for callouts. Currently just set to sampleimage.jpg but ultimately you'll want a directory of images and a variable in the geoJSON associating the property to its thumbnail

### API Key and Cartifact Map Style:
API access token is:

    pk.eyJ1IjoiY2FydGlmYWN0IiwiYSI6IjliMDg0NzQ1ODZiMTM0YTAzODQ5Y2ZhNzVlMGEyOTI5In0.ZGKQW8lwsLIAClTVM2jMJQ

Cartifact Map Style is:

    mapbox://styles/cartifact/cimztfced001mafm22cuws2w2

### Setting up the map:
Include the following in the head of your document to hook up the Mapbox GL JS API:

    <script src='https://api.tiles.mapbox.com/mapbox-gl-js/v0.17.0/mapbox-gl.js'></script>
    <link href='https://api.tiles.mapbox.com/mapbox-gl-js/v0.17.0/mapbox-gl.css' rel='stylesheet' />

As well as the CSS for styling the map elements (popups, attribution, etc):

    <link href='../mapboxoverride.css' rel='stylesheet' />

In the body add the div for the map wherever it needs to appear:

    <div id='map'></div>

We need to open a script tag and call the Cartifact API access token as follows:

    <script>
    mapboxgl.accessToken = 'pk.eyJ1IjoiY2FydGlmYWN0IiwiYSI6IjliMDg0NzQ1ODZiMTM0YTAzODQ5Y2ZhNzVlMGEyOTI5In0.ZGKQW8lwsLIAClTVM2jMJQ';

Then this code loads the map that we want and sets the coordinates and zoom of the desired view. The "style" is the Cartifact map:

    var map = new mapboxgl.Map({
    container: 'map',
    style: 'mapbox://styles/cartifact/cimztfced001mafm22cuws2w2',
    center: [-95.431546, 39.975465],
    zoom: 4
    });

Now that we have the base map we need to pull in the data for the property locations and popups. Right now we're calling in a static geoJSON file in our site directory which contains the property locations and associated information. Later this may be handled differently to call in the dynamically updated client data:

    map.on('style.load', function () {
    map.addSource("markers", {
        "type": "geojson",
        "data": '../gramercy.geojson'
    });

Once we've called the data above now we need to add it to the map. The "id" and "source" references the data above, and "layout" explains how it will be styled. The "icon-image" (the marker dots) is an SVG sprite which is contained within the Cartifact map style itself, and we are calling it in by name: "cullinane-gct":

    map.addLayer({
        "id": "markers",
        "type": "symbol",
        "source": "markers",
        "layout": {
            "icon-image": "cullinane-gct",
            "icon-size": 0.7,
            "icon-allow-overlap": true
        }
    });

With the markers added, now we need to ready the popups so that they appear on mouse hover (could change to be on click):

    // popups ready but turned off
    var popup = new mapboxgl.Popup({
    closeButton: false,
    closeOnClick: false
    });

    map.on('mousemove', function(e) {
    var features = map.queryRenderedFeatures(e.point, { layers: ['markers'] });
    // cursor style changed during hover
    map.getCanvas().style.cursor = (features.length) ? 'pointer' : '';

    if (!features.length) {
        popup.remove();
        return;
    }

    var feature = features[0];

The following code is now setting the HTML layout and variables which will show up inside the popups. Each of the variables is being pulled from the geoJSON fields ("property" is the property name; "city", "type", etc). Currently we have a static link to a sample image for the thumbnail, but we'll ultimately want the geoJSON to contain an image field which references a directory of thumbnails for the respective properties, so that we can set the image as a variable as well:

    popup.setLngLat(feature.geometry.coordinates)
        .setHTML('<div class="marker-title">' + feature.properties.property + '</div>' + '<div class="marker-subtitle">' + feature.properties.city + '</div>' + '<img src="../sampleimage.jpg" style="padding-top:10px; padding-bottom:10px;" onerror="this.style.display=\'none\';"></img>' + '<div>' + 'Asset Type: ' + feature.properties.type + '<br>' + 'Rentable Square Footage: ' + feature.properties.sf + '</div>')
        .addTo(map);
    });

Finally we can add zoom and rotation controls (perhaps a search bar or other control as well) and close up the script:

    map.addControl(new mapboxgl.Navigation());
    </script>