---
id: litvis

narrative-schemas:
  - ../../lectures/narrative-schemas/teaching.yml

elm:
  dependencies:
    gicentre/elm-vegalite: latest
    gicentre/tidy: latest
---

@import "../../lectures/css/datavis.less"

```elm {l=hidden}
import Tidy exposing (..)
import VegaLite exposing (..)
```

<!-- Everything above this line should probably be left untouched. -->

# Session 6: Practical Exercises

{(task|}

Use this document as a place to add your answers to the week's practical exercises.

{|task)}

``` elm {l}
crime : Data
crime = dataFromUrl "https://gicentre.github.io/data/westMidlands/westMidsCrimesShort.tsv" []

```

``` elm {l}

crimeColours =
    categoricalDomainMap
        [ 
        ( "Drugs", "rgb(81,157,62)" )
        , ( "Vehicle crime", "rgb(141,106,184)" )
        , ( "Anti-social behaviour", "rgb(59,118,175)" )
        
        , ( "Burglary", "rgb(255, 165, 0)" )
        ]
```


```elm {l v interactive highlight=[12-21,25]}
rangeFilterExample : Spec
rangeFilterExample =
    let
        enc =
            encoding
              << position X [ pName "month", pTemporal, pAxis [ axFormat "%b" ] ]
              << position Y [ pName "reportedCrimes", pQuant, pAggregate opSum ]
             << color [ mName "crimeType", mScale crimeColours ]

        ps =
            params
                << param "minSlider"
                    [ paSelect sePoint []
                    , paValue (dataObject [ ( "minReported", num 0 ) ])
                    , paBind (ipRange [ inName "Min", inMax 195 ])
                    ]
                << param "maxSlider"
                    [ paSelect sePoint []
                    , paValue (dataObject [ ( "maxReported", num 400 ) ])
                    , paBind (ipRange [ inName "Max", inMin 1, inMax 400 ])
                    ]

        trans =
            transform
                << filter (fiExpr "year(datum.month) == 2014")
                << filter (fiExpr "datum.reportedCrimes >= minSlider_minReported && maxSlider_maxReported >= datum.reportedCrimes")
    in
    toVegaLite [ width 700, crime, trans [], ps [], enc [], line[] ]
```

This represenatation shows the reportedcrimes in the year 2014 from the dataset. . Max and Min values on the slider have been set in relevance to the dataset, as if the min value was set to above 195, there would be no data to represent, therfore an empty chart.Moving the minimum slider higher creates a really interesting animation, which emphasises the change to the end-user.