#Hospitals and units

Org ontology is used to describe structure of organizaion.  Org ontology defines concepts Organization, Unit and Site. 

A simple organization with only one site.

    :SAINT_SAVVAS org:Site, org:Organization, edxl:Organization;
        skos:prefLabel "Example hospital organization";
        org:siteAddress {geo:lat:xxx; geo:lon:xxx};
        edxl:hasCategory edxl:Hospital.

Units of organization:

    :SAINT_SAVVAS_H a org:Unit, edxl:Organization;
       skos:prefLabel "SAING SAVVAS Hematology";
       edxl:keyword "Hematology";
       org:unitOf :SAINT_SAVVAS;
       edxl:hasCategory edxl:Hematology.

    :SAINT_SAVVAS_R a org:Unit, edxl:Organization;
       org:unitOf :SAINT_SAVVAS;
       skos:prefLabel "SAINT SAVVAS Radiotherapeutic A".

Optional textual representation of same RDF graph structure as a tree:

    :SAINT_SAVVAS org:Site, org:Organization, edxl:Organization;
        skos:prefLabel "SAINT SAVVAS";
        edxl:hasCategory :Hospital;
        org:siteAddress {geo:lat:xxxx; geo:lon:xxxx};	
        org:hasUnit {:SAINT_SAVVAS_H a org:Unit, edxl:Organization;
           skos:prefLabel "SAING SAVVAS Hematology";
           edxl:keyword "Hematology";
        edxl:hasCategory edxl:Hematology;
        org:hasUnit {:SAINT_SAVVAS_R a org:Unit, edxl:Organization;
           skos:prefLabel "Radiotherapeutic A"}.
