# SShowNN
### Welcome to the SShowNN wiki.
When run SShownn allows you to click in its window, the coordinates are then set as inputs to the Neural Network of your choice, with the x and y coordinates being the input to the network and left click (1) and right click (0) being the wanted output. Then press toggle pause (space bar) and the network will train itself to learn that the two node input(x,y) should equal the one node output (1 or 0) and you can watch this happen.
### When it's Run
Things to look out for, deep networks (networks with more hidden layers) tend to take longer to reach the scale of the problem, also networks take a while to start the curve and will try several gradients before attempting to bend.
I have found that adding the minimum input data to the network at the start and then add in the special cases - usually the ones that make the result bend - later, speeds the learning process.