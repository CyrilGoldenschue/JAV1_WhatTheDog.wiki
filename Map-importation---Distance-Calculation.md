# Description

Author : Mathieu RABOT

Description : Project explanation

Date : 21.06.2022

# Library choice

In this wiki page, I will explain the different thoughts / choices I had for this project.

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

GeoPoint is using latitude and longitude coordinate that can allow me to place my markers anywhere.




# Sources

https://github.com/osmdroid/osmdroid

https://osmdroid.github.io/osmdroid/Markers,-Lines-and-Polygons.html

https://osmdroid.github.io/osmdroid/javadocAll/org/osmdroid/views/overlay/Overlay.html

https://osmdroid.github.io/osmdroid/javadocs/osmdroid-android/release/index.html?org/osmdroid/util/GeoPoint.html

https://osmdroid.github.io/osmdroid/javadocs/osmdroid-android/debug/index.html?org/osmdroid/views/overlay/Marker.html

https://www.javatpoint.com/kotlin-tutorial



