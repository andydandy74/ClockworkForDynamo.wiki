- [Clockwork for Dynamo 1.x](#clockwork-for-dynamo-1x)
- [Clockwork for Dynamo 0.9.x](#clockwork-for-dynamo-09x)
- [Clockwork for Dynamo 0.8.2](#clockwork-for-dynamo-082)
- [Clockwork for Dynamo 0.7.x](#clockwork-for-dynamo-07x)
- [Clockwork for Dynamo 0.6.3](#clockwork-for-dynamo-063)

# Clockwork for Dynamo 1.x

## 1.31.1 (not yet released)
### New nodes:
- RevitFile.BasicFileInfo
- Room.Finishes

### Changes:
- Document.ProjectParameters will now also retrieve parameter groups, parameter types, unit types and GUIDs (if the parameter is shared) of project parameters. It will also return the ParameterElement itself as well as booleans to indicate whether the parameter is visible or an instance parameter.
- Document.SynchronizeWithCentral now has an additional boolean toggle to control whether the node should be run or not.
- Element.Name+ will now return null if a name cannot be determined. It now also returns the localized name for a number of data types (BuiltInParameters, BuiltInParameterGroups, DisplayUnitTypes, ParameterTypes, UnitSymbolTypes & UnitTypes).
- Room.Boundaries will now only return room-bounding elements that correspond to one of the room-bounding curves in plan view (i.e. walls, columns & room separation lines). Use the new Room.Finishes node to retrieve top and bottom room-bounding elements (i.e. floor slabs & ceilings).
- Time.LapTime and Time.EvaluateLapTimes now use DateTime and TimeSpan data types instead of Double data type

### Bug fixes:
- All Intersecting Elements Of Category By BoundingBox now handles null value gracefully
- Clipboard.SendTo will no longer crash Dynamo (and Revit) when handed a null value
- System.Version will now also correctly report Windows versions past Windows 7
- Time.LapTime will now work correctly when sending large data sets through passthrough input

## 1.31.0
### New nodes:
- All Intersecting Elements Of Category By BoundingBox
- BoundingBox.Properties
- Category.Material
- Category.Type
- Date.CalendarWeek
- DesignOption.IsPrimary
- Document.ElementTypes
- Document.PerformanceAdviserRules
- Dynamo.Version
- Element.SetSubCategory
- Family.HasRoomCalculationPoint
- Family.HostingBehavior
- File.Size
- FillPatternElement.IsSolidFill
- Floor.ResetSlapShape
- Group.IsMirrored
- GroupType.Groups
- ImportInstance.IsLinked
- PlanView.Underlay (re-added from previous package version)
- RevitLinkType.Reload
- RevitLinkType.Unload
- Roof.ResetSlabShape
- Room.State
- ScopeIf+
- String.BinaryFromBooleans
- String.BinaryToBooleans
- String.ReplaceIllegalRevitCharacters
- System.CPUs
- System.Memory
- System.Version
- View.PermanentlyIsolateCategory
- View.TemporarilyIsolateCategory

### Changes:
- Deprecated some nodes (more info [here](Deprecated-Nodes-&-Packages#clockwork-for-dynamo-1x))
- Renamed and recategorized some nodes (see [node list](https://github.com/andydandy74/ClockworkForDynamo/raw/master/NodeList.xls) for details)
- Altered many nodes to make use of List@Level functionality
- Removed DesignScript from most nodes
- Checked Revit 2018 API compatibility
- Most Revit nodes that previously returned ```Empty List``` when no object was found will now return ```null```. I realize this may likely break existing workflows but it is in closer alignment with how Dynamo's OOTB Revit nodes behave and will also simplify filtering processes in nested lists.
- Most Revit Create nodes (i.e. nodes that create new elements in the model) now return null for elements that could not be created
- Most Revit Actions nodes (i.e. nodes that alter elements in the model) now return booleans to indicate success/failure
- Nodes that require a Revit phase as an input will now default to the last phase in the project if no phase input is provided
- The following nodes now also have linked model support:
    - All Elements of Family Type+
    - All Families of Category
    - All Family Types of Category
    - Document.Default3DView
    - Document.IsWorkshared
    - Document.Phases
    - Document.ProjectInfo
    - Document.ProjectParameters
    - Document.ProjectParametersByCategory
    - Document.ProjectPosition
    - Document.StartingView
    - Document.Views
    - Document.Worksets
    - Element.ByID
- Application.Version now also returns the full version number (e.g. 2018.1) in post-2017 Revit
- CurtainPanel.HostPanel will now return the original panel if no host panel is found
- CustomNode.Info now supports input and output descriptions as well as the altered Dynamo 1.3 node definition structure
- Document.AddLink now has an additional input for setting the path type (relative vs. absolute)
- Document.ProjectParameters and Document.ProjectParametersByCategory will now also report how parameter values are treated for grouped elements
- Element.Category+ now supports families and graphics styles as well
- Element.Geometry+ now returns inconvertible geometry objects as null and also returns the subcategories of geometry objects
- Element.Panels will now also report all panels hosted on curtain systems and glazed roofs (previously: curtain walls only)
- Floor.SlabShapeByPoints and Roof.SlabShapeByPoints no longer reset the slab shape. Use new Floor.ResetSlapShape and Roof.ResetSlapShape nodes instead.
- Grid.Plane now returns null for curved grid lines
- List.RandomElements now has an (optional) seed input
- Math.RandomIntegerList now has (optional) inputs for minimum number and seed
- Subcategory.ByName now works in project documents, too
- Changed WallType.Function to FamilyType.Function - not limited to wall types any more

### Bug fixes:
- BoundingBox.ByElements will now correctly return a bounding box for each sublist of elements
- Clipboard.SendTo will no longer crash Dynamo (and Revit) when handed an empty string
- Document.ProjectParameters will now ignore categories not supported by Dynamo
- List.AnyTrue and List.AnyFalse will now correctly report for empty lists or lists that contain other object types than booleans
- Wall.Orientation will now return vectors correctly again

## 1.0.3
### New nodes:
- Document.Default3DView
- Document.ProjectParameters
- Document.ProjectParametersByCategory
- Element.Category
- FamilyType.FamilyName
- Grid.Plane
- List.Chop+ (re-added to package due to a bug in OOTB node List.Chop)
- List.JoinByKeys
- ModelCurve.Type
- Schedule.KeyScheduleParameterName
- SpotElevation.ByFloorPlanAndPoint
- String.CompileRegularExpression
- String.ReplaceIllegalFilenameCharacters
- String.Replace+
- View.Direction
- View.SetDetailLevel
- ViewSheetSet.Views

### Changes:
- Added various flags to the regular expression nodes
- Element.Host now also retrieves host objects of wall foundations, railings, building pads and topo subregions
- Document.SaveAs now includes options to compact the file and save it as a new central file
- Document.BuiltInCategories, BuiltInCategory.ByName, Category.Subcategories and Subcategory.ByName will now return Dynamo-compatible category objects
- Element.Location now reports boundaries of floors, roofs, ceilings etc.
- Element.Geometry+ can now (optionally) retrieve an object's geometry without openings
- RoomTag.Room will now retrieve rooms in linked models, too (Revit 2017+ only)
- Various minor improvements
- Renamed a few nodes

### Bug fixes:
- Element.SetMaterialParameterByCategory will now return unchanged elements
- Wall.Orientation will now return a Dynamo vector again instead of a Revit XYZ
- Material.Duplicate will now duplicate materials again
- Element.ByID now also accepts IDs as integers
- Element.Location will now report correct booleans when processing rooms again
- List.FromCSV will now also return the last line of the CSV file again
- Application.Version will now return Language as a string
- Room.UnplacedByNameAndNumber will now correctly number created rooms again
- List.DropLastItem will now work for deeper list structures again
- Element.Geometry+ will now correctly retrieve the geometry of most in-place families

## 1.0.2
### New nodes:
- DetailLevel.Coarse
- DetailLevel.Fine
- DetailLevel.Medium
- DirectShape.FromRevitGeometry
- Element.Geometry+

### Changes: 
- Added a boolean toggle to Time.LapTime to (optionally) force re-execution
- Wall.Location now returns a more meaningful result for curved walls (contribution by [ksobon](https://github.com/ksobon))

### Bug fixes:
- Fixed a bug where Element.Location in some cases would not return a boolean for the hasRotation output port

## 1.0.1

### New nodes:
- Array.AssociatedFamilyParameter
- Document.AddLink
- Element.CopyByVector
- Element.CopyToLevel
- FamilyInstance.SetLevel
- Level.Views
- Passthrough
- RoomTag.Room
- RoomTag.SetType

### Fixes:
- Fixed a bug in Switch node that prevented returning the default value correctly for multiple case mismatches
- Fixed a bug in String.AlphanumericToMorse and String.MorseToAlphanumeric that caused those nodes to return null
- Fixed a bug in Dimension.AssociatedFamilyParameter where sometimes the lengths of the output lists would not match
- Fixed a bug in TextElement.SetTest that would prevent supplying a single string for altering multiple text elements
- Fixed a bug in StructuralFoundation.Kind that prevented the correct identification of wall footings
- Fixed a bug in FamilyInstance.SetType that prevented applying multiple types
- Fixed a bug in View.ConvertTemporaryHideIsolateToPermanent where the node would not return the view
- Fixed a bug in Element.Group that caused the node to return null

### Changes:
- Renamed, relabeled and recategorized some nodes
- Document.BuiltInParameters and Document.BuiltInCategories now also return ElementIDs
- Element.Name (Universal) will now return parameter names as well
- Element.ID will now return a list of booleans that indicate whether an ID could be retrieved (for subsequent filtering)
- Object.Members now works for non-Revit elements as well (e.g. Dynamo geometry)
- Application.Version now also returns app language (contribution by [sixtysecondrevit](https://github.com/sixtysecondrevit))
- Element.Location now also returns an element's rotation if any (contribution by [dimven](https://github.com/dimven))
- List.DropLastItem now works with replication. The old behaviour can still be achieved by combining it with List.Map (contribution by [dimven](https://github.com/dimven))
- FamilyType.Duplicate now works more robustly with duplicate type names(contribution by [dimven](https://github.com/dimven))

### Nodes updated for Revit 2017 compatibility
- TextNote.ByStringAndPosition
- Room.Boundaries
- View.CategoryIsVisible

# Clockwork for Dynamo 0.9.x

## 0.90.8

### New nodes:
- Array.AssociatedFamilyParameter
- Document.AddLink
- Element.CopyByVector
- Element.CopyToLevel
- FamilyInstance.SetLevel
- Level.Views
- Passthrough
- RoomTag.Room
- RoomTag.SetType

### Fixes:
- Fixed a bug in Switch node that prevented returning the default value correctly for multiple case mismatches
- Fixed a bug in String.AlphanumericToMorse and String.MorseToAlphanumeric that caused those nodes to return null
- Fixed a bug in Dimension.AssociatedFamilyParameter where sometimes the lengths of the output lists would not match
- Fixed a bug in TextElement.SetTest that would prevent supplying a single string for altering multiple text elements
- Fixed a bug in StructuralFoundation.Kind that prevented the correct identification of wall footings
- Fixed a bug in FamilyInstance.SetType that prevented applying multiple types
- Fixed a bug in View.ConvertTemporaryHideIsolateToPermanent where the node would not return the view
- Fixed a bug in Element.Group that caused the node to return null

### Changes:
- Renamed, relabeled and recategorized some nodes
- Document.BuiltInParameters and Document.BuiltInCategories now also return ElementIDs
- Element.Name (Universal) will now return parameter names as well
- Element.ID will now return a list of booleans that indicate whether an ID could be retrieved (for subsequent filtering)
- Object.Members now works for non-Revit elements as well (e.g. Dynamo geometry)
- Application.Version now also returns app language (contribution by [sixtysecondrevit](https://github.com/sixtysecondrevit))
- Element.Location now also returns an element's rotation if any (contribution by [dimven](https://github.com/dimven))
- List.DropLastItem now works with replication. The old behaviour can still be achieved by combining it with List.Map (contribution by [dimven](https://github.com/dimven))
- FamilyType.Duplicate now works more robustly with duplicate type names (contribution by [dimven](https://github.com/dimven))
- Room.Boundaries updated to reflect changes in the Revit 2016 API (contribution by [ksobon](https://github.com/ksobon))

## 0.90.7

### New nodes:
- Assembly.AddMembers
- Assembly.Disassemble
- Assembly.FromElements
- Assembly.Members
- Assembly.RemoveMembers
- Character.ToNumber
- FamilyInstance.FlipFromToRoom
- FamilyType.SetCompoundLayerWidth
- Room.AtPointInPhase

### Migrated nodes:
- Surface.IsPlanar

### Changes:
- DetailLine.FromCurve now also works in some family documents, e.g. detail items (contribution by [sixtysecondrevit](https://github.com/sixtysecondrevit) & [dimven](https://github.com/dimven))
- FamilyParameter.Properties now also retrieves a list of parameter names for each formula
- List.GroupListOfListsByKey now by default uses the first sublist as a key for grouping
- Element.CutGeometry now utilizes more than one method to attempt cutting

### Fixes:
- Element.JoinGeometry & Element.CutGeometry now process multiple elements
- The following nodes should now work with all view types (unless the Revit API says otherwise): BoundingBox.ByElement, BoundingBox.ByElements, DetailComponent.ByCurve, DetailLine.FromCurve, Element.AllViewDependentInstances, Element.OverrideTransparencyInView, Element.PermanentlyIsolateInView, Element.ResetOverridesInView, Element.TemporarilyIsolateInView, FamilyInstance.ByPointInView, RevisionCloud.FromCurves, RevisionCloud.FromElements, RoomSeparator.FromCurve, SpaceSeparator.FromCurve, TextNote.ByStringAndPosition, View.ConvertTemporaryHideIsolateToPermanent, View.DisableTemporaryHideIsolate, View.Duplicate, View.DuplicateAsDependent, View.DuplicateWithDetailing, View.ResizeCropBox, View.SetDesignOption, View.SetPhase, View.SetSolarStudyActiveFrameNumber & View.ViewTemplate.

## 0.90.6

### New nodes:
- Dimension.AssociatedFamilyParameter
- Element.AssociatedFamilyParameters
- Element.CutGeometry
- Element.JoinGeometry
- FamilyDocument.CurrentFamilyType
- FamilyDocument.FamilyParameters
- FamilyDocument.FamilyTypes
- FamilyParameter.Properties
- Group.FromElements
- Group.Ungroup

### Migrated nodes:
- Paneling.Hexagonal
- Paneling.InvertAndMirrorNormalizedValues
- Paneling.TriangularFlatMirrored
- PathGraph.AllPaths
- PathGraph.ByPairs
- PathGraph.ShortestPath

### Changes:
- Added (optional) boolean toggles to a number of nodes that allow the re-execution of the node: All Elements Of Family Type (Universal), All Families Of Category, All Family Types Of Category, All Intersecting Elements Of Category, All View-Dependent Family Instances Of Category, Document.DesignOptions, Document.IsWorkshared, Document.LinksAndImports, Document.Phases, Document.ProjectInfo, Document.ProjectPosition, Document.StartingView, Document.Views & Document.Worksets

### Fixes:
- Fixed another bug in CustomNode.Info that prevented the correct extraction of inputs and outputs in some case
- DetailComponent.ByCurve should now work with all view types
- Element.Name (Universal) now supports parameter names as well

## 0.90.5

### New nodes:
- GlobalParameter.GetValue
- VersionNumber.ToInteger

### Migrated nodes:
- Clipboard.GetFrom (fix provided by [dimven](https://github.com/dimven))
- Clipboard.SendTo (fix provided by [dimven](https://github.com/dimven))

### Improvements:
- PlanView.Underlay is now compatible with Revit 2016 R2
- List.SortListOfLists now sorts by the first list index by default
- Recategorized and relabeled some nodes

### Fixes:
- All View-Dependent Family Instances Of Category should now work with all view types
- Fixed a bug in CustomNode.Info that prevented the correct extraction of inputs and outputs in some cases

## 0.90.4

### Improvements:
- Element.Level now supports structural elements
- Simplified List.AnyTrue and List.AnyFalse nodes
- Wall.CreationMethod now works with all wall types

## 0.90.3

### New nodes:
- Document.SynchronizeWithCentral

### New features:
- The following nodes will now work on objects from linked models as well: CurtainPanel.HostPanel, DesignOption.DesignOptionSet, Element.Group, Element.Host, Element.Inserts, Element.Level, Element.Materials, Element.OwnerView, Element.Panels, Element.Phases, FamilyInstance.CopingElements, FamilyInstance.SubComponents, FamilyType.CompoundStructureLayers, Group.Members, MassFloor.Mass, Part.SourceElement, PlanView.Underlay, Room.Boundaries, SelectionSet.Elements, Sheet.Schedules, View.Phase & View.ViewTemplate

### Fixes:
- Fixed a bug in List.CountOccurences caused by changes in the built-in GroupByKey node (coincided with a fix provided by [sixtysecondrevit](https://github.com/sixtysecondrevit))

## 0.90.2

### Changes:
- Deprecated some nodes (see https://github.com/CAAD-RWTH/ClockworkForDynamo/wiki/Deprecated-Nodes#nodes-not-migrated-to-clockwork-for-dynamo-09x)

# Clockwork for Dynamo 0.8.2

## 0.82.8

### New nodes:
- Assembly.AddMembers
- Assembly.Disassemble
- Assembly.FromElements
- Assembly.Members
- Assembly.RemoveMembers
- Character.ToNumber
- FamilyInstance.FlipFromToRoom
- FamilyType.SetCompoundLayerWidth
- Room.AtPointInPhase

### Migrated nodes:
- Surface.IsPlanar

### Changes:
- DetailLine.FromCurve now also works in some family documents, e.g. detail items (contribution by [sixtysecondrevit](https://github.com/sixtysecondrevit) & [dimven](https://github.com/dimven))
- FamilyParameter.Properties now also retrieves a list of parameter names for each formula
- List.GroupListOfListsByKey now by default uses the first sublist as a key for grouping
- Element.CutGeometry now utilizes more than one method to attempt cutting

### Fixes:
- Element.JoinGeometry & Element.CutGeometry now process multiple elements
- The following nodes should now work with all view types (unless the Revit API says otherwise): BoundingBox.ByElement, BoundingBox.ByElements, DetailComponent.ByCurve, DetailLine.FromCurve, Element.AllViewDependentInstances, Element.OverrideTransparencyInView, Element.PermanentlyIsolateInView, Element.ResetOverridesInView, Element.TemporarilyIsolateInView, FamilyInstance.ByPointInView, RevisionCloud.FromCurves, RevisionCloud.FromElements, RoomSeparator.FromCurve, SpaceSeparator.FromCurve, TextNote.ByStringAndPosition, View.ConvertTemporaryHideIsolateToPermanent, View.DisableTemporaryHideIsolate, View.Duplicate, View.DuplicateAsDependent, View.DuplicateWithDetailing, View.ResizeCropBox, View.SetDesignOption, View.SetPhase, View.SetSolarStudyActiveFrameNumber & View.ViewTemplate.

## 0.82.7

### New nodes:
- Dimension.AssociatedFamilyParameter
- Element.AssociatedFamilyParameters
- Element.CutGeometry
- Element.JoinGeometry
- FamilyDocument.CurrentFamilyType
- FamilyDocument.FamilyParameters
- FamilyDocument.FamilyTypes
- FamilyParameter.Properties
- Group.FromElements
- Group.Ungroup

### Migrated nodes:
- Paneling.Hexagonal
- Paneling.InvertAndMirrorNormalizedValues
- Paneling.TriangularFlatMirrored
- PathGraph.AllPaths
- PathGraph.ByPairs
- PathGraph.ShortestPath

### Changes:
- Added (optional) boolean toggles to a number of nodes that allow the re-execution of the node: All Elements Of Family Type (Universal), All Families Of Category, All Family Types Of Category, All Intersecting Elements Of Category, All View-Dependent Family Instances Of Category, Document.DesignOptions, Document.IsWorkshared, Document.LinksAndImports, Document.Phases, Document.ProjectInfo, Document.ProjectPosition, Document.StartingView, Document.Views & Document.Worksets

### Fixes:
- Fixed another bug in CustomNode.Info that prevented the correct extraction of inputs and outputs in some case
- DetailComponent.ByCurve should now work with all view types
- Element.Name (Universal) now supports parameter names as well

## 0.82.6

### New nodes:
- GlobalParameter.GetValue
- VersionNumber.ToInteger

### Migrated nodes:
- Clipboard.GetFrom (fix provided by [dimven](https://github.com/dimven))
- Clipboard.SendTo (fix provided by [dimven](https://github.com/dimven))

### Improvements:
- PlanView.Underlay is now compatible with Revit 2016 R2
- List.SortListOfLists now sorts by the first list index by default
- Recategorized and relabeled some nodes

### Fixes:
- All View-Dependent Family Instances Of Category should now work with all view types
- Fixed a bug in CustomNode.Info that prevented the correct extraction of inputs and outputs in some cases

## 0.82.5

### Improvements:
- Element.Level now supports structural elements
- Simplified List.AnyTrue and List.AnyFalse nodes
- Wall.CreationMethod now works with all wall types

## 0.82.4

### New nodes:
- Document.SynchronizeWithCentral

### New features:
- The following nodes will now work on objects from linked models as well: CurtainPanel.HostPanel, DesignOption.DesignOptionSet, Element.Group, Element.Host, Element.Inserts, Element.Level, Element.Materials, Element.OwnerView, Element.Panels, Element.Phases, FamilyInstance.CopingElements, FamilyInstance.SubComponents, FamilyType.CompoundStructureLayers, Group.Members, MassFloor.Mass, Part.SourceElement, PlanView.Underlay, Room.Boundaries, SelectionSet.Elements, Sheet.Schedules, View.Phase & View.ViewTemplate

## 0.82.3

### Changes:
- Removed dependency on package Ampersand

## 0.82.2

### New features:
- Added support for default input data types
- Added support for default input values
- Added package icon

### New nodes:
- Document.LoadFamily
- Document.Worksets
- List.DropLastItem
- TextAlignFlags.Bottom
- TextAlignFlags.Center
- TextAlignFlags.Left
- TextAlignFlags.Middle
- TextAlignFlags.Right
- TextAlignFlags.Top
- Workset.Kind

### Changes:
- Renamed and recategorized some nodes (see https://github.com/CAAD-RWTH/ClockworkForDynamo/blob/master/NodeList.xls)
- Deprecated some nodes (see https://github.com/CAAD-RWTH/ClockworkForDynamo/wiki/Deprecated-Nodes#nodes-not-migrated-to-clockwork-for-dynamo-082)
- Separated DoorOrWindow.FromRoomAndToRoom into Door.Rooms and Window.Rooms
- Separated RoofOrFloor.SlabShapeByPoints into Floor.SlabShapeByPoints and Roof.SlabShapeByPoints
- Separated RoofOrFloor.SlabShapeHasBeenModified into Floor.SlabShapeHasBeenModified and Roof.SlabShapeHasBeenModified
- Separated Room.DoorsOrWindows into Room.Doors and Room.Windows
- BoundingBox.ByNestedListOfElements is now called BoundingBox.ByElements and no longer processes nested lists of elements. For creating multiple bounding boxes use with List.Map instead.
- RevisionCloud.FromNestedListOfElements is now called RevisionCloud.FromElements and no longer processes nested lists of elements. For creating multiple revision clouds use with List.Map instead.
- RevisionCloud.FromCurves no longer processes nested lists of curves. For creating multiple revision clouds use with List.Map instead.

### Improvements:
- Element.Name (Universal) now works for *all* family types as well (contribution from [dimven](https://github.com/dimven))
- Element.ParameterExists now works with Revit 2016 (contribution from [ksobon](https://github.com/ksobon))
- Element.ParameterIsReadOnly now works with Revit 2016
- Element.SetMaterialParameterByCategory now works with Revit 2016
- Element.Type now also retrieves family types for elements from linked files
- TextNote.ByStringAndPosition now has inputs for rotation and alignment

# Clockwork for Dynamo 0.7.x

## 0.75.47

### New nodes:
- CustomNode.Info

## 0.75.46

### New nodes:
- Directory.ContentsAll

## 0.75.45

### New nodes:
- Paneling.Quadrilateral2byX

## 0.75.44

### Changes:
- Changes some node descriptions

## 0.75.43

### New nodes:
- Paneling.Hexagonal

## 0.75.42

### New nodes:
- Paneling.MakeTriangles (finally migrated from 0.6.3)
- Paneling.TriangularFlatMirrored (finally migrated from 0.6.3)

### Improvements
- List.ReplaceItemAtIndex is now able to handle lists of replacements (contribution from [ksobon](https://github.com/ksobon))

## 0.75.41

### New nodes:
- Sheet.Scale

## 0.75.40

### New nodes:
- File.WriteToCSV

## 0.75.39

### New nodes:
- MassFloor.Mass

### Changes:
- Converted all nodes to code blocks (where possible)

## 0.75.38

### Fixes:
- Fixed a bug that caused List.ReplaceEmptyLists to return null

## 0.75.37

### New nodes:
- String.AlphanumericToMorse
- String.MorseToAlphanumeric

### Improvements:
- ListFromCSV will now automatically trim whitespaces in each cell

## 0.75.36

### Fixes:
- Fixed filter for horizontal surfaces in Surface.FilterByOrientation

### Changes/Improvements:
- FamilyInstance.SetType can now set the same family type for multiple family instances
- Room.DoorsOrWindows can now process lists of rooms 

## 0.75.35

### New nodes:
- SpaceSeparator.FromCurve
- Surface.FilterByOrientation (based on contribution from [redinkinc](https://github.com/redinkinc))

## 0.75.34

### Fixes:
- Fixed a problem where UnitType.DisplayUnitType would fail when dealing with unit types that have no unit symbol associated

## 0.75.33

### New nodes:
- DisplayUnit.ToInternalUnit
- InternalUnit.ToDisplayUnit
- UnitType.DisplayUnitType
- UnitType.FromDynamoUnitType

## 0.75.30

### New nodes:
- Color.ByWebColor
- Math.DecimalToBinary
- Math.DecimalToHex
- String.HexToDecimal

### Deprecated nodes:
- List.BinaryToDecimal - Use String.BinaryToDecimal instead

### Changes:
- Recategorized some nodes
- Changed some node descriptions

### Improvements:
- Document.DesignOptions will now return null if there are no design options present in the model
- List.ChopByLengths will now accept a single element argument for its lengths input
- String.BinaryToDecimal should be a lot faster now

## 0.75.29

### New nodes:
- View.SetSolarStudyActiveFrameNumber
- View.SolarStudyTotalFrames

## 0.75.28

### New nodes:
- DesignOption.DesignOptionSet
- Document.DesignOptions
- View.SetDesignOption

## 0.75.27

### New nodes:
- DetailCurve.FromCurve
- FamilyInstance.ByPointInView

## 0.75.26

### Deprecated nodes:
- All Placed Loadable Family Types of Category

### Renamed nodes:
- Renamed All Elements of System Family Type to All Elements of Family Type (Universal)
- Renamed All Placed System Family Types of Category to All Placed Family Types of Category

## 0.75.25

### New nodes:
- All Elements of System Family Type
- All Placed Loadable Family Types of Category
- All Placed System Family Types of Category
- Element.AllInstances
- Element.AllInstancesAtLevel
- Element.AllViewDependentInstances
- List.FibonacciFromList (based on contribution from [redinkinc](https://github.com/redinkinc))
- List.FibonacciFromValues (based on contribution from [redinkinc](https://github.com/redinkinc))
- SelectionSet.Elements

### Changes:
- Changed inputs of All Intersecting Elements Of Category from base point / vector to start point / end point
- Element.FromDynamoSurface now returns a list of unique elements
- List.MatchWithKeyValues now returns an empty list for unmatchable items

### Renamed nodes:
- Renamed PerspectiveView.SetOrientationByEyeAndTargetPosition to PerspectiveView.OrientToEyeAndTargetPosition

## 0.75.24

### New nodes:
- Element.ParameterIsReadOnly
- FamilyInstance.ByCurve

## 0.75.23

### New nodes:
- Document.Phases (reactivated from deprecation)
- FamilyType.SetCompoundLayerMaterial
- View.Phase
- View.SetPhase

## 0.75.22

### New nodes:
- CurtainPanel.HostPanel
- DetailComponent.ByCurve

### Changes:
- Fixed a bug in List.ReplaceEmptyLists where it would return null in some cases

## 0.75.21

### New nodes:
- Element.ExternalFileReferencePath
- Family.IsInPlace

## 0.75.20

### New node:
- Document.StartingView

## 0.75.19

### New node:
- Element.Panels

### Changes:
- List.AnyTrue & List.AnyFalse now work well with *empty* lists, too

## 0.75.18

### New nodes:
- Clipboard.SendTo
- Clipboard.GetFrom
- Document.Views

### Changes:
- Reverted Point.Average to node-based workflow (CBN-based returns null)
- Fixed Point.IsInsideRoom so it actually checks more than one point
- Made descriptions for Wall.ByFace and CurtainSystem.ByFace more precise
- Fixed conditional statements in XYZAxis.FromVector

## 0.75.17

### New nodes:
- Color.GreyscaleByNormalizedValue
- Elements.FilterByParameterValueAndCondition
- Room.UnplacedByNameAndNumber

### Improvements/Changes
- Recategorized some nodes for better compatibility with 0.7.6's iconized node browser
- Fixed UV.PruneDuplicates
- Vector.AltitudeAndAzimuth now processes lists of vectors again
- Removed latitude and longitude from Document.ProjectPosition (functionality now available in built-in nodes Location.Latitude & Location.Longitude)
- Document.ProjectPosition now returns the angle (project north vs. true north) in degrees
- BoundingBox.ByElement now returns single elements for single element inputs
- Added integer outputs to all WallLocationLine nodes
- Adapted Paneling.InvertAndMirrorNormalizedValues to the new nested list structure of Image.Pixels

### Deprecated nodes:
- False for All (Booleans) - Use AllFalse instead
- True for All (Booleans) - Use AllTrue instead
- Document.Phases - Use All Elements Of Type and Element Types set to "Phase" instead
- StructuralFoundation.Type - use Element.Type instead

### Renamed nodes:
- Renamed All Elements Of Name to Elements.FilterByName
- Renamed List.FalseForAny (Booleans) to List.AnyFalse
- Renamed List.TrueforAny (Booleans) to List.AnyTrue
- Renamed Similar to Math.Similar
- Renamed Room.FromDoorOrWindow to DoorOrWindow.FromRoomAndToRoom

## 0.75.16

### New nodes:
- FamilyInstance.SubComponents
- FamilyInstance.SuperComponent

### Improvements/Changes:
- Recategorized and relabeled some nodes
- Material.Properties now returns single outputs for single inputs

## 0.75.15

### New nodes:
- Element.ResetOverridesInView
- List.ReplaceEmptyLists
- List.ReplaceNull
- Plane.ByBestFitFromFace

### Improvements:
- All Elements Of Name now has a separate outport for the first result in the list
- List.GroupListOfListsByKey now returns transposed sublists for better readability
- PlaceholderSheet.ByNumberAndName now accepts strings *or* numbers as sheet numbers
- Document.Path now actually does return the directory, too
- Fixed StructuralFoundation.KindIsSlab
- Element.OverrideTransparencyInView now returns the list of elements

### Deprecated nodes:
- Dispatch - Use List.FilterByBoolMask instead
- StructuralFoundation.FootingType - Use Element.Type instead

### Renamed nodes:
- Renamed List.ContainsOutOfPlanePoints to PointSequence.ContainsOutOfPlanePoints
- Renamed Point.GreatestDistanceInSequence to PointSequence.GreatestDistanceToPoint

## 0.75.14

### New nodes:
- Element.Type (LinkedFile)
- String.BinaryToDecimal
- List.CountOccurences
- List.FromString

### Improvements/Changes:
- List.GroupListOfListsByKey now first sorts by key before grouping
- List.CountBooleanSequences now counts sequences of true *and* false at the same time
- Recategorized some nodes

### Renamed nodes:
- Renamed List.FilterSublistsByLength to List.FilterBySublistLength
- Renamed List.SublistByLengths to List.ChopByLengths
- Renamed List.FillSublist to List.RepeatItemsByLengths
- Renamed Binary.ToDecimal to List.BinaryToDecimal
- Renamed Line.ClosedLoopThroughPoints to Curve.ClosedLoopThroughPoints
- Renamed List.FindInSublists to List.SublistsContain

## 0.75.13

### New nodes:
- All Intersecting Elements of Category
- BoundingBox.PerimeterCurvesByNormal
- BoundingBox.PerimeterCurvesOnPlane
- BoundingBox.ByNestedListOfElements
- RevisionCloud.FromCurves
- RevisionCloud.FromNestedListOfElements
- RevitBoundingBox.FromDynamoBoundingBox
- View.Plane

### Improvements/Changes:
- Renamed Element.BoundingBox to BoundingBox.ByElement
- BoundingBox.ByElement now also returns a Dynamo bounding box
- BoundingBox.ByElement now takes a view as an input (previously only active view possible)

## 0.75.12

### Improvements:
- Small correction in TextElement.SetText

## 0.75.11

### New nodes:
- TextElement.SetText
- TextElement.Text

### Improvements:
- Element.Location now also returns the location of TextNotes and Revit XYZs

## 0.75.10

### New nodes:
- Time.EvaluateLapTimes
- Time.LapTime
- Wall.Flip

### Deprecated nodes:
- CurtainSystem.Type - use Element.Type instead
- Dimension.Type - use Element.Type instead
- Floor.Type - use Element.Type instead
- Roof.Type - use Element.Type instead

## 0.75.9

### New nodes:
- Element.Name (Universal)
- Element.SetWorkset
- Element.Workset

### Improvements/Changes:
- Renamed Element.MaterialParameterByCategory to Element.SetMaterialParameterByCategory
- All Elements Of Name now uses the Element.Name (Universal) node
- Room.Boundaries now retrieves the boundaries based on the area computation settings of the current document

## 0.75.8

### New nodes:
- Element.Group
- Element.MaterialParameterByCategory
- Group.Members

## 0.75.7

### New nodes:
- Level.Plane
- Point.RoundDownToPrecision
- Point.RoundToPrecision
- Point.RoundUpToPrecision
- UV.RoundDownToPrecision
- UV.RoundToPrecision
- UV.RoundUpToPrecision

## 0.75.6

### New nodes:
- Element.ElevationOfHostLevel

### Improvements:
- Element.Inserts now also returns correct list structure when no inserts are present

## 0.75.5

### New nodes:
- AreaSeparator.FromCurve
- CurtainSystem.ByFace
- RevitFaceReference.FromDynamoSurface
- Wall.ByFace
- WallLocationLine.CoreCenterline
- WallLocationLine.CoreExterior
- WallLocationLine.CoreInterior
- WallLocationLine.FinishFaceExterior
- WallLocationLine.FinishFaceInterior
- WallLocationLine.WallCenterline

### Improvements:
- Document.ProjectPosition now outputs lengths instead of doubles
- List.ReplaceItemAtIndex now takes a list of indices
- Buckyball.ByOriginAndRadius now returns separate lists for hexagonal and pentagonal surfaces
- Recategorized and relabeled some nodes (plus some changes in node descriptions)

### Fixes:
- Repaired StructuralFoundation.KindIsIsolated, StructuralFoundation.KindIsSlab & StructuralFoundation.KindIsWallFooting
- Buckyball.ByOriginAndRadius now returns correct list of up vectors

## 0.75.4

### New nodes:
- Buckyball.ByOriginAndRadius
- Buckyball.Coordinates
- Buckyball.Struts
- Buckyball.Surfaces
- Geometry.ClosestTo
- Geometry.FurthestFrom
- RevitColor.FromDynamoColor

### Improvements:
- Element.Level now also retrieves the levels of plan views

### Fixes:
- DoorOrWindow.ExitsToOneRoomOnly now actually works properly...

## 0.75.3

### Improvements:
- Room.Boundaries now outputs Dynamo curves instead of Revit curves

## 0.75.2

### New nodes:
- String.FindRegularExpression
- String.ReplaceRegularExpression
- String.SplitByRegularExpression

### Improvements:
- Element.Host will now also find hosts of WallSweeps

## 0.75.1

### New nodes:
- Element.OverrideTransparencyInView
- ElementType.Duplicate
- Material.Duplicate
- Math.NormalizeRange
- PerspectiveView.OrientToEyeAndTargetPosition
- SolarAnalysisType.Average
- SolarAnalysisType.Cumulative
- SolarAnalysisType.Peak

### Improvements/changes:
- Migrated several node-based custom nodes to CBN-based in order to improve performance
- Relabeled some of the custom nodes
- Renamed Element.CompoundStructureLayers to FamilyType.CompoundStructureLayers

### Deprecated nodes:
- SolarRadiationCSV.Parse

## 0.74.3

### New nodes:
- Element.CompoundStructureLayers
- UV.Average

## 0.74.2

### New nodes:
- Point.Average
- Vector.Average

## 0.74.1

### New nodes:
- DividedSurface.HorizontalIntersectsByEndpoints
- DividedSurface.HorizontalIntersectsByEndpointsAnd Function
- DividedSurface.VerticalIntersectsByEndpoints
- DividedSurface.VerticalIntersectsByEndpointsAnd Function
- Document.SaveAs
- FamilyInstance.CopingElements
- FamilyInstance.AddCoping
- FamilyInstance.RemoveCoping
- List.ReplaceItemAtIndex
- Surface.IsPlanar
- Surface.Vertices
- UV.PruneDuplicates
- Vector.PruneDuplicates
- View3D.IsLocked

### Deprecated nodes:
- Directory.FromFilePath - Use Directory.FromPath instead
- Elements.RemoveDuplicates - Use List.UniqueItems instead (it will now remove duplicate Revit elements from a list as well)

## 0.73.2

### New nodes:
- Document.DimensionTypes
- List.RandomElements
- Math.RandomIntegerList
- SelectionSet.ByElements
- TextNote.ByStringAndPosition

### Fixes:
- Element.Inserts now returns a single list of elements when fed a single element
- FamilyInstance.SetType now takes a list of types 

## 0.73.1
First (more or less) complete edition for Dynamo 0.7.x

# Clockwork for Dynamo 0.6.3

## 0.63.3
First complete edition for Dynamo 0.6.3