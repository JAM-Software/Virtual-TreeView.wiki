These breaking changes are a result of pull request [#1041](https://github.com/JAM-Software/Virtual-TreeView/issues/1041):

* Simple types, enums and constants have been extracted to the unit `VirtualTrees.Types`. In case you get a compiler error `undeclared identifier`, it is usually sufficient to **add the unit `VirtualTrees.Types` to the uses** clause. This breaking change will be frequently encountered.
* The property `TVTHeader.Treeview` is now of type `TCustomControl`, you need to cast it e.g. like `TVirtualStringTree(Header.TreeView)` in case you get an `undeclared identifier` compiler error in this context.
* The property `TVirtualTreeColumns.Header` is now of type `TPersistent`, you need to cast it e.g. like `TVTHeader(Column.Header)`.
* The control `TVirtualDrawTree` has been extracted to its own unit `VirtualTrees.DrawTree`. In case you get a compiler error `undeclared identifier TVirtualDrawTree` add the unit `VirtualTrees.DrawTree` to the uses clause in the interface section.
* `TVTHeaderAddPopupItemEvent` sender parameter changed to `TObject` (due to circular references).
* `TVTHeaderPopup`: `TColumnChangeEvent` `Sender` parameter changed to `TObject`.