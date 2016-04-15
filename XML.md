XML
 Submit Assignment
Due Jun 2 by 11:59pm  Points 10 Submitting a text entry box, a website url, or a file upload
Alter the table MaintenanceDetail. Drop the column MaintenanceNotes.

Create a new xml schema collection called "MaintenanceNoteSchemaCollection" using the following schema:

<?xml version="1.0" encoding="utf-8"?>
<xs:schema attributeFormDefault="unqualified" 
           elementFormDefault="qualified" 
           targetNamespace="http://www.metroalt.com/maintenancenote" 
           xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="maintenancenote">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="title" />
        <xs:element name="note">
          <xs:complexType>
            <xs:sequence>
              <xs:element maxOccurs="unbounded" name="p" />
            </xs:sequence>
          </xs:complexType>
        </xs:element>
        <xs:element name="followup" />
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
Now alter the table MaintenanceDetail. Add the column MaintenanceNotes as XML using the Schema "MaintenanceNoteSchemaCollection".

the xml file looks as follows:

<?xml version="1.0" encoding="utf-8"?>
<maintenancenote xmlns="http://www.metroalt.com/maintenancenote">
  <title>Wear and Tear on Hydralic units</title>
<note>
  <p>The hydralic units are showing signs of stress</p>
  <p>I recommend the replacement of the units</p>
</note>
  <followup>Schedule replacement for June 2016</followup>
</maintenancenote>
Insert a record using the xml above and then add two more records. You can invent the values.

Set up an xquery that searches for one of the titles
