---
follows: imdbRoot
---
```elm {l v}

histogramRed : Spec
histogramRed =
    let
        enc =
            encoding
                << position X [ pName "IMDB Rating", pBin [] ]
                << position Y [ pAggregate opCount ]
               
    in
    toVegaLite [ data, enc [], bar [] ]
```

The above bar chart follows certain Tufte principles.
Main change being that the colour has been removed from the visualisation.
This removes non-data ink, from both the actual illustration on the bar charts as well as the colour code on the right hand side.
Both of these, could be argued, remove focus from the actual data. 


Below is another example, however here the visualisation has been stripped of all labels. While this follows Tufte's principles more intensely, it makes it impossible to understand the visualisation without having knowledge of the raw data set.


```elm {l v siding highlight=[6,9,10,11,13]}

histogramTuf : Spec
histogramTuf =
    let
        cfg =
            configure
                << configuration (coView [ vicoStroke Nothing ])
        enc =
            encoding
                << position X [ pName "IMDB Rating", pBin [], pAxis[axTitle "", axLabels False, axDomain False, axTicks False] ]
                << position Y [ pAggregate opCount, pAxis[axTitle "", axLabels False, axDomain False, axTicks False] ]
               
    in
    toVegaLite [ cfg[], data, enc [], bar [] ]
```