# Do we need the network beyond RPN?
https://tryolabs.com/blog/2018/01/18/faster-r-cnn-down-the-rabbit-hole-of-modern-object-detection/ seems to indicate that in what they call _standalone application_, when there is simply a single class, you don't need anything beyond the Region Proposal Network which can classify things “foreground” = “single class” and “background” = “not single class”.
That might impact the architectures that we get, but perhaps an important question?

# Training
Do we need to train our own base network? The things we are looking for (faces in artwork) are not likely learned in existing base networks. Is it important therefore to do a custom job? I _think_ that at the moment, we've just trained the latter parts of the network, but I could be wrong. It seems as though easy-faster-rcnn.pytorch (https://github.com/potterhsu/easy-faster-rcnn.pytorch) assumes that you use resnet and one of a few datasets as the base network and dataset...