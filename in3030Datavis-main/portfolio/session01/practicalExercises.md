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

# Session 1: Practical Exercises

{(task|}

Use this document as a place to add your answers to the week's practical exercises.

{|task)}

## Q.2 Datavis Evaluation

Chosen: Inside the Confusing World of Women’s Clothing Sizes

1) The chosen complex dataset has been represented in a way which signals towards what the data illustrates without any background knowledge. Without prior reading or knowledge of the description, having the body shapes actually drawn makes it clear from an initial glance what the data revolves around.

2) Connections are made through the clear line through the middle of the data visualisation, highlighting the 'medium' of the data. They're also made through the highlighting of the illustrations, displaying what the individuals' measurements would equate to in each brand.

Comparisions are clearly made using the positioning of each illustrated body. Their positions indicate the measurements which each brand associates to their size, with Cotton On's medium being near-identical to Uniqlo's XL.

3) There are interactive elements throughout the article, with the measurement UI having the most effect. This allows the end user to input their own measurements in order to check their own size. This brings the user a step closer towards what the visualisation is advocating, as it creates a sense of personal feel. As well as this, there are several transitions that keep the user engaged, ranging from the clothes being fitted onto the draw maenquin as well as being able to move along the original data visualisation.

4) In terms of a visual narrative, there are several elements which support the construction of knowledge. Firstly, the line in the middle creates a baseline, allowing the reader to make comparisons between the average measurements and their own. Next, there are several drawn illustrations which are accompanied by key statistics, with key points being in bold lettering. This conveys to the reader what the illustrator finds especially significant, as well as what may need to be prioritised regarding the issue at hand. Lastly, there's also a more purely informative illustration, with wearers' sizes being strictly classified into each size range, therefore once more allowing the reader to compare with their own.

5) An aesthetic response is more than achieved throughout the visualisation of the data. Through clever transitions along with interactive data illustrations and different colouring, the overall visualisation certainly generates an aesthetic response.



## Q.3 Bicycle Hires Visualization

```elm {l v}

bikehireBarchart : Spec
bikehireBarchart =
    let
        data =
            dataFromUrl "https://gicentre.github.io/data/bicycleHiresLondon.csv"

        enc =
            encoding
                << position X [ pName "Month", pTemporal ]
                << position Y [ pName "NumberOfHires", pQuant ]
    in
    toVegaLite [ width 640, data [], enc [], bar [] ]
```

The visualisation shows the number of bike hire which occurs through each year from mid 2010 to the current (2026). The clearest observation which can be made is that during the summer of each year, bike hires increase. Several factors may be the primary contributor, ranging from teenagers being on summer break to more tourists visiting during this time period. We can also see a rather sharp decrease from 2022 to the current in terms of numbber of bikes hired. This could also be due to several reasons such as harsher regulations on e-bike companies or other means of transport becoming more popular.

## Q.4 Creating a Scatterplot

```elm {l v}

bikehireCirclechart : Spec
bikehireCirclechart =
    let
        data =
            dataFromUrl "https://gicentre.github.io/data/bicycleHiresLondon.csv"

        enc =
            encoding
                << position X [ pName "NumberOfHires", pQuant ]
                << position Y [ pName "AvHireTime", pQuant ]
    in
    toVegaLite [ width 640, data [], enc [], circle [] ]
```

## Q.5 Data Challenge

```elm {l v}

voteChart : Spec
voteChart =
    let
        data =
            dataFromUrl "https://gicentre.github.io/data/euPolls3.json"

        enc =
            encoding
                << position X [ pName "Date", pTemporal ]
                << position Y [ pName "Percent", pQuant ]
                << color [ mName "Answer", mNominal ]
                
    in
    toVegaLite [ width 640, data [], enc [], line [] ]
```
I've gone with the above line chart as my chosen visualtion, with the date and percentage being chosen for the Y and X axis to clearly demonstrate the behavior change towards voting throughout the time period. Alongside that, it's evident that the line chart becomes denser near the end, highlighting that more polls we conducted. The line visualiation also helps create almost a dramatic effect, as demonstrated in October 2021 when the sharp downwards line hints to a big change in mindset. From the near constant raise, we can see that votes for 'join' steadily increased over the sample year.

## Q.6 Design Challenge



![my design sketch](ex1.jpeg)

Chosen to elude the percentage of votes where there wasn't an answer/didn't choose in order to create a cleaner visual representation and highlight the contrast between the two most important factors.
