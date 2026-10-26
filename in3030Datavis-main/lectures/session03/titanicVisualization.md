---
id: litvis
follows: titanicData
---

@import "../css/datavis.less"

```elm {l=hidden}
fmColours =
    categoricalDomainMap [ ( "female", "rgb(180,90,90)" ), ( "male", "rgb(100,130,170)" ) ]
```

## Passengers who died

Gender and ticket class comparison:

```elm {l v}
barsByClass : Spec
barsByClass =
    let
        data =
            dataFromColumns []
                << dataColumn "pclass" (numColumn "pclass" deathsTable |> nums)
                << dataColumn "sex" (strColumn "sex" deathsTable |> strs)

        enc =
            encoding
                << position X
                    [ pName "pclass"
                    , pAxis [ axTitle "Passenger class", axLabelAngle 0, axTicks False ]
                    ]
                << position Y [ pAggregate opCount, pTitle "Number of deaths" ]
                << color [ mName "sex", mScale fmColours, mTitle "" ]
    in
    toVegaLite [ width 180, data [], enc [], bar [] ]
```

Gender and age profile:

```elm {l v}
barsByAge : Spec
barsByAge =
    let
        data =
            dataFromColumns []
                << dataColumn "age" (numColumn "age" deathsTable |> nums)
                << dataColumn "sex" (strColumn "sex" deathsTable |> strs)

        enc =
            encoding
                << position X [ pName "age", pOrdinal, pBin [ biStep 5 ] ]
                << position Y [ pAggregate opCount, pTitle "Number of deaths" ]
                << color [ mName "sex", mScale fmColours, mTitle "" ]
    in
    toVegaLite [ width 300, data [], enc [], bar [] ]
```