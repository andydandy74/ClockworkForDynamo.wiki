- [Clockwork for Dynamo 2.x](#clockwork-for-dynamo-2x)
- [Clockwork for Dynamo 1.x](#clockwork-for-dynamo-1x)
- [Clockwork for Dynamo 0.9.x](#clockwork-for-dynamo-09x)
- [Clockwork for Dynamo 0.8.2](#clockwork-for-dynamo-082)
- [Clockwork for Dynamo 0.7.x](https://github.com/andydandy74/ClockworkForDynamo/wiki/0.7x-Version-History)
- [Clockwork for Dynamo 0.6.3](#clockwork-for-dynamo-063)

# Clockwork for Dynamo 2.x

## 2.12.0
(not yet released)
### Changes:
- System.Version now supports Windows 11

## 2.6.0
### New nodes:
- Category.ResetMaterial
- Category.SetMaterial
- FamilyDocument.Properties
- GenericForm.IsSolid
- ParameterFilterElement.Parameters
- ScheduleField.Parameter
- VersionNumber.Compare (replaces VersionNumber.ToInteger)
- View3D.SetSectionBox

### Revit version compatibility:
- Modified SchemaField.Properties for Revit 2022+ compatibility
- All nodes checked against Revit 2023.1 / Dynamo 2.16
   - Modified Document.ProjectParameters for compatibility
   - Modified Document.ProjectParametersByCategory for compatibility
   - Modified FamilyParameter.Properties for compatibility

### Changes:
- Support for documentation browser view extension
- Added deprecation warnings to node descriptions
- Fixed node naming for all nested nodes
- Assembly.Members now works with assemblies in linked models as well
- Element.SetName now automatically replaces illegal characters in names
- Element.SuperComponent now also supports topography subregions
- Room.Boundaries now correctly identifies room bounding elements for all segments of walls or columns protruding into a room
- Room.Finishes now supports room bounding elements in linked models
- Renamed "All Elements Of Type+", "Document.ElementTypes" and "ElementType.ByName" to "All Elements Of Class+", "Document.ElementClasses" and "ElementClass.ByName" to reflect nomenclature changes in OOTB nodes introduced with the Revit 2023 version
- Rewrote many nodes in an ongoing effort to get rid of nested TurnIntoList nodes:
   - Array.AssociatedFamilyParameter
   - Assembly.Disassemble
   - Assembly.Members
   - Dimension.AssociatedFamilyParameter
   - Element.AssociatedFamilyParameters
   - Element.ElementType+
   - Element.IsRelatedToMass
   - Family.HasRoomCalculationPoint
   - FileSystem.FileSize
   - FootingType.BreaksAtInserts
   - Group.Members
   - GroupType.Groups
   - ImportInstance.IsLinked
   - List.ReplaceItemAtIndex+
   - Object.Members
   - Object.MembersByName
   - Part.SourceElement
   - RoomTag.Room
   - SelectionSet.Elements
   - Sheet.Scale
   - Sheet.Schedules
   - String.ReplaceIllegalFilenameCharacters
   - String.ReplaceIllegalRevitCharacters
   - Topography.IsSubregion
   - View.IsPerspective
   - View.IsViewTemplate+
   - View.Scale

### Bug fixes:
- Fixed a stability issue that had previously caused graphs to crash when being re-run (contribution by [Deniz Maral](https://github.com/denizmaral)). Affected nodes (most nodes with category inputs):
   - All Elements Of Category+
   - All Families Of Category
   - All Family Types Of Category
   - All Intersecting Elements of Category By BoundingBox
   - All View-Dependent Family Instances Of Category
   - Category.Material
   - Category.Subcategories
   - Category.Type
   - Document.ProjectParametersByCategory
   - Element.Category+
   - Element.IsOfCategory
   - View.CategoryIsVisible
   - View.TemporarilyIsolateCategory
- Element.Category+ now processes list correctly that contain SketchPlane objects
- Element.Name+ now correctly returns the names of areas and topography elements
- Fixed an issue in Element.Location+ where the node would fail when processing locations of super short line-based elements. It will now return their location as a Point instead of a Curve.
- ParameterFilterElement.FilterRuleString now discards system parameters with unresolvable names

## 2.4.0
### New nodes:
- All Elements of Type+
- CardinalDirectionFromAngle
- Document.ComputeVolumes
- Document.Schemas
- Document.SetComputeVolumes
- Element.DesignOption
- Element.ExtensibleStorageData
- Element.MoveToPoint
- Family.IsEditable
- Family.Types+
- FamilyParameter.GetValueByFamilyType
- ParameterFilterElement.FilterRuleString
- Railing.ByPathTypeAndLevel
- RevitLinkType.IsNested
- Schedule.Fields
- ScheduleField.Type
- Schema.Fields
- Schema.Properties
- SchemaField.Properties
- SharedParameterElement.GUID
- Vector.CardinalDirection
### Revit version compatibility:
- All nodes checked against Revit 2021.1 / Dynamo 2.6
   - Modified Document.DesignOptions for compatibility
   - SharedParameterFile.Parse now supports the additional HideWhenNoValue column introduced with Revit 2021
- All nodes checked against Revit 2022.1 / Dynamo 2.12
   - Modified DisplayUnit.ToInternalUnit for compatibility
   - Modified Document.ProjectParameters for compatibility
   - Modified Document.ProjectParametersByCategory for compatibility
   - Modified Document.ProjectPosition for compatibility
   - Modified Document.UnitTypes for compatibility
   - Element.Name+ now also supports ForgeTypeId objects
   - Modified FamilyParameter.GetValueByFamilyType for compatibility
   - Modified FamilyParameter.Properties for compatibility
   - Modified InternalUnit.ToDisplayUnit for compatibility
   - Modified UnitType.DisplayUnitType for compatibility
   - These changes also solve compatibility issues for the following nodes:
      - Element.Area
      - FamilyType.CompoundStructureLayers
      - FamilyType.SetCompoundLayerWidth
      - Room.Finishes
### Changes:
- All Families of Category+ now returns families grouped by category
- Element.Category+ now also returns categories of view filters (ParameterFilterElement objects)
- Element.Location+ now also returns a view's origin
- Element.Location+ now also supports IndependentTags
- Element.Location+ now also supports BasePoints
- Element.Location+ now also supports ReferencePoints
- Element.Name+ now also supports performance advisor rules
- Element.Name+ now also supports schedule fields
- Element.SubComponents now also supports GeometryCombinations (family editor only)
- ElementType.ByName performance improved (contribution by [Deniz Maral](https://github.com/denizmaral))
- FamilyParameter.Properties now returns GUIDs as strings
- FamilyType.SetCompoundLayerMaterial now supports lists as inputs for layer indices and widths
- FamilyType.SetCompoundLayerWidth now supports lists as inputs for layer indices and widths
- RoomTag.SetType now works with standard lacing
### Bug fixes:
- Dynamo.Version now supports two-digit version numbers
- Element.Category+ deals correctly with Null inputs again
- Element.Level now stable when fed Null values
- Element.Location+ now correctly returns sketch loops of roofs with multiple sketch loops 
- Element.SetName now supports renaming archi-lab Worksets again
- Element.SetSubcategory now works with native Revit subcategories as well as Dynamo-wrapped subcategories
- Hex.ToDecimal now works in Dynamo versions > 2.1 as well
### Other:
- Complete overhaul of package samples

## 2.3.0
### New nodes:
- All Elements Of Category+
- Color.ByName
- Color.Name
- Document.Enums
- Element.CurtainGridLines
- Element.DependentElements
- Element.IsOfCategory (re-added to package)
- Element.Mirror
- Enum.Values
- FamilyInstance.IsMirrored
- FamilyParameter.SetFormula
- FileSystem.FileCreated
- FileSystem.FileLastAccessed
- FileSystem.FileLastModified
- FilledRegionType.FillPatterns
- ParameterElement.SetAllowVaryBetweenGroups
- RevitLinkType.AttachmentType
- RevitLinkType.PathType
- Solid.ByUnion+
### Changes:
- Key feature of this release: Most Clockwork nodes that have category inputs now not only support categories but also BuiltInCategories and BuiltInCategories as strings. That means that you can use them to query categories that are not supported by OOTB Dynamo nodes (e.g. LegendComponents, Profiles etc.). Affected nodes:
   - All Elements Of Category+
   - All Families Of Category
   - All Family Types Of Category
   - All Intersecting Elements Of Category By BoundingBox
   - All Intersecting Elements Of Category By Vector
   - All Placed Family Types of Category
   - All View-Dependent Family Instances Of Category
   - Category.Material
   - Category.Subcategories
   - Category.Type
   - Document.ContainsElementsOfCategory
   - Document.ProjectParametersByCategory
   - Element.IsOfCategory
   - Room.InsertsOfBoundariesByCategory
   - View.CategoryIsVisible
   - View.PermanentlyIsolateCategory
   - View.TemporarilyIsolateCategory
- The following nodes now support linked documents:
   - All Placed Element Types Of Category
   - Document.ContainsElementsOfCategory
   - Element.AllInstances
   - Element.AllInstancesAtLevel
   - Element.AllViewDependentInstances
- BuiltInCategory.ByName and Document.BuiltInCategories now have an option to also return categories that are not supported by OOTB Dynamo nodes
- Document.ProjectParameters and Element.Category+ now have an additional output for BuiltInCategories
- Element.Location+ now returns the profiles of ExtrusionRoofs
- Element.Panels now has an option to return panels ordered by rows
- Element.SetName now supports the renaming of worksets.
- Group.Ungroup now has a second output that reports success as a boolean. Additionally, returning the ungrouped elements can now be turned off for two reasons:
   - Better performance when dealing with large numbers of groups.
   - Circumventing a bug where DynamoRevit will fail to instantiate TextNote elements contained in detail groups when run on top of non-English Revit.
- SpotCoordinate.ByPoint and SpotElevation.ByPoint now work on any type of reference (previously only faces)
### Revit version compatibility:
- Entire package tested against Revit 2020.2 / Dynamo 2.3. 
- Modified the following nodes for compatibility:
   - Application.BasicFileInfo
   - Element.ByID
   - Material.Assets
   - Point.IsOutOfPlane
   - PointSequence.ContainsOutOfPlanePoints
   - ScopeIf+
### Bug fixes:
- Fixed a superweird bug in CustomNode.Properties where parts of the node's Python code would be changed when loading the node into Dynamo
- DirectShape.FromRevitGeometry is now also working in Revit 2018 and later 
- Fixed order of outputs for Document.ProjectParameteryByCategory
- Element.Inserts will now return inserts correctly for a list of elements
- Element.Location+ will now return all curves of sketch-based elements
- Fixed missing custom node reference in FibonacciSequence.FromValues
- Fixed wrong Flatten reference in Grid.FromFace and Pattern.Quadrilateral2byX
- RevisionCloud.FromElements now works as expected again
- Room.State will now report rooms correctly as non-enclosed that only had their room-bounding elements removed during script execution.
- Fixed a bug where SelectionSet.ByElements would return null in some odd cases
- SharedParameterFile.Parse now supports older SP files as well that don't contain all columns (e.g. description and usermodifiable columns)
- View.PrimaryView now works for all view types

## 2.1.2
### Bug fixes:
- Fixed a bug in Element.SetName

## 2.1.1 
### New nodes:
- AngularDimension.ByElements
- Array.GroupType
- Dimension.ReferencedElements
- Document.UnitTypes
- ElementType.ByName
- ElevationMarker.Views
- FamilyParameter.MakeInstance
- FamilyParameter.MakeType
- SharedParameterFile.Parse
- SpotCoordinate.ByPoint
### Changes:
- All Intersecting Elements Of Category By Vector now performs a lot faster and uses a temporarily generated view to perform its query
- All View-Dependent Family Instances of Category now works for dependent views as well
- Document.ElementTypes now shows all element types that are available in the OOTB dropdown node "Element Types". It also has a second output for the type names now.
- Element.Category+ now also returns the category of the currently opened family document
- Element.CutGeometry & Element.JoinGeometry now also return the original input elements
- Element.Inserts now also returns railings hosted on stairs
- Element.Location+ now has two additional outputs: "hasMultipleCurves" (boolean) and "multipleCurves" (lists of curves). The existing outputs "curves", "curveEndpoints" and "isCurve" will no longer output curves, points and True respectively for elements with multiple location curves (e.g. floor slabs). Additionally, the node now supports these additional object types:
   - Curtain grid lines
   - Dimensions
   - Grids
   - Openings (currently only non-rectangular ones, though)
   - Railings
   - Top rails
   - Stair landings
   - Stair runs
- Element.Name+ now also returns names of family parameters
- Element.Level now also supports stairs, stair runs, stair landings and extruded roofs
- Element.SetName now also supports renaming of family parameters (while in a family document)
- FamilyInstance.SubComponents was renamed to Element.SubComponents because it now also supports beam systems, stairs and railings.
- FamilyInstance.SuperComponent was renamed to Element.SuperComponent because it now also supports beams in beam systems, stair components, hand rails and top rails.
- UnitType.DisplayUnitType now also supports native Revit unit types (previously only Dynamo unit types)
- Wall.Flip now reports success/failure as a boolean
### Bug fixes:
- Element.Category+ will no longer fail when processing null values
- List.ReplaceItemAtIndex+ will no longer fail when processing 2D lists. This should also fix similar issues with List.ReplaceEmptyLists and List.ReplaceNulls.
- View.ViewTemplate will no longer fail when processing null values or non-views
- Fixed an issue that would prevent a number of Clockwork nodes with category inputs from working when archi-lab.net is also installed

## 2.1.0
### Changes:
- Migrated all nodes from Clockwork v1.32.0
- Recategorized and renamed many nodes to reflect Dynamo's new library structure
- Deprecated some nodes that are now available OOTB
- CustomNode.Info now parses new JSON-based 2.x nodes as well

# Clockwork for Dynamo 1.x

## 1.34.0
### New nodes:
- All Elements Of Category+
- Color.ByName
- Color.Name
- Document.Enums
- Element.CurtainGridLines
- Element.DependentElements
- Element.Mirror
- Enum.Values
- FamilyInstance.IsMirrored
- FamilyParameter.SetFormula
- File.Created
- File.LastAccessed
- File.LastModified
- FilledRegionType.FillPatterns
- ParameterElement.SetAllowVaryBetweenGroups
- RevitLinkType.AttachmentType
- RevitLinkType.PathType
- Solid.ByUnion+
### Changes:
- Key feature of this release: Most Clockwork nodes that have category inputs now not only support categories but also BuiltInCategories and BuiltInCategories as strings. That means that you can use them to query categories that are not supported by OOTB Dynamo nodes (e.g. LegendComponents, Profiles etc.). Affected nodes:
   - All Elements Of Category+
   - All Families Of Category
   - All Family Types Of Category
   - All Intersecting Elements Of Category By BoundingBox
   - All Intersecting Elements Of Category By Vector
   - All Placed Family Types of Category
   - All View-Dependent Family Instances Of Category
   - Category.Material
   - Category.Subcategories
   - Category.Type
   - Document.ContainsElementsOfCategory
   - Document.ProjectParametersByCategory
   - Element.IsOfCategory
   - Room.InsertsOfBoundariesByCategory
   - View.CategoryIsVisible
   - View.PermanentlyIsolateCategory
   - View.TemporarilyIsolateCategory
- The following nodes now support linked documents:
   - All Placed Element Types Of Category
   - Document.ContainsElementsOfCategory
   - Element.AllInstances
   - Element.AllInstancesAtLevel
   - Element.AllViewDependentInstances
- BuiltInCategory.ByName and Document.BuiltInCategories now have an option to also return categories that are not supported by OOTB Dynamo nodes
- Document.ProjectParameters and Element.Category+ now have an additional output for BuiltInCategories
- Element.Location+ now returns the profiles of ExtrusionRoofs
- Element.Panels now has an option to return panels ordered by rows
- Element.SetName now supports the renaming of worksets.
- Group.Ungroup now has a second output that reports success as a boolean. Additionally, returning the ungrouped elements can now be turned off for two reasons:
   - Better performance when dealing with large numbers of groups.
   - Circumventing a bug where DynamoRevit will fail to instantiate TextNote elements contained in detail groups when run on top of non-English Revit.
- SpotCoordinate.ByPoint and SpotElevation.ByPoint now work on any type of reference (previously only faces)
### Bug fixes:
- DirectShape.FromRevitGeometry is now also working in Revit 2018 and later 
- Fixed order of outputs for Document.ProjectParameteryByCategory
- Element.Inserts will now return inserts correctly for a list of elements
- Element.Location+ will now return all curves of sketch-based elements
- RevisionCloud.FromElements now works as expected again
- Room.State will now report rooms correctly as non-enclosed that only had their room-bounding elements removed during script execution.
- Fixed a bug where SelectionSet.ByElements would return null in some odd cases
- SharedParameterFile.Parse now supports older SP files as well that don't contain all columns (e.g. description and usermodifiable columns)
- View.PrimaryView now works for all view types

## 1.33.1
### Bug fixes:
- Fixed a bug in Element.SetName

## 1.33.0
### New nodes:
- AngularDimension.ByElements
- Array.GroupType
- Dimension.ReferencedElements
- Document.UnitTypes
- ElementType.ByName
- ElevationMarker.Views
- FamilyParameter.MakeInstance
- FamilyParameter.MakeType
- SharedParameterFile.Parse
- SpotCoordinate.ByPoint
### Changes:
- All Intersecting Elements Of Category By Vector now performs a lot faster and uses a temporarily generated view to perform its query
- All View-Dependent Family Instances of Category now works for dependent views as well
- Document.ElementTypes now shows all element types that are available in the OOTB dropdown node "Element Types". It also has a second output for the type names now.
- Element.Category+ now also returns the category of the currently opened family document
- Element.CutGeometry & Element.JoinGeometry now also return the original input elements
- Element.Inserts now also returns railings hosted on stairs
- Element.Location+ now has two additional outputs: "hasMultipleCurves" (boolean) and "multipleCurves" (lists of curves). The existing outputs "curves", "curveEndpoints" and "isCurve" will no longer output curves, points and True respectively for elements with multiple location curves (e.g. floor slabs). Additionally, the node now supports these additional object types:
   - Curtain grid lines
   - Dimensions
   - Grids
   - Openings (currently only non-rectangular ones, though)
   - Railings
   - Top rails
   - Stair landings
   - Stair runs
- Element.Name+ now also returns names of family parameters
- Element.Level now also supports stairs, stair runs, stair landings and extruded roofs
- Element.SetName now also supports renaming of family parameters (while in a family document)
- FamilyInstance.SubComponents was renamed to Element.SubComponents because it now also supports beam systems, stairs and railings.
- FamilyInstance.SuperComponent was renamed to Element.SuperComponent because it now also supports beams in beam systems, stair components, hand rails and top rails.
- UnitType.DisplayUnitType now also supports native Revit unit types (previously only Dynamo unit types)
- Wall.Flip now reports success/failure as a boolean
### Bug fixes:
- Element.Category+ will no longer fail when processing null values
- List.ReplaceItemAtIndex+ will no longer fail when processing 2D lists. This should also fix similar issues with List.ReplaceEmptyLists and List.ReplaceNulls.
- View.ViewTemplate will no longer fail when processing null values or non-views

## 1.32.0
### New nodes:
- Paneling.TriangularFlatMirrored (late migration from 0.9.x package version)
- Plane.IsCoplanarWithPlane
- TextElement.Text (undeprecated - OOTB node does not work for ModelText)

### Changes:
- Updated descriptions of many of the Plus nodes to better reflect how they differ from their OOTB counterparts
- Deprecated Elements.GroupByHost
- List.MatchWithKeyValues now returns null for mismatches

### Bug fixes:
- Document.SynchronizeWithCentral now returns false (instead of null) if document cannot be synchronized
- Door.Rooms / Window.Rooms now returns null for each door / window not existing in a given phase
- Element.Category+ now returns null for unsupported categories
- Element.Level now returns floor plan levels again
- Element.Panels now correctly returns empty lists for walls not containing curtain panels
- FamilyParameter.Properties now correctly returns the list of parameter names in formulas
- List.ReplaceItemAtIndex+ will now return the original list instead of null when handed an empty list of indices
- Room.Doors & Room.Windows will now report doors and windows respectively in all Revit versions
- Switch now returns values correctly again
- Wall.Orientation now reports the correct orientation for flipped walls as well

## 1.31.2
### New nodes:
- CurtainPanel.IsPhantomPanel
- DateTime.IsEarlier
- DateTime.IsLater
- Material.Assets
- String.ReplaceMultiple
- String.StartsWithRegularExpression
- System.MachineName
- System.UserName
- View.DependentViews
- View.PrimaryView

### Changes:
- Many nodes were re-coded and optimized for performance
- All Family Types of Category now also works for system families
- All Intersecting Elements of Category By Vector now has an additional output that returns the first intersecting item
- CustomNode.Info now also reports whether or not a node is visible in the node library
- Dimension.AssociatedFamilyParameter now returns Null when no associated family parameter is found
- Document.ProjectParametersByCategory now has the same outputs as Document.ProjectParameters
- Element.Category+ will now also return the parent category of a subcategory
- Element.Panels will now return embedded walls
- Element.SetWorkset is now compatible with worksets retrieved by archi-lab nodes
- Element.Workset now works for elements from linked models as well
- Family.HostingBehavior will now return Null instead of an empty string in cases where no hosting behaviour is set
- Floor.SlabShapeByPoints and Roof.SlabShapeByPoint can now process multiple floors/roofs
- Level.Views now uses a new API method to determine the associated plan view in Revit 2018 and later
- RevitLinkType.Reload now has an option to specify a new path for the linked model
- SpotElevation.ByPoint (fka SpotElevation.ByFloorPlanAndPoint) now accepts any view (may not work for all view types, though)
- String.MatchRegularExpression has been renamed to String.ContainsRegularExpression in order to differentiate itself clearly from the new String.StartsWithRegularExpression node
- View.Duplicate, View.DuplicateAsDependent and View.DuplicateWithDetailing now all have name inputs

### Bug Fixes:
- All Intersecting Elements of Category By BoundingBox is now properly restricted to 3D views
- RevitFile.BasicFileInfo will now also run in Revit 2016
- Roof.Kind will now correctly evaluate face-based roofs and in-place roofs as well

## 1.31.1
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

###New nodes:

    DetailCurve.FromCurve
    FamilyInstance.ByPointInView

##0.75.26

### Deprecated nodes:
-  All Placed Loadable Family Types of Category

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
-  List.AnyTrue & List.AnyFalse now work well with empty lists, too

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
- PlaceholderSheet.ByNumberAndName now accepts strings or numbers as sheet numbers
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
- List.CountBooleanSequences now counts sequences of true and false at the same time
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

## 0.63.3 
First complete edition for Dynamo 0.6.3