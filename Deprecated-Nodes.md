##Nodes not migrated to Clockwork for Dynamo 0.7.x
The following nodes were not migrated to the 0.7.x version of the package (and the respective reason):
- **Accumulate List**: Use ```LunchBox Mass Addition``` in package ```LunchBox``` instead
- **Angle Between Vectors**: Use ```LunchBox Vector Angle``` in package ```LunchBox``` instead
- **Combine Two Nested Lists**: Use built-in node ```List.Combine``` instead
- **Count True And False**: Use built-in nodes ```CountTrue``` & ```CountFalse``` instead
- **Curve Array**: Curve arrays now need to be created inside the python nodes that will use them, so a separate node is useless
- **Filter Structural Foundations By Kind**: This node was split up into several nodes: 
    - StructuralFoundation.Kind
    - StructuralFoundation.KindIsIsolated
    - StructuralFoundation.KindIsSlab
    - StructuralFoundation.KindIsWallFooting
- **Get Family From Family Type**: Use built-in node ```FamilySymbol.Family``` instead
- **Get Family Symbols From Family**: Use built-in node ```Family.Symbols``` instead
- **If Empty Replace With New Value**: ```<Empty>``` items do not appear anymore in 0.7.x
- **UV Or XYZ Is In List**: Use built-in node ```List.ContainsItem``` instead
- **XYZs Almost Equal**: Use built-in node ```Geometry.IsAlmostEqualTo``` instead