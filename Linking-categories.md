#Linking categories

Categories can be linked together in EDXL vovabulary in order to support reasoning.

##hasHazard

Property hasHazard links an incident type to other categories (incident types, infrastruture affected, life and safety threat or significatnt event) that could result of this incident type.

    :Geo a owl:Class ; 
      rdfs:label "Geo"@en ;
      rdfs:subClassOf :IncidentType;
      :hasHazard :Env,:BridgeCollapseEvent;  
      rdfs:comment "Geophysical (inc. landslide)."@en.  

