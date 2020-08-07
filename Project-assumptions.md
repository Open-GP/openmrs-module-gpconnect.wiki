A list of assumptions made in the project.



## On registering a patient

* When registering a temporary patient, a [registrationPeriod](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_register_a_patient.html) is required detailing a start and end [period](http://hl7.org/fhir/stu3/datatypes.html#period). 
* The GP Connect documentation provides no information on how the end of the registrationPeriod is derived. However, the NHS [website](https://www.nhs.uk/common-health-questions/nhs-services-and-treatments/how-do-i-register-as-a-temporary-resident-with-a-gp/) states the maximum period of registration for a temporary patient is 3 months. 
* We do this by calculating the end date of the registrationPeriod as 3 months from the start date.

## On searching for a patient:

* To validate an NHS Number, an adjustment was made to the checked number validation method provided in the following [file](https://github.com/health-and-care-developer-network/health-and-care-developer-network/blob/b2aa716d741de2095c651b51b82b0dc79b66a5e2/source/number/number/uk/nhs/hdn/number/NhsNumberExtractingCheckDigitCalculator.java)

## Retrieving a resource with no specified parameters: 

* In a situation where, given no identifiers, a GET request is made to a resource’s endpoint ( i.e.  `{{base url}}/Patient/` and  `{{base url}}/Practitioner/`), we assume an Operation outcome is returned specifying the absence of an identifier.

## Inconsistencies 

***
> In the case of ambiguity, we generally rely on the GP Connect [feature tests](https://github.com/Open-GP/gpconnect-provider-testing) as the source of truth. Below are instances of such discrepancies.

| Feature 	| Story link 	| Notes from feature test 	| Notes from documentation 	| Conclusion 	|
|-	|-	|-	|-	|-	|
| Return SDS role profile ID when reading and searching a practitioner 	| [Link](https://trello.com/c/fvpwKCcv/38-add-sds-role-profile-identifier-field-to-practitioner) 	| FocusedTests/PractitionerRead.feature, ln 21  And the Practitioner SDS Role Profile Identifier should be valid for `<numberOfRoleIdentifiers>` Role Profile Identifiers 	| Response body contains SDS-user-id but no SDS-role-profile-id in [documentation](https://developer.nhs.uk/apis/gpconnect-1-2-2/foundations_use_case_read_a_practitioner.html) and [swagger](http://orange.testlab.nhs.uk/swagger-v1-appointments.html)   However, role profile is referred to [here](https://developer.nhs.uk/apis/spine-core/build_directory.html) but not in a particularly useful way in terms of implementation 	| In this case, we retain the feature tests as the source of truth 	|
| Register a patient 	| [Link](https://trello.com/c/24q8vkWc/11-register-a-patient)	|   FocusedTests/RegisterPatientSteps.cs, ln 645  Implies that the `RegistrationType` extension url should be  "https://fhir.nhs.uk/STU3/CodeSystem/CareConnect-RegistrationType-1"  	| According to the [GP Connect documentation,](https://developer.nhs.uk/apis/gpconnect-1-2-7/foundations_use_case_register_a_patient.html)   the `RegistrationType url` should be "https://fhir.nhs.uk/CareConnect-RegistrationType-1" 	| In this case, we retain the feature tests as the source of truth 	|
|  	|  	|  	|  	|  	|

