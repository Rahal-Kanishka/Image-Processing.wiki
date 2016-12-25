Welcome to the Image-Processing wiki!

This project created using OpenCV 1.3 in Visual Studio 2015 .According to its main method you can see that the argument of image name should be give as a parameter when you going to run this program.

As I did you can set it easily by following simple steps as I did.See the below example

******Select Project properties(alt+enter)>>Configuration Properties>>Debugging>>Command Arguments******


As you can see I set the values of a,b,c,d & l according to the given image.SO I set the values according to the order which I shown below

`Mat equalized = HistrogramEqualisation(12,97,20,180,255,Grayimg);`

**The output result**
![Equalization Output](http://i.imgur.com/4Jul8GB.png)
