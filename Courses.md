# Courses

## *[GET]* /

Get all assignments available. You can use the query parameter `lang` to filter on languages.

### Sample response
```js
[{
	"CourseID": 0,
	"Name": "Node.js REST API", //the name of the course
	"Description": "Learn the basics about Node.js and express.js", //the description about the course.
	"Language": "JS", //the short name of the language like 'js' or 'csharp'
	"Rating": 1559, //the rating of the course
        "Difficulty": 0, //a number between 0 and 4
}
...
]
```
## **[GET]** /{id}
Get a single course.

### Sample response
```js
{
	"CourseID": 0,
	"Name": "Node.js REST API", //the name of the course like 'REST api in express.js'
	"Description": "Learn the basics about Node.js and express.js", //the description about the course.
	"Language": "JS", //the short name of the language like 'js' or 'csharp'
	"Rating": 1559, //the rating of the course
        "Difficulty": 0, //a number between 0 and 4

	"FirstQuestion": 1 //id of the first question to load.
}
```

## **[POST]** /

Create a new course.

### expected body
```js
{
	"Name": "Node.JS", // the name of the course.
	"Description": "Learn the basics about node.js",
	"Language":"JS",
        "Difficulty":1
}
```

## **[PUT]** /{id}

Edit a course.

### expected body
```js
{
	"Name": "Node.JS",
	"Description": "Learn the basics about node.js",
	"Language":"JS",
        "Difficulty": 1
}
```


## **[GET]** /recommended

Get all recommended courses.

### Sample response
```js
[{
	"CourseID": 0,
	"Name": "Node.js REST API", //the name of the course
	"Description": "Learn the basics about Node.js and express.js", //the description about the course.
	"Language": "JS", //the short name of the language like 'js' or 'csharp'
	"Rating": 1559, //the rating of the course
        "Difficulty": 3, //a number between 0 and 4
}
...
]
```