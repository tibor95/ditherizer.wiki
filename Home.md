Welcome to the ditherizer wiki!

This is my implementation of **Floyd–Steinberg dithering**. What might be special about this is that usually we see this dithering applied in black and white. This is fine, but not a challenge. The challenge is if you want to **reduce number of colors** of "real-world" images to very low count, like 5 or less. So while the dithering algorithm is more-less given, the picking of colors is a real challenge. And this script implements my try and fail algorithm, or perhaps we can say very primitive genetic algorithm trying to find best colors to represent the original image with as small errors as possible.

**Some examples:**

This is image with three colors (the side strips reveals the original image):

[[images/cact2_3_009.png|cactus with 3 colors]]

Following image could be also nicely reduced to three colors

[[images/winter_3_032.png|Winter scene]]

Example with 4 colors:

[[images/sign_4_036.png|Summer scene]]

The scripts tries to mimic genetic algorithm, but not working in thread, but instead keeping the pool of best colorsets (= combination of n RGB colors) and picking random colorset and mutating it. There is obviously problem with "local optimum" and this is the attempt to mitigage it. 

**The console output looks like:**

         * iteration  41
      1/1 Mutating 1: 062|038|028  ->  077|077|014
      1/2 Mutating 2: 152|130|062  ->  175|255|111
      2/2 Mutating 0: 175|226|226  ->  152|111|152
      1/2 Mutating 0: 200|226|226  ->  200|255|226
      2/2 Mutating 1: 014|028|028  ->  014|004|028
      TH:0 Actual error: 0.159% (best: 0.1381, last change:  1 ago, queue pos: 2)
      TH:1 Actual error: 0.2219% (best: 0.1381, last change:  1 ago, queue pos: 2)
      TH:2 Actual error: 0.16% (best: 0.1381, last change:  1 ago, queue pos: 1)
      > QUEUE:
      > 0.1381: [200|226|226, 014|028|028, 152|130|062, 077|093|028]
      > 0.1446: [200|226|226, 014|028|028, 152|130|062, 062|093|028]
      > 0.1447: [175|226|226, 062|038|028, 152|130|062, 062|093|028]
      > 0.1459: [200|226|226, 014|038|028, 152|130|062, 062|093|028]
      > 0.1463: [200|226|226, 062|038|028, 152|130|062, 062|093|028]
     * iteration  42

**Evolution progress**

You can see how algorithm is struggling to get best result with switch '-s'. New folder will be created with images from iteration steps when progress was made. Here is example of such evolution:

[[images/gradient_evolution.png|gradient made of 4 colors]]
