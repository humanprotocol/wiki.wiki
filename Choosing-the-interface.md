# Choosing the interface

Each interface offers different formats and standards for data labelling.

## hCaptcha

**hCaptcha** serves an image to a worker, with a request to label a specified value in that image.

This could be ‘click all the images with a car’, or ‘click all the cars within this image.’

It could also ask a labeller to discern scans of handwriting.

In this example, the labeller may only see a few characters to discern, because hCaptcha utilizes factored cognition.

A user can feed an entire page to hCaptcha, which will break it down into its fragments, before aggregating the answers returned to the job launcher.

## CVAT

**CVAT** offers a more sophisticated labelling toolkit. 

Not only can labellers use bounding boxes, or free hand, to outline a specified value in an image, the work can be semi-automated.

CVAT uses deep learning to facilitate automatic segmentation; for example, a labeller could click five rough points around the outline of a human, and the deep learning technology will draw the rest of the outline.

This allows for higher labelling speed on more complex jobs. 

Read more about our relationship with CVAT at our Medium, [here](https://medium.com/human-protocol/cvat-and-seamless-integration-faba09d6cd19)here.

## Inception

**Inception** is a generic text annotation API.

It allows users a sophisticated way of annotating (often larger) pieces of text in order to discern named entities and relationships within syntax. For example, in a simple medical document, a worker can label the ‘date’, the ‘name’, the ‘organization’, and ‘nationality’.

Of course, there could be two uses of the word ‘American’ here; one for the nationality, another if it is an American organization.

Inception relies on human intelligence to distinguish between closeups and runs ML algorithms fed by the answers it receives to improve the speed and functionality of the labelling process.
