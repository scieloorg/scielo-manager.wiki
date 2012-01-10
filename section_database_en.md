#Section database

More: http://trac.scielo.org/trac/Web/wiki/SciELO_PCPrograms_Title_Manager_SECTION

|validated|cisis|repeatable|mandatory|database (proc)|field name (Relational Database)|data sample|description|
|:---------|:---------|:----------|:----------|:----------|:----------|:----------|:----------|
|IDENTIFY TITLE||||||||
|X|100|||title|title.title|não implementar na section|Journal title|
|X|150|||title|title.abbrevtitle|não implementar na title|Abbreviated title|
|X|35|||title|title.issn|não implementar na section|ISSN|
|X|930|||title|title.acronuppercase|não implementar na section|upper case acronym |
|||||||||
|CONTROL INFO||||||||
|X|91||X|section|section.updatedate||Updating date|
|||||||||
|OTHER DATA||||||||
|X|48|by lang|X|section||não implementar|Table of Contents|
|X|49^c|X||section|section.seccode||Section Code|
|X|49^l|X||section|section_l10n.seclang||Section language|
|X|49^t|X||section|section_l10n.sectitle||Section Title|

