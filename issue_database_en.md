#Issue Database

More: http://trac.scielo.org/trac/Web/wiki/SciELO_PCPrograms_Title_Manager_ISSUE

|revisado|cisis|repeatable|mandatory|database (proc)|field name (Relational Database)|data sample|description|
|:---------|:---------|:----------|:----------|:----------|:----------|:----------|:----------|
|IDENTIFY TITLE||||||||
|X|30|||title|title.abbrevtitle|model title|Abbreviated title|
|X|35|||title|title.issn|model title|ISSN|
|X|130|||title|title.title|model title|Journal title|
|X|230|||title|title.alternativetitles|model title|Alternative or parallels titles|
|X|930|||title|title.acronuppercase|model title|upper case acronym |
|X|935|||title|title.issn|model title|upper case acronym |
|||||||||
|IDENTIFY AN ISSUE||||||||
|X|31|||issue|issue.volume||Volume|
|X|32|||issue|issue.number||Number|
||33|||issue|issue.title||Issue Title|
|X|131|||issue|issue.supl_label||Vol Suppl|
|X|132|||issue|issue.supl_label||Issue Suppl|
|X|41|||issue|issue.is_press_release| boolean | É fascículo de press release|
|X|36||X|issue||não será implementado, usar data de publicação para display|Sequential number|
|||||||||
|CONTROL INFO||||||||
|X|91||X|issue|issue.update_date|timestamp|Updating date|
||700||X|issue|issue.recordnumber|não será implementado|Value must be 0|
||701||X|issue|issue.recordindex|não será implementado|Value must be 1|
|X|706||X|issue||não será implementado|Value must be i|
|||||||||
|OTHER DATA||||||||
|X|42|||issue|issue.is_available||Status of publication|
|X|43^t|by lang|X|issue|issue.bibliographic_strip| Montado automaticamente, caso tiver conteúdo usar|Abbreviated title for bibliographic strip|
|X|43^v|by lang||issue|issue.bibliographic_strip||Volume for bibliographic strip|
|X|43^n|by lang||issue|issue.bibliographic_strip||Number for bibliographic strip|
|X|43^w|by lang||issue|issue.bibliographic_strip||Volume supplement for bibliographic strip|
|X|43^s|by lang||issue|issue.bibliographic_strip||Number supplement for bibliographic strip|
|X|43^c|by lang|X|issue|issue.bibliographic_strip||City/Place for bibliographic strip|
|X|43^m|by lang||issue|issue.bibliographic_strip||Month for bibliographic strip|
|X|43^y|by lang|X|issue|issue.bibliographic_strip||Year for bibliographic strip|
|X|48|by lang|X|issue|issue.tocheader|Não será implementado|Table of Contents|
|X|49^c|X||issue|section.code||Section Code|
||49^l|X||issue|section.seclang||Section language|
|X|49^t|X||issue|issue.title||Section Title|
|X|540^t|||issue|useLicense.disclaimer|model useLicense|Text provided by Creative Commons site according to the license choice|
|X|540^l|||issue|model useLicense|model useLicense|language of the license text|
|X|62|||issue|issue.publisher|issue.publisher_fullname|Issue Publisher|
|X|64|||issue|issue.publication_date|timestamp|Issue Publisher|
|X|65||X|issue|issue.pubdateiso|atributo computado|Date ISO|
|X|85||X|issue|issue.ctrl_vocabulary|choices.CTRL_VOCABULARY|Controlled Vocabulary|
|X|97|||issue|issue.capa|não implementar|capa do fascículo|
|X|117||X|issue|issue.editorial_standard|choices.standard|Standard|
|X|122||X|issue|issue.total_document|atributo computado|Total of documents|
|X|140|||issue|removed|não será implementado|Sponsor|
|X|200||X|issue|issue.is_marked_up||Markup done|


