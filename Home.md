### Overview:
*   app.name -> name:en, name:nl
*   app.connected -> deduced from SR
*   app.publishInEdugainData -> coin:publish_in_edugain_date
*   app.enduserDescription -> CSA database
*   app.institutionDescription ->  CSA database
*   app.description -> description:nl & description:en
*   app.wikiUrl -> CSA database
*   app.strongAuthentication -> CSA database
*   app.interfedSource -> coin:interfed_source
*   app.normenkaderPresent -> CSA database
*   app.exampleSingleTenant -> CSA database
*   app.entityCategories1 -> coin:entity_categories:1
*   app.entityCategories2 -> coin:entity_categories:2
*   app.screenshotUrl -> CSA database
### License:
*   app.licenseStatus => "HAS_LICENSE_SURFMARKET", "HAS_LICENSE_SP", "NO_LICENSE", "NOT_NEEDED", "UNKNOWN" -> CSA database
*   app.serviceUrl -> url:en, url:nl 
### Attributes:
*   app.arp -> arp
### Used By:
*   app.spEntityId -> all connected Idp
### Menu right:
*   app.supportUrl -> url:en, url:nl
*   app.appUrl -> coin:application_url
*   app.websiteUrl -> OrganizationURL:en, OrganizationURL:nl
*   app.eulaUrl -> coin:eula
*   app.registrationPolicyUrl -> mdrpi:RegistrationInfo
*   app.privacyStatementUrl -> mdui:PrivacyStatementURL:en, mdui:PrivacyStatementURL:nl
*   app.registrationInfoUrl -> mdrpi:RegistrationInfo
*   app.detailLogoUrl -> logo:0:url
*   app.appStoreLogo -> logo:0:url
    
Door het wegvallen van LMNG als source zijn de volgende velden alleen nog maar in CSA te vullen: app.enduserDescription, app.institutionDescription. CSA had ook nog de description en het detailLogoUrl, maar die zit ook in Manage. Als we van de CSA database af willen - en dat is een goed idee - dan moeten we dan wel de volgende informatie opslaan in Manage of besluiten het niet meer te gebruiken:

*   app.enduserDescription
*   app.institutionDescription
*   app.wikiUrl
*   app.strongAuthentication
*   app.normenkaderPresent
*   app.exampleSingleTenant
*   app.licenseStatus
*   app.screenshotUrls

