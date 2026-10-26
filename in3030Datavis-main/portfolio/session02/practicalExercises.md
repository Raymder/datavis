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

# Session 2: Practical Exercises

{(task|}

Use this document as a place to add your answers to the week's practical exercises.

{|task)}

{(task|}

What is a good number of design alternatives to emerge from an initial brainstorming exercise? Why do you think this i+6-*
9/+86-*s the case?

To what extent do you agree with Corum's statement that "the goal of the design process is to find a clear thought and then show it."?

To what extent do you agree with Corum's statement that "visualization is not counting" and that it should only "find and show meaningful patterns"?

Where do Corum's goals fit into Bloom's taxonomies described above?

{|task)}

It's important to have several options while at the same time ensuring that the date visualiser doesn't feel overwhelmed by possibilities. Because of this, up to 5 would be sensible.

Quite strongly. The data visualiser's main task is to portray a though/message that may have been harder to find with the raw data sample. The thought doesn't necessarily have to be clear, i.e it may be one that leads to other thoughts, however it's important to illustrate in a way that demonstrates it to the viewer.

I certainly agree that it's not counting, however the word 'only' is too restrictive. While the large majority of visualisation would be for finding and showing meaningful patters, there may be instances where a form of visualisation where counting is emphasised portrays a message.

Corum's goals fit more towards the Affective pyramid, with the desire to convey a message revolving around creating, or rather imposing an affect.'Value, Repond and Perceive' are the 3 most relevant.

{(task|}

Task
As an example, consider Sara Weber's train delay scarf.

Train Delay Scarf Photo: Sara Weber / Twitter

Is this a data visualization? What elements of it embrace data humanism and feminist data visualization?

{|task)}

The scarf is certainly a data visualisation. It takes a data set, in this case the number of minutes the train was delayed over a time frame (2018, 1 year), and visualises it using colour coding and different size blocks.
For elements of data humanism, the scarf itself is a great example. Rather than a template such as a bar or pie chart, the handmade effort into knitting the scarf each day portrays the frustration of the delays. Instead of numbers on a page, the scarf almost translates the emotion of the person who was frustrated by the train delays.
Regarding feminist data visualisation, the above links closely. The emotion behind the visualisation is one of the core principles. By choosing the scarf to visualise, it shares the frustration with the viewer.As well as this, it acknowledges the effort which the visualiser put in towards gathering and visualising the data. Each knitted thread represents part of their journey throughout the year, almost allowing the viewer to join.

{(task|}

Can the approach represented by Lupi and Posavec in Dear Data be reconciled with Corum's assertion that "visualization is not counting"? Apart from the subject matter how does personal visualization differ from other forms of data visualization?

{|task)}

It certainly can. Answering both questions, a key abstraction is the complete lack of statistics on the page. There's no X or Y label, no overall count of the number of doors entered. This makes the viewer focus more on the actually illustration and what it represents, rather than the stastical facts behind it.

{(task|}

Identify the "data ink" and "non-data ink" in the graphics above. Would you consider any of it "chart junk" ? Why do you think some data visualizations include chart-junk?

{|task)}

Data ink would include the numbers used for the percentages of main health risk to food along with the outline of the pie chart.

Non-date ink would include the drawing of the kiwi and orange on top of the pie chart-style illustration as well as the colouring for the bars and background.

From Tufte's point of view, the kiwi and orange illustrations would definetely be considered 'chart junk'. This could have been represented as a simple pie chart rather than the fruit representation.

{(task|}

What is the lie factor of the following visualization produced by the BBC?

BBC Migration graphic

{|task)}

The difference in circle size implies the number is far larger than the 40-50 range, when in reality it could be 81 at it's smallest.

{(task|}

Consider this description of an accessible chart makeover and an implementation as 'accessible heat lane chart' in the bars.md document in your github gallery folder. To what extent is it influenced by Tufte's minimalism principles and to what extent does it differ?

{|task)}

Influence : The meaning behind the visualisation is very clear from the initial glance. Rather than a more creative design (the scarf visualisation being a great example), the template emphasises the focus on data while eliminating/minimising chartjunk. Furthermore, the minimalist axis also takes influence from Tufte, again focusing on the data.

Differ: The colour add non-data ink, not just in the actually chart illiustration but also the colour code on the right hand side. The colour along with height represents double representation for the same metric, creating unnecessary ink.

### 2) Submitted in seperate MD file due to formatting issues

### 3. _Creativity Challenge:_ Hand Drawn Personal Visualization Sketch

![Good discussion topic](https://img.shields.io/badge/Good%20discussion%20topic-blue.svg)

Following the principles of data humanism, try logging some personal data (can be anything ranging from time spent outside, to a food diary, to communications with others) and sketching a hand drawn design. Take a photo of it and embed it in your `practicalExercises.md` litvis document (in session02 of your portfolio) with a brief explanation of what you have visualized and a brief reflection on the process of constructing and viewing the visualization.

Share your sketch by posting a photo of it and brief explanation on Slack.

![alt text](mySketch.png)


The above demonstrates how much time I spend studing each day on a weekly basis.
I chose a laptop screen and a loading bar to follow the principles of data humanism. Every student or even person can relate to using a laptop for work purposes.
If I was to make changes for future iterations, I would shorten the loading bar closer to the actual time spent each day in order to create proportions and minimalise the illustrations slightly. 
While coming up with ideas, I was initially thinking of items associated with studying. Sat in the library I looked around, then looked at my laptop pondering. That's when I realised, the answer was sat right in front of me.