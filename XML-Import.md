# Import XML files from ICF competition system (SDP)

### https://www.kayak-polo.info/admin/xmlparser.php

* Show human readable xml content
* Path to the xml file is to be specified in the script
* Max size : 1 Mo

### https://www.kayak-polo.info/admin/xml_icf_import.php

* Max size : 1 Mo
* Type : DT_PARTIC (use this file first)
  * Participant FamilyName, GivenName, Gender, BirthDate, Organisation, Code
  * Update participant based on his Code (ICF licence number)
  * or Insert new if he doesn't exist
* Type : DT_PARTIC_TEAMS (use this file lastly)
  * For each team
  * Display Organization, Gender and Event 
    * Event : 001=Men, 002=Women, 003=U21Men, 004=U21Women
  * Display team rosters : 
    * Order, FamilyName, GivenName, Birthdate, Code