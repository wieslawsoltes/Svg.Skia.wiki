https://github.com/pierre3/PlantUmlClassDiagramGenerator

```
dotnet tool install --global PlantUmlClassDiagramGenerator --version 1.2.0
```

```
puml-gen ./externals/SVG/Source ./puml/SVG -dir -excludePaths bin,obj,Properties -createAssociation -allInOne
puml-gen ./src/Svg.Skia ./puml/Svg.Skia -dir -excludePaths bin,obj,Properties -createAssociation -allInOne
puml-gen ./src/SvgXml.Css ./puml/SvgXml.Css -dir -excludePaths bin,obj,Properties -createAssociation -allInOne
puml-gen ./src/SvgXml.Svg ./puml/SvgXml.Svg -dir -excludePaths bin,obj,Properties -createAssociation -allInOne
puml-gen ./src/SvgXml.Xml ./puml/SvgXml.Xml -dir -excludePaths bin,obj,Properties -createAssociation -allInOne
```
