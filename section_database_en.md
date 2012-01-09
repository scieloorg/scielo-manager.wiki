#Section database

More: http://trac.scielo.org/trac/Web/wiki/SciELO_PCPrograms_Title_Manager_SECTION

|cisis|repeatable|mandatory|database (proc)|field name (Relational Database)|data sample|description|
|:---------|:----------|:----------|:----------|:----------|:----------|:----------|
|IDENTIFY TITLE|||||||
|100|||title|title.title||Journal title|
|150|||title|title.abbrevtitle||Abbreviated title|
|35|||title|title.issn||ISSN|
|930|||title|title.acronuppercase||upper case acronym |
||||||||
|CONTROL INFO|||||||
|91||X|issue|issue.updatedate||Updating date|
||||||||
|OTHER DATA|||||||
|48|by lang|X|issue|issue.tocheader||Table of Contents|
|49^c|X||issue|issue.seccode||Section Code|
|49^l|X||issue|issue.seclang||Section language|
|49^t|X||issue|issue.sectitle||Section Title|

