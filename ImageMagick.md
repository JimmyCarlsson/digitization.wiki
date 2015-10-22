# Intro
This page contains various imagemagick scripts which can be used in digitization processes.

# Rasterized documents
Rasterized documents may need a blur effect to reduce moiree effects. In addition it will probably need an unsharp mask to make the text readable once again. The following seems to work decently>

 `convert 0001.tif -level 10%,93% -gaussian-blur 1.0 -unsharp 1.0x1.5+5.0+0 blur3.tif`
## Before
![Before im command](https://raw.githubusercontent.com/JimmyCarlsson/digitization/master/im-tests/rasterized/before.jpg)
## After
![After im command](https://raw.githubusercontent.com/JimmyCarlsson/digitization/master/im-tests/rasterized/after.jpg)

## Other options
If less amount (amount of sharpening) is needed, the following also seems to work decently well:
 `mogrify -path /home/xcarji/tests/jpg2 -format jpg -resample 200 -level 10%,93% -gaussian-blur 1 -unsharp 1.0x1.5+2.0+0 -quality 90 jpg_original/*.jpg`

## Before
![Before im command](https://raw.githubusercontent.com/JimmyCarlsson/digitization/master/im-tests/rasterized/before2.jpg)
## After
![After im command](https://raw.githubusercontent.com/JimmyCarlsson/digitization/master/im-tests/rasterized/after2.jpg)

# Check if an image is greyscale or color

```
    convert image.tif -colorspace HSL -channel g -separate +channel -format "%[fx:mean]" info:
```