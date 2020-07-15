# Glossary of Terms

* [HL7](https://www.hl7.org/) - Health Level Seven or HL7 refers to a set of international standards for the transfer of clinical and administrative data between software applications used by various healthcare providers.
* [FHIR (Fast Healthcare Interoperability Resources)](http://hl7.org/fhir/) - A next generation standards framework created by HL7.
* [GP Connect](https://digital.nhs.uk/services/gp-connect) - A service that allows GP practices and authorised clinical staff to share and view GP practice clinical information and data between IT systems, quickly and efficiently.
* [OpenMRS REST API endpoint](http://localhost:8080/openmrs/ws/rest/v1/{resource}) - we can make requests to this endpoint to ensure that our API returns similar output.
* [Glossary of terms for NHS Connect](https://github.com/nhsconnect/gpconnect/blob/develop/_data/glossary.yml) - There will be some terms defined in this glossary that will be useful for reference for OpenGP.

**FHIR resources with the GP Connect standard**
* [Patient](https://fhir.nhs.uk/STU3/StructureDefinition/CareConnect-GPC-Patient-1) - Information about an individual or animal receiving health care services.
* [Practitioner](https://fhir.nhs.uk/STU3/StructureDefinition/CareConnect-GPC-Practitioner-1) - A person with a formal responsibility in the provisioning of healthcare or related services.
* [Location](https://fhir.nhs.uk/STU3/StructureDefinition/CareConnect-GPC-Location-1) - Details and position information for a physical place.
* [Appointment](https://fhir.nhs.uk/STU3/StructureDefinition/GPConnect-Appointment-1) - A booking of a healthcare event among patient(s), practitioner(s), related person(s) and/or device(s) for a specific date/time.
* [Slot](https://fhir.nhs.uk/STU3/StructureDefinition/GPConnect-Slot-1) - A period of time on a schedule that may be available for booking appointments.
* [Organisation](https://fhir.nhs.uk/STU3/StructureDefinition/CareConnect-GPC-Organization-1) - A grouping of people with a common purpose

**Patient information**
* [NHS number](https://digital.nhs.uk/services/nhs-number/nhs-number-client) - An NHS number is a 10-digit number which is unique to each patient. It helps healthcare staff and service providers identify a patient correctly and to match their details to their health records.
* Inactive patient - A patient who has not visited their GP in over five years.
* Sensitive patient - GP records sometimes contain information that is confidential information about a third party which the patient must not see. There may also be information that may harm the patient, a diagnosis, abnormal result or opinion that the patient is not aware of. It may also contain information that the patient believes is mistaken or wants to have removed from the record. For brevity we refer to all such information as 'sensitive data'.
* Superseded patient - A superseded record is one where the original NHS Number has been replaced with a new one. This is likely due to the original record having been a duplicate.
* Voided patient - A patient that is kept, but marked as deleted in the system, which can be found via the patient id but not via search.
* Structured record of a patient - A record of the allergies & medications of a patient - not a full medical record.