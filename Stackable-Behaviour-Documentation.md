# Template
```
{
    "ModStackableComponent": {
                                "SingleUnitTextId" : "GAMEPLAY_HotCocoaBoxStackSingle",
                                "MultipleUnitTextId" : "GAMEPLAY_HotCocoaBoxStackMultiple",
                                "StackSprite" : "",
                                "UnitsPerItem" : 8
                             }
}
```

# Parameters

> Note: cannot be used without a [[Component|Basic Information about Components]].

## SingleUnitTextId
*string*<br/>
Localization key to be used for stacks with only one item. E.g. '2 arrows'.

## MultipleUnitTextId
*string*<br/>
Localization key to be used for stacks with multiple items. E.g. '2 arrows'.

## StackSprite
*string*<br/>
An optional sprite name (from a UIAtlas) that will be add to the stack. Not tested

## UnitsPerItem
*int*<br/>
The units each item contains. For example, Coffee tins and Herbal Tea boxes each have 5 units.