# **This article is still under construction.**

Templates are a simple way to achieve your goal to design an experiments frontend. These templates are a collection of common use cases for experiments such as simple text panels or star rating panels. You'll find a list of currently existing templates below as well as instructions on how you can add them to your experiment. 

### Text answer panel 

![Text answer panel view](https://e179899149428056ffeeb541181912f4f0603ce3.googledrive.com/host/0B66gWNstWFFHNmFocXFfcVI0MnM/textAnswerPanelSite.PNG)

Text answer panels are the most simple but also most common form of answer panels. They consist of some text (in our case a short story) and an input field that is used to type in your answer. In addition to that you can specify some title text (heading) and some short instruction sentence between text and input panel. How that looks like as code is shown below:

```HTML
<text-answer-panel click="RC.nextQuestion" answer="question.answer" content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"></text-answer-panel>
```

This code comprises of the following individual parts:

| element/attribute  | meaning |
| ------------- | ------------- |
| ```<text-answer-panel>...</text-answer-panel>```  | defines the text answer panel itself  |
| ```click="RC.nextQuestion"```  | The click attribute takes a function as an argument. That function is called when a participant completed a question. You should always copy that attribute as it is here. |
| ```answer="question.answer"```  | The answer attribute takes a variable as argument. The participant's answer is stored automatically in that answer. You should copy that attribute as it is here if you don't need a more advanced experiment setup. |
| ```content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"```  | The content attribute takes an object as argument. This object can have 3 entries: <ol><li>heading: Specifies the heading of the panel</li><li>text: specifies the text that is displayed to the participants (i.e. the main content of the panel)</li><li>instructions: specifies the instruction sentence between the text and the input field</li></ol>If one of those entries is not present, it will be considered as empty. |

### Star answer panel 

![Star answer panel view](https://e179899149428056ffeeb541181912f4f0603ce3.googledrive.com/host/0B66gWNstWFFHNmFocXFfcVI0MnM/starAnswerPanelSite.PNG)

Star answer panels are quite similar to text answer panels except that they have a star rating system instead of a text input field. Their main use case is coarse granular rating experiment (e.g. very unlikely/unlikely/likely/very likely). How that looks like as code is shown below:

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
| ```content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"```  | The content attribute takes an object as argument. This object can have 3 entries: <ol><li>heading: Specifies the heading of the panel</li><li>text: specifies the text that is displayed to the participants (i.e. the main content of the panel)</li><li>instructions: specifies the instruction sentence between the text and the input field</li></ol>If one of those entries is not present, it will be considered as empty. |

### Slider answer panel 

![Slider answer panel view](https://e179899149428056ffeeb541181912f4f0603ce3.googledrive.com/host/0B66gWNstWFFHNmFocXFfcVI0MnM/sliderAnswerPanelSite.PNG)

Slider answer panels are quite similar to star answer panels except that they have a slider rating system instead of a star rating. These sliders enable participants make a more fine granular choice compared to the star rating panels. How that looks like as code is shown below:

```HTML
<slider-answer-panel click="RC.nextQuestion" answer="question.answer" content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"></slider-answer-panel>
```

This code comprises of the following individual parts:

| element/attribute  | meaning |
| ------------- | ------------- |
| ```<slider-answer-panel>...</slider-answer-panel>```  | defines the text answer panel itself  |
| ```click="RC.nextQuestion"```  | The click attribute takes a function as an argument. That function is called when a participant completed a question. You should always copy that attribute as it is here. |
| ```answer="question.answer"```  | The answer attribute takes a variable as argument. The participant's answer is stored automatically in that answer. You should copy that attribute as it is here if you don't need a more advanced experiment setup. |
| ```content="{heading : 'HEADING HERE', instructions: 'INSTRUCTIONS HERE', text: question.story}"```  | The content attribute takes an object as argument. This object can have 3 entries: <ol><li>heading: Specifies the heading of the panel</li><li>text: specifies the text that is displayed to the participants (i.e. the main content of the panel)</li><li>instructions: specifies the instruction sentence between the text and the input field</li></ol>If one of those entries is not present, it will be considered as empty. |

