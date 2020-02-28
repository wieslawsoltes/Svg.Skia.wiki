### Loading custom typeface

```C#
var typefaceProvider = new CustomTypefaceProvider("font.ttf");
SvgTextExtensions.s_typefaceProviders.Insert(0, typefaceProvider);
```

```C#
var typefaceProvider = new CustomTypefaceProvider(stream);
SvgTextExtensions.s_typefaceProviders.Insert(0, typefaceProvider);
```

https://github.com/wieslawsoltes/Svg.Skia/blob/master/src/Svg.Skia/SvgTextExtensions.cs
https://github.com/wieslawsoltes/Svg.Skia/tree/master/src/Svg.Skia/Text
