# Deviant Noise

You have already seen the very popular interpolated noise generation methods, Value Noise and Perlin Noise. Below is a image of the traditional value noise.

![](https://i.imgur.com/iQqkkt3.png)

It is more common to see this in the fBm format, but I am using just one layer so the differences can be compared easier. The problem I had with this noise is that all of the values appear on an obvious grid, which is especially annoying on lower octaves.

I decided to try and fix this problem by distorting the center points of each value. I thought about calling it distorted noise, but that would easily get confused with other methods so I decided to call it Deviant Noise instead. This is the result:

