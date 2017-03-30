(Page still under construction)

Templates are a simple way to achieve your goal to design an experiment's front end. The templates that are available in LingoTurk are a collection of common use cases for experiments such as simple text panels or star rating panels. First, we present a list of currently existing templates. After this list, you will find instructions on how you can use/adapt these templates for your experiment. 

Templates that are available at the moment:

* _DiscourseConnectives_: participants are asked to read a text and drag and drop connectives relating to the text into three boxes: 'not relevant', 'valid connective', 'can't decide'.
* _NewDiscourseConnectives_: participants are asked to drag and drop a connective into a box between sentences.
* _ElicitingParaphrases_: participants are asked to rewrite a text in their own words in a box that's presented below the text.
* _LinkingV1_: participants are asked to link text in boxes on the left to text in boxes on the right.
* _LinkingV2_: participants are asked to link text in boxes on the left to text in boxes on the right.
* _PictureNaming_: participants are asked to read text and look at a picture, and then describe that picture.
* _Plausibility_: participants are asked to rate the plausibility of a text on a scale of 1 to 5.
* _Rephrasing_: participants are asked to read a text and then determine whether a paraphrase of that text is accurate (yes/no question).
* _SentenceCompletion_: participants are asked to read a sentence and complete it.
* _StoryCompletion_: participants are asked to read a story and complete it with two sentences.

Now let's move on to different types of 'answers' that LingoTurk supports, e.g. a text answer panel or a slider answer panel. We're going to describe what these answer types look like and how you can modify them (e.g., fill in an instruction or the relevant question that you want to ask your participants). If you want to use any of these answer types, you can copy the code that is provided for every type, and insert it in this file:
> lingoturk/app/views/ExperimentRendering/YourExperiment/YourExperiment_render.scala.htm

**(tba.)**

### Text answer panel 

![Text answer panel view](https://github.com/FlorianPusse/Lingoturk/blob/master/docs/images/wiki/textAnswerPanelSite.PNG)

Text answer panels are the most simple but also most common form of answer panels. They consist of some text (in our case a short story) and an input field that is used to type in your answer. In addition to that, you can specify a title text (heading) and a short instruction sentence between the text and the input panel. What that looks like as code is shown below:

```HTML
<text-answer-panel click="RC.nextQuestion" answer="question.answer" content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"></text-answer-panel>
```

This code comprises of the following individual parts:

| element/attribute  | meaning |
| ------------- | ------------- |
| ```<text-answer-panel>...</text-answer-panel>```  | defines the text answer panel itself  |
| ```click="RC.nextQuestion"```  | The click attribute takes a function as an argument. That function is called when a participant completed a question. You should always copy that attribute as it is here. |
| ```answer="question.answer"```  | The answer attribute takes a variable as argument. The participant's answer is stored automatically in that answer. You should copy that attribute as it is here if you don't need a more advanced experiment setup. |
| ```content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"```  | The content attribute takes an object as argument. This object can have 3 entries: <ol><li>heading: Specifies the heading of the panel</li><li>instructions: specifies the instruction sentence between the text and the input field</li><li>text: specifies the text that is displayed to the participants (i.e. the main content of the panel)</li></ol>If one of those entries is not present, it will be considered to be empty. |

### Star answer panel 

![Star answer panel view](https://github.com/FlorianPusse/Lingoturk/blob/master/docs/images/wiki/starAnswerPanelSite.PNG)

Star answer panels are quite similar to text answer panels except that they have a star rating system instead of a text input field. Their main use case is coarse-grained rating experiment (e.g. very unlikely/unlikely/likely/very likely). What that looks like as code is shown below:

```HTML
<star-answer-panel click="RC.nextQuestion" answer="question.answer" max-stars="4" content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"></star-answer-panel>
```

This code comprises of the following individual parts:

| element/attribute  | meaning |
| ------------- | ------------- |
| ```<star-answer-panel>...</star-answer-panel>```  | defines the star answer panel itself  |
| ```click="RC.nextQuestion"```  | The click attribute takes a function as an argument. That function is called when a participant completed a question. You should always copy that attribute as it is here. |
| ```answer="question.answer"```  | The answer attribute takes a variable as argument. The participant's answer is stored automatically in that answer. You should copy that attribute as it is here if you don't need a more advanced experiment setup. |
| ```max-stars="<nr>"``` | the max-stars attribute takes an integer ```<nr>``` that specifies the number of stars in the panel |
| ```content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"```  | The content attribute takes an object as argument. This object can have 3 entries: <ol><li>heading: Specifies the heading of the panel</li><li>instructions: specifies the instruction sentence between the text and the input field</li><li>text: specifies the text that is displayed to the participants (i.e. the main content of the panel)</li></ol>If one of those entries is not present, it will be considered as empty. |

### Slider answer panel 

![Slider answer panel view](https://github.com/FlorianPusse/Lingoturk/blob/master/docs/images/wiki/sliderAnswerPanelSite.PNG)

Slider answer panels are quite similar to star answer panels except that they have a slider rating system instead of a star rating. These sliders enable participants make a more fine-grained choice compared to the star rating panels. What that looks like as code is shown below:

```HTML
<slider-answer-panel click="RC.nextQuestion" answer="question.answer" content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"></slider-answer-panel>
```

This code comprises of the following individual parts:

| element/attribute  | meaning |
| ------------- | ------------- |
| ```<slider-answer-panel>...</slider-answer-panel>```  | defines the text answer panel itself  |
| ```click="RC.nextQuestion"```  | The click attribute takes a function as an argument. That function is called when a participant completed a question. You should always copy that attribute as it is here. |
| ```answer="question.answer"```  | The answer attribute takes a variable as argument. The participant's answer is stored automatically in that answer. You should copy that attribute as it is here if you don't need a more advanced experiment setup. |
| ```content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"```  | The content attribute takes an object as argument. This object can have 3 entries: <ol><li>heading: Specifies the heading of the panel</li><li>instructions: specifies the instruction sentence between the text and the input field</li><li>text: specifies the text that is displayed to the participants (i.e. the main content of the panel)</li></ol>If one of those entries is not present, it will be considered as empty. |