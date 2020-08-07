A list of assumptions made in the project.



## On registering a patient

* When registering a temporary patient, a [registrationPeriod](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_register_a_patient.html) is required detailing a start and end [period](http://hl7.org/fhir/stu3/datatypes.html#period). 
* The GP Connect documentation provides no information on how the end of the registrationPeriod is derived. However, the NHS [website](https://www.nhs.uk/common-health-questions/nhs-services-and-treatments/how-do-i-register-as-a-temporary-resident-with-a-gp/) states the maximum period of registration for a temporary patient is 3 months. 
* We do this by calculating the end date of the registrationPeriod as 3 months from the start date.

## On searching for a patient:

* To validate an NHS Number, an adjustment was made to the checked number validation method provided in the following [file](https://github.com/health-and-care-developer-network/health-and-care-developer-network/blob/master/source/number/number/uk/nhs/hdn/number/NhsNumber.java)

## Retrieving a resource with no specified parameters: 

* In a situation where, given no identifiers, a GET request is made to a resource’s endpoint ( i.e.  `{{base url}}/Patient/` and  `{{base url}}/Practitioner/`), we assume an Operation outcome is returned specifying the absence of an identifier.


