### Loading custom typeface using CustomTypefaceProvider

```C#
var typefaceProvider = new CustomTypefaceProvider("font.ttf");
SvgTextExtensions.s_typefaceProviders.Insert(0, typefaceProvider);
```

```C#
var typefaceProvider = new CustomTypefaceProvider(stream);
SvgTextExtensions.s_typefaceProviders.Insert(0, typefaceProvider);
```

### Loading custom typeface using FontManagerTypefacerovider

```C#
foreach (var typefaceProvider in SvgTextExtensions.s_typefaceProviders)
{
    if (typefaceProvider is FontManagerTypefacerovider fontManagerTypefacerovider)
    {
        fontManagerTypefacerovider.CreateTypeface("font.ttf");
        break;
    }
}
```

```C#
foreach (var typefaceProvider in SvgTextExtensions.s_typefaceProviders)
{
    if (typefaceProvider is FontManagerTypefacerovider fontManagerTypefacerovider)
    {
        fontManagerTypefacerovider..CreateTypeface(stream);
        break;
    }
}
```

### Code

https://github.com/wieslawsoltes/Svg.Skia/blob/master/src/Svg.Skia/SvgTextExtensions.cs
https://github.com/wieslawsoltes/Svg.Skia/tree/master/src/Svg.Skia/Text
