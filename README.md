# Artemis II | Visualizing a lunar flyby

How does Orion’s speed relative to Earth change as it travels out to the Moon and returns? I used Python to trace the spacecraft and Moon together and compare geocentric speed with distance from Earth.

![Animated Earth-centered paths of Artemis II and the Moon](figures/art_animation.gif)

[Download the animation (MP4)](figures/art_animation.mp4) · [Read the Python source](src/artimis_ii.py)

## From ephemerides to a trajectory

I queried [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/) for Artemis II (`-1024`) and the Moon (`301`) from Earth’s center (`@399`), using 15-minute intervals from April 2 to April 10, 2026. Horizons supplies the trajectories. My code transforms the coordinates, calculates distances and speeds, and renders the results.

1. **Animation.** Convert right ascension, declination, and range to Cartesian coordinates and draw both paths in astronomical units.
2. **Speed and distance.** Take the magnitudes of the geocentric velocity and position vectors and convert them to km/s and km.
3. **Lunar encounter.** Subtract the Moon’s position vector from Orion’s at each common epoch. The smallest sampled separation estimates closest approach to the Moon’s center. The 15-minute spacing limits timing precision.

## Reading the speed plot

![Geocentric speed versus distance from Earth, colored by elapsed days](figures/velocity_position.png)

Follow the color scale to distinguish the outbound and return legs. Points at similar distances can represent different times in the flight. The shaded band is an illustrative range of Earth distances. Identifying a lunar Hill-sphere crossing requires the spacecraft’s distance from the Moon.

## Reproduction notes

The [source](src/artimis_ii.py) is a Google Colab export. It uses NumPy, Matplotlib, Astroquery, Astropy, and imageio-ffmpeg, with live Horizons queries. The inline package installation and Colab display calls require a notebook environment. Animation export is commented out.

The opening gravity and escape-speed exercises are separate from the Horizons trajectory. Their quantities and unit conversions need correction before quantitative reuse.
