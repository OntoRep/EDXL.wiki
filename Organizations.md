#Hospitals and units

Org ontology is used to describe structure of organizaion.  Org ontology defines concepts Organization, Unit and Site. 

A simple organizaton with only one site.

    :Hospital1 a org:Site, org:Organization, edxl:Organization;
        skos:prefLabel "Example hospital organization";
        org:siteAddress {geo:lat:xxx; geo:lon:xxx};
	    edxl:hasCategory edxl:Hospital.

A more complex example with several units.

    :SAINT_SAVVAS org:Site, org:Organization, edxl:Organization;
        skos:prefLabel "SAINT SAVVAS";
        edxl:hasCategory :Hospital;
        org:siteAddress {geo:lat:xxxx; geo:lon:xxxx};	
        org:hasUnit {:SAINT_SAVVAS_H a org:Unit, edxl:Organization;
           skos:prefLabel "SAING SAVVAS Hematology";
           edxl:keyword "Hematology";
        edxl:hasCategory edxl:Hematology;
        org:hasUnit {:SAINT_SAVVAS_R a org:Unit, edxl:Organization;
           skos:prefLabel "Radiotherapeutic A"};
