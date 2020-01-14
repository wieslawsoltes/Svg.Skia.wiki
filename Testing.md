```
cd ./src/Svg.Skia.Converter

dotnet run -c Release  -f netcoreapp3.0 -- -d ~/demos/svg -o ~/demos/svg-png

dotnet run -c Release  -f netcoreapp3.0 -- -d ~/demos/test/svg -o ~/demos/test-png

dotnet run -c Release  -f netcoreapp3.0 -- -d ../../externals/SVG/Tests/W3CTestSuite/svg/ -o ~/demos/W3CTestSuite-png

dotnet run -c Release  -f netcoreapp3.0 -- -d ~/demos/technical -o ~/demos/technical-png

dotnet run -c Release  -f netcoreapp3.0 -- -d ~/demos/resvg-test-suite -o ~/demos/resvg-test-suite-png

dotnet run -c Release  -f netcoreapp3.0 -- -d ~/projects/resvg-test-suite/svg -o ./resvg-test-suite-png
```
