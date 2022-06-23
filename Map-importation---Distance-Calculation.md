# Description

Author : Mathieu RABOT

Description : Thoughts / choices made for this project.

Date : 21.06.2022

# Library choice

First of all, I had a bit of issue by choosing the library to use for the map, I started to use Google Maps for some weeks, taking information about it, start implementing it and then realize that need a google cloud account with a credit card. And I don't have a credit card.

So finally, I heard about the Osmdroid library which is an [Open Street Map](https://www.openstreetmap.org/) android implementation and this is the library I use in the entire project.

The reasons for my choice is simple :

* Osmdroid is open source, I can check the source code to help me
* There is a sample application for a lot of possible functionality that is available in the PlayStore.
* Osmdroid was already use in Java, if I need to search for something, I can just translate from Java to Kotlin.

# Map Importation

I didn't had any problem for importing the map, it just need to add the **MapView** to the xml file.

```
<org.osmdroid.views.MapView
     android:id="@+id/map"
     tilesource="Mapnik"
</org.osmdroid.views.MapView>
```

I spent all my time in examples / samples of osmdroid or in the javadoc that I put in the sources in the last section.

When I got my map, I thought about the way to add some markers to it with a specific coordinate, so I looked the Osmdroid documentation with examples and I found the GeoPoint and Marker class.

# Add Map component
GeoPoint is using latitude and longitude coordinate that can allow me to place my markers anywhere.

Then I've created a TextView (android widget) to see if my coordinate were the good ones, I also add scroll event and zoom event to change the text dynamically. Furthermore, it allows me to understand more about the event handling with components from the view.

In the end, I removed these events to replace them by a OnPress event that will take place in one of the class I created.

I have created 3 classes that manage the different component of the map like the MarkerManager, PolyLineManager and the DistanceManager.

It allows me to manage a component in their own class to group all functions and make the code more structured.

My OnPress event is situated in the MarkerCreator class, that call methods, functions and variables.

# Text component

Finally, I added a text area that contain the distance and price of the path.

The path is calculated in the distance manager that takes two points and get the distance between them, it also contains the price per kilometers variable.

The price per kilometers is set as a constant but for future improvements, it's going to be set to a normal variable that we can update with a form.

And then a function that verify the distance between these two points and the value from meters to kilometers.

# Future improvements

The project can evolute in many ways like :

* Improving the polyline manager to put the markers on the front and not behind the line.
* Round the value of the price depends on the currency (Currently we receive a price possibly not possible in CHF).
* As said before, a form can be created to change the price per kilometers value to decrease or increase the price.
* Allow the owner to change his default position on the map or to follow him by his GPS.

# Conclusion

It has been a great project for me, even if I had a hard time to find a map to use (That is not Google Maps), that contains possible features which make the project's development easier and not makes me recreate the wheel.

# Sources

https://github.com/osmdroid/osmdroid

https://osmdroid.github.io/osmdroid/Markers,-Lines-and-Polygons.html

https://osmdroid.github.io/osmdroid/javadocAll/org/osmdroid/views/overlay/Overlay.html

https://osmdroid.github.io/osmdroid/javadocs/osmdroid-android/release/index.html?org/osmdroid/util/GeoPoint.html

https://osmdroid.github.io/osmdroid/javadocs/osmdroid-android/debug/index.html?org/osmdroid/views/overlay/Marker.html

https://www.javatpoint.com/kotlin-tutorial



