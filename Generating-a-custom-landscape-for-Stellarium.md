
I did this on iOS, and OSX using two paid tools - but I presume the details are similar on Windows / Android.


## Software used:

[Observer Pro](https://observer.pro/) is a paid app for iOS for astronomy planning. One of the features it has, is the ability to create horizon measurements, and export them to a .hrz file - which contains values measuring az/alt in a text format

[Affinity Photo](https://affinity.serif.com/en-us/photo/) is a paid image editing app that I use for astrophotography...it also happens to have panorama stitching capabilities.

### Alternative software

While I don't cover the details here, the following tools may be good to investigate as free alternatives to the above
[Gyrocam](https://rkinnett.github.io/gyrocam/?magdec=0) and
[Gimp](https://www.gimp.org/) with a [panorama plugin](https://stitchpanorama.sourceforge.net/)


## Prepping the filesystem

On OSX, Stellarium stores files in `~/Library/Application Support/Stellarium/`

The `landscapes` folder must be created, along with the two folders we will use for a polygon based landscape, and a panoramic image based landscape:

```
mkdir -p "~/Library/Application Support/Stellarium/landscapes/polygon"
mkdir -p "~/Library/Application Support/Stellarium/landscapes/panoramic"
```

## Generating a polygon based horizon file

Using Observer Pro, generate a "site" - with a defined horizon. Export this file from iOS, to your computer. We will name this file horizon.hrz

Copy this file to "~/Library/Application Support/Stellarium/landscapes/polygon"

Create a text file in that same directory, named `landscape.ini`:

Note that text following `;` are comments
```
[landscape]
name = your_polygon_name
author = You
description = anything is fine here
type = polygonal
polygonal_horizon_list = horizon.hrz
; in case the measured line was grid-relative only (meridian convergence issue) or had other problems, allow a corrective rotation also here.
; Unfortunately, a horizon with edges at exactly 0 or 180 degrees azimuth causes bad effects. Adding a minimal offset avoids this without causing much trouble.
; Because we can mix photo and polygon in the other classes, use a different name for the polygon rotation:
polygonal_angle_rotatez=0.00001

; Fill color for this landscape. It gets darkened at night
ground_color = .15,.45,.45
; Color for the line. It will not be drawn if this is not defined. This color will not be dimmed at night.
horizon_line_color =  .25,.15,.15
; specify a minimum brightness value 0..1 to have the ground always visible.
minimal_brightness = 0.15

[location]
light_pollution = 7
atmospheric_extinction_coefficient = 0.29
atmospheric_temperature = 10
; The next line with value -1 translates to "compute from altitude and standard atmosphere model"
atmospheric_pressure = -1
planet = Earth
latitude = 42.5
longitude = -71.58
altitude = 122
```