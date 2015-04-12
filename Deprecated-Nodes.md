##Nodes deprecated in Clockwork for Dynamo 0.7.x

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
- **Get Faces From Solid**: Use built-in node ```Geometry.Explode``` instead
- **Get Family From Family Type**: Use built-in node ```FamilySymbol.Family``` instead
- **Get Family Symbols From Family**: Use built-in node ```Family.Symbols``` instead
- **Get Family Type**: Use built-in node ```FamilyInstance.Symbol``` instead
- **Get Highest And Lowest From List**: Use built-in nodes ```List.MaximumItem``` & ```List.MinimumItem``` instead
- **If Empty Replace With New Value**: ```<Empty>``` items do not appear anymore in 0.7.x
- **If X Equal**, **If X Greater Than**, **If X Greater Than Or Equal**, **If X Less Than** & **If X Less Than Or Equal**: Use Formula node (```if(condition,val_if_true,val_if_false)```) or code block (```condition ? val_if_true : val_if_false```) instead
- **Is Empty**: ```<Empty>``` items do not appear anymore in 0.7.x
- **LibG Vector Components**: Use built-in nodes ```Vector.X```, ```Vector.Y``` & ```Vector.Z``` instead
- **Mesh From Face**: This was a Revit-specific method. Meshes now use ASM geometry so this node no longer serves a purpose
- **Plane By Reference Or Sketch Plane**: Use built-in nodes ```ReferencePlane.Plane``` & ```SketchPlane.Plane``` instead
- **Triangles From Mesh**: This node was replaced by ```Mesh.FaceVertices```
- **UV Or XYZ Is In List**: Use built-in node ```List.ContainsItem``` instead
- **XYZs Almost Equal**: Use built-in node ```Geometry.IsAlmostEqualTo``` instead
- **XYZs From MeshTriangle**: This node was replaced by ```Mesh.FaceVertices```