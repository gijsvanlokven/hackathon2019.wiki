# Courses

## *[GET]* /

Get all assignments available. You can use the query parameter `lang` to filter on languages.

### Sample response
```json
[{
	"CourseID": 0,
	"Name": "Node.js REST API", //the name of the course
	"Description": "Learn the basics about Node.js and express.js", //the description about the course.
	"Language": "JS", //the short name of the language like 'js' or 'csharp'
	"Rating": 1559 //the rating of the course
}
...
]
```
## **[GET]** /{id}
Get a single course.

### Sample response
```json
{
	"CourseID": 0,
	"Name": "Node.js REST API", //the name of the course like 'REST api in express.js'
	"Description": "Learn the basics about Node.js and express.js", //the description about the course.
	"Language": "JS", //the short name of the language like 'js' or 'csharp'
	"Rating": 1559, //the rating of the course.

	"FirstQuestion": 1 //id of the first question to load.
}
```

## **[POST]** /

Create a new course.

### expected body
```json
{
	"Name": "Node.JS", // the name of the course.
	"Discription": "Learn the basics about node.js",
	"Language":"JS"
}
```

## **[PUT]** /{id}

Edit a course.

### expected body
```json
{
	"Name": "Node.JS",
	"Discription": "Learn the basics about node.js",
	"Language":"JS"
}
```


## **[GET]** /recommended

Get all recommended courses.

### Sample response
```json
[{
	"CourseID": 0,
	"Name": "Node.js REST API", //the name of the course
	"Description": "Learn the basics about Node.js and express.js", //the description about the course.
	"Language": "JS", //the short name of the language like 'js' or 'csharp'
	"Rating": 1559 //the rating of the course
}
...
]
```