# 1. Add new student
This API is for adding new student to the system. It will just save some basic details about student and not all advance details. 
* URL : /students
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

***
# 2. Get student List
This is a GET API for retrieving student list from the system. It will just fetch basic details about student and not all advance details. 
* URL : /students?page=1&size=5 , /students?page=1  , /students?size=5  , /students?filter=data&page=1&size=5
* method : GET
* request body :
```json
{
	"class" : "LKG",
	"transportOpted" : "Y",
	"gender" : "male",
	"caster" : "string",
	"quickSearchText" : "string"
}
```
* response body : 
```json
{
	"genRegNo" : 1,
	"classDet" : {
		"id" : 1,
		"name" : "class name"
	},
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
	"transportOpted" : boolean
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
				
			}
		],
		"totalItems" : 10,
		"totalPages" : 3,
		"currentPage" : 1
	},
	"error" : null
}
```
* response body with error:
```json
{
	"success" : null,
	"error" : {
		"errorCode" : "404",
		"errorMessage" : "Record not found",
		"errorMessages" : []
	}
}
```
***
# 3. Get student Data for Reg No
This is a GET API for retrieving student data for regNo. 
* URL : /students/general-register/{regNo}
* method : GET
* response body : 
```json
{
	"studentId" : 1,
	"genRegNo" : 1,
	"bookNo" : 1,
	"admissionStd" : "LKG",
	"admissionDate" : "2022-05-31",
	"academicYear" : "AY-2021-22",
	"prevSchool" : "Test School",
	"firstName" : "first name",
	"middleName" : "middle name",
	"lastName" : "last name",
	"adharNumber" : "adhar number",
	"mobileNumber" : "9999999999",
	"email" : "test@g.com",
	"alternateMobile" : "9999999999",
	"addredd" : "address",
	"birthDate" : yyyy-MM-dd,
	"gender" : male,
	"religion" : "religion",
	"caste" : "caste",
	"nationality" : "nationality",
	"transportOpted" : boolean,
	"route" : "routeId"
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
				
			}
		],
		"totalItems" : 10,
		"totalPages" : 3,
		"currentPage" : 1
	},
	"error" : null
}
```
* response body with error:
```json
{
	"success" : null,
	"error" : {
		"errorCode" : "404",
		"errorMessage" : "Record not found",
		"errorMessages" : []
	}
}
```
***
# 4. Import students using file upload
This is a POST API for importing students using file upload
* URL : /students/import
* method : POST
* response body : 
```json
[{
	"studentId" : 1,
	"genRegNo" : 1,
	"bookNo" : 1,
        "firstName" : "first name",
	"middleName" : "middle name",
	"lastName" : "last name",
	"adharNumber" : "adhar number",
        "birthDate" : yyyy-MM-dd,
        "gender" : male,
	"religion" : "religion",
	"caste" : "caste",
	"nationality" : "nationality",
        "mobileNumber" : "9999999999",
	"email" : "test@g.com",
	"alternateMobile" : "9999999999",
        "address" : "address",
	"admissionStd" : "LKG",
	"admissionDate" : "2022-05-31",
	"academicYear" : "AY-2021-22",
	"prevSchool" : "Test School",
	"transportOpted" : boolean,
	"route" : "routeId"
}]
```

* response body with success:
```json
{
	"success" : {
		"successCode" : "200",
		"successMessage" : "String",
		"data" : [
			{
				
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
		"errorCode" : "404",
		"errorMessage" : "Record not found",
		"errorMessages" : []
	}
}
```