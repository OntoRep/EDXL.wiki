#Counts
Simplest report type is a count. Count expresses number of entities such as resources of certain category
A count can be linked to an organization with report property. Static information hospitals and their units are described in "hospitals" data and linked by their URI.

    @prefix hospitals: <http//example.org/hospitals#>.

    :C1 a edxl:Count,
        edxl:hasCategory edxl:HospitalBedCategory, edxl:Unassigned;		
        edxl:reports hospitals:Hospital1Unit1;
        edxl:hasValue 10; 

    :C2 a edxl:Count,
        edxl:hasCategory edxl:BurnBed, edxl:Unassigned;		
        edxl:reports hospitals:Hospital1Unit2;
        edxl:hasValue 3; 

#Composite reports
Reports can contain sub reports using item property. HospitalStatus is a report type defined by EDXL HAVE standard. 
EDXL vocabulary can be enhanced by using prov, org, and geo ontologies. 

    @prefix prov: <http://www.w3.org/ns/prov#>.

    :Bedcounts a edxl:HospitalStatus, prov:Entity:
        prov:generatedAtTime "2012-04-03T13:35:23Z"^^xsd:dateTime;
        edxl:reports hospitals:Hospital1;
        edxl:item :C1, C2.
