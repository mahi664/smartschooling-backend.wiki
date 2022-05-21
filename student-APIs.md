# 1. Add new student :
This API is for adding new student to the system. It will just save some basic details about student and not all advance details. 
* URL : /student
* method : POST
* request body :
```json 
{
	"genRegNo" : 1,
	"bookNo" : 1,
	"admissionStd" : 1,	//classId
	"admissionDate" : yyyy-MM-dd,
	"prevSchool" : "School name",
	"firstName" : "first name",
	"middleName" : "middle name",
	"lastName" : "last name",
	"adharNumber" : "adhar number",
	"birthDate" : yyyy-MM-dd,
	"gender" : male,
	"religion" : "religion",
	"caste" : "caste",
	"nationality" : "nationality",
	"mobile" : "9999999999",
	"email" : "test@g.com",
	"addredd" : "address",
	"transportOpted" : boolean,
	"route" : routeId,
}
```

* response body with success:
```json
{
	"success" : {
		"successCode" : "200",
		"successMessage" : "String",
		"data" : [
			{
				newly added student object
			}
		]
	},
	"error" : null
}
```

* response body with error:
```json
{
	"success" : null,
	"error" : {
		"errorCode" : "ERRORCODE",
		"errorMessage" : null,
		"errorMessages" : []
	}
}
```