# Question

## **[GET]** /{ID}

Get the question by id, you should recieve the question id from a course object.

### Sample responses
```js
//a question
{
	"Question": "What means `const` in javascript?",

	"Type": "Question",

	"Answers": [
		{
			"value": "constant",
			"GotoQuestion": 4
		},
		{
			"value": "constance",
			"explanation": "this answer is wrong because: ..."

		},
		{
			"value": "constantia",
			"explanation": "this answer is wrong because: ..."
		},
		{
			"value": "constraint",
			"explanation": "this answer is wrong because: ..."
		}
	],
}
```
```js
//a code assignment
{
	"Question": "Finish this code",

	"Type": "Code",
	"Template": "let a = 4;\nlet b = 5;\n//add a and b and log the result to the console:\nconsole.log();",

	"CorrectOutput": [
           {
              "type": "log",
              "line": "5"
}
],

	"NextQuestion": 5
}
```

```js
//a question with multiple correct answers
{
	"Question": "What means `const` in javascript?",

	"Type": "Question",

	"Answers": [
		{
			"value": "constant",
			"GotoQuestion": 6
		},
		{
			"value": "constance".
			"GotoQuestion": 7
		},
		{
			"value": "constantia",
			"explanation": "this answer is wrong because: ..."
		},
		{
			"value": "constraint",
			"EndCourse":true
		}
	],
}
```
If an answer with `EndCourse` is selected and its value is true the course is done.

## **[GET]** /?course=
Request all questions of a course. not very handy because of the treebased structure but it exist for future plans.

### Sample response
```js
[
	{
	    "Question": "What means `const` in javascript?",

	    "Type": "Question",
        ...
	}
]
```
## **[POST]** /{course id}
Put a question in the specific course id.

### Sample request
```js
[
    {
	    "Question": "What means `const` in javascript?",

	    "Type": "Question",
        ...
    }
]
```
or if you want to upload one question:

```js
{
	    "Question": "What means `const` in javascript?",

	    "Type": "Question",
        ...
}
```

## **[PUT]** /{id}
Edit a question.

### Sample request
```js
{
	    "Question": "What means `const` in javascript?",

	    "Type": "Question",
        ...
}
```