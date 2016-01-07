Once you have a BufferedImage and want to scale it using DCCI, you only have to call `Dcci.scale()`.

```java
bufferedImage = Dcci.scale(bufferedImage);
```

> No guarantees are made about anything other than the dimensions of the returned image.

The return value is the original image scaled to twice its original dimensions minus one using [Directional Cubic Convolution Interpolation](https://en.wikipedia.org/wiki/Directional_Cubic_Convolution_Interpolation).