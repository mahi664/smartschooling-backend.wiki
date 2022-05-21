# 1. Add new student :
This API is for adding new student to the system. It will just save some basic details about student and not all advance details. 
* URL : /student
* method : POST
* request body :
```json 
{
    "genRegNo": 1,
    "bookNo": 1,
    "admissionStd": "LKG",
    "admissionDate": "2022-05-22",
    "academicYear" : "AY-2021-22",
    "prevSchool": "My Prev School",
    "firstName": "first name",
    "middleName": "middle name",
    "lastName": "last name",
    "adharNumber": "adhar number",
    "birthDate": "1998-05-22",
    "gender": "Male",
    "religion": "religion",
    "caste": "caste",
    "nationality": "nationality",
    "mobileNumber": "9999999999",
    "email": "test@g.com",
    "address": "address",
    "transportOpted": true,
    "route": "Ghotan-Khanapur"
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