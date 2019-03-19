# Courses

## *[GET]* /

Get all assignments available. You can use the query parameter `lang` to filter on languages.

### Sample response
```json
[{
	"CourseID": number,
	"Name": string, //the name of the course like 'REST api in express.js'
	"Description": string, //the description about the course.
	"Language": string, //the short name of the language like 'js' or 'csharp'
	"Rating": number //the rating of the course
}
...
]
```
## **[GET]** /{id}
Get a single course.

### Sample response
```json
{
	"CourseID": number,
	"Name": string, //the name of the course like 'REST api in express.js'
	"Description": string, //the description about the course.
	"Language": string, //the short name of the language like 'js' or 'csharp'
	"Rating": number, //the rating of the course.

	"FirstQuestion": number //id of the first question to load.
}
```

## **[POST]** /

Create a new course.

### expected body
```json
{
	"Name": string, // the name of the course.
	"Discription": string,
	"Language":string
}
```

## **[PUT]** /{id}

Edit a course.

### expected body
```json
{
	"Name": string?,
	"Discription": string?,
	"Language":string?
}
```


## **[GET]** /recommended

Get all recommended courses.

### Sample response
```json
[{
	"CourseID": number,
	"Name": string, //the name of the course like 'REST api in express.js'
	"Description": string, //the description about the course.
	"Language": string, //the short name of the language like 'js' or 'csharp'
	"Rating": number //the rating of the course
}
...
]
```