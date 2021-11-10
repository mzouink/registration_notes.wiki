Goal : https://github.com/janelia-cosem/cosem-lm-em-registration
# Steps: 
# Installation: 
Need to install:
template_building : https://github.com/saalfeldlab/template-building
Elastix
## Preprocessing: The goal here is to get two images ready for transformation
In order to be able to run registration both images needs to have sufficient common area. Or you will get an exception from elastix saying buffer 

When I stated elastix with both image I got a buffer bug, it is because there is not a lot of overlap
so we need to rotate, invert access, flip and mask of the image
we do this with imageJ or transformImage (explain how)
## Processing with elastix


Jacobian Matrix 
transformix -jac all
get how image is chtranked 
we do it after elastic, and it is one way to see if the result is good.
