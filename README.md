# falling-snow.js
## by Mewinator

# To setup falling-snow.js, please follow the steps below.

## 1. Download the this repository
You can either do ``` git clone https://github.com/Mewinator/falling-snow.git ``` or you can click the ``` Code ``` button and click ``` Download zip ``` at the bottom of the popup.
## 2. Add the effect
Import the ``` falling-snow.js ``` file into your project and add in your html,  ``` <script src="PATH/TO/FILE" ></script> ```
## 3. Add the css
In your css file or  ``` <style> ``` tag, put the following styling.

 ```
 canvas#snow {
   position:fixed;
   inset:0;
   width:100%;
   height:100%;
   pointer-events:none;
   z-index:0;
   display:block;
 }
 ```
##4. Lastly, add your  ``` <canvas> ``` element for the snow effect
You should paste the following code somewhere around the top of your document.
``` 
<canvas id="snow"
  cnt-dnsty="0.000016"
  minsz="1.5"
  maxsz="5.5"
  fallspd="30"
  wind="8"
  sway="0.8"
  opcty-min="0.35"
  opcty-max="0.95">
</canvas>
```


# The current config in your canvas element is the default but here's the scope

``` 
cnt-dnsty ---- countDensity: 0.000016,  // flakes per px (tweak for more/less)
minsz ---- minSize: 1.5,
maxsz ---- maxSize: 5.5,
fallspd ---- fallSpeed: 30,             // base vertical speed px/sec per size multiplier
wind ---- wind: 8,                      // global horizontal wind px/sec
sway ---- sway: 0.8,                    // how much they sway side to side
opcty-min ---- opacityMin: 0.35,
opcty-max ---- opacityMax: 0.95
```
