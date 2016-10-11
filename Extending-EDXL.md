#Extending categories
Here we create new categories and link those to those defined by the standard using subclassing and skos (simple knowledge organization system) vocabulary. 

    :Hematology  a owl:Class;
       rdfs:label "Hematology";
       rdfs:comment "Hematology related special services.";
       skos:narrowerMatch edxl:Dialysis, edxl:VascularSurgery;
       skos:broaderMatch edxl:InfectiousDisease;
       rdfs:subClassOf edxl:SpecialtyServiceCategory.
 