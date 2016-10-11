#Counts
Simplest report type is a count. Count expresses number of entities such as resources of certain category
A count can be linked to an organization with report property

    :C1 a edxl:Count,
        edxl:hasCategory edxl:HospitalBedCategory, edxl:Unassigned;		
        edxl:hasValue 10; 

    :C2 a edxl:Count,
        edxl:hasCategory edxl:BurnBed, edxl:Unassigned;		
        edxl:hasValue 3; 

#Complex reports
EDXL vocabulary can be enhanced by using prov, org, and geo ontologies. Static information hospitals and their units are described in "hospitals" data and linked by their URI.

    @prefix prov: <http://www.w3.org/ns/prov#>.
    @prefix hospitals: <http//example.org/hospitals#>.

    :Bedcounts a edxl:HospitalStatus:
        prov:generatedAtTime "2012-04-03T13:35:23Z"^^xsd:dateTime;
        edxl:reports hospitals:Unit23;
        edxl:item :C1, C2.
