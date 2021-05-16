# Breaking changes in upcoming release

* Simple types, enums and constants have been extracted to the unit `VirtualTrees.Types`. In case you get a compiler error `undeclared identifier`, it is usually sufficient to **add the unit `VirtualTrees.Types` to the uses** clause.
* The property `TVTHeader.Treeview` is no longer strongly typed, you need to cast it e.g. to `TVirtualStringTree`.