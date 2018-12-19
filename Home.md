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

    > QUEUE:
      > 0.1940: [150|074|055, 009|055|016, 182|182|182, 009|026|016]
      > 0.1946: [150|074|040, 150|182|016, 182|182|182, 009|026|016]
      > 0.1946: [150|074|040, 150|122|016, 182|182|182, 009|026|016]
      > 0.1957: [150|074|040, 096|096|016, 182|182|182, 009|026|016]
      > 0.1970: [150|074|040, 009|055|016, 182|182|182, 009|026|016]
      Mutation source: [150|074|040, 150|122|016, 182|182|182, 009|026|016]
      returning least frequent on pos: 1, freq.: 21834, tresh: 38025
      returning most frequent on pos: 3, freq.: 1145910, tresh: 0
     Mutating 3 -> 1: (9, 26, 16)  ->  (40, 16, 16)
      0 150|074|040   :  534575   117.15%
      1 040|016|016   :  113219   24.81%
      2 182|182|182   :  290470   63.66%
      3 009|026|016   : 1245893   273.04%
     [ 53] Actual error: 0.181% (best: 0.194, last change:  1 ago, queue pos: 2)
     @ exporting Secovce_2016_003_4.png : 0/585
     @ exporting Secovce_2016_003_4.png : 200/585
     @ exporting Secovce_2016_003_4.png : 400/585
      > QUEUE:
      > 0.1815: [150|074|040, 040|016|016, 182|182|182, 009|026|016]
      > 0.1940: [150|074|055, 009|055|016, 182|182|182, 009|026|016]
      > 0.1946: [150|074|040, 150|182|016, 182|182|182, 009|026|016]
      > 0.1946: [150|074|040, 150|122|016, 182|182|182, 009|026|016]
      > 0.1957: [150|074|040, 096|096|016, 182|182|182, 009|026|016]
      Mutation source: [150|074|040, 150|122|016, 182|182|182, 009|026|016]

