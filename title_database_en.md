# Title Database


More: http://trac.scielo.org/trac/Web/wiki/SciELO_PCPrograms_Title_Manager_TITLE
 
## Data structure

<table>
   <tr>
      <th>cisis</th>
      <th>repeatable</th>
      <th>mandatory</th>
      <th>database (proc)</th>
      <th>field name (Relational Database)</th>
      <th>data sample</th>
      <th>description</th>
   </tr>
   <tr>
      <td>5</td>
      <td></td>
      <td>X</td>
      <td>code</td>
      <td>title.literature_type</td>
      <td></td>
      <td>tipo de literatura</td>
   </tr>
   <tr>
      <td>6</td>
      <td></td>
      <td>X</td>
      <td>code</td>
      <td>title.treatment_level</td>
      <td>c</td>
      <td>nível de tratamento</td>
   </tr>
   <tr>
      <td>10</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td></td>
      <td>br1.1</td>
      <td>código de centro</td>
   </tr>
   <tr>
      <td>20</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.national_code</td>
      <td></td>
      <td>código nacional</td>
   </tr>
   <tr>
      <td>30</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>número de identificação de registro</td>
   </tr>
   <tr>
      <td>35</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td>title.print_issn <br/>
          title.eletronic_issn
      </td>
      <td></td>
      <td>tipo de ISSN: ["PRINT"|"ONLIN"]</td>
   </tr>
   <tr>
      <td>37</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.secs_code</td>
      <td></td>
      <td>identificador SECS</td>
   </tr>
   <tr>
      <td>50</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td>title.pub_status</td>
      <td></td>
      <td>status da publicação</td>
   </tr>
   <tr>
      <td>51</td>
      <td>x</td>
      <td></td>
      <td>title</td>
      <td></td>
      <td>^a20100500^bC</td>
      <td>???</td>
   </tr>
   <tr>
      <td>62</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>copyright</td>
   </tr>
   <tr>
      <td>63</td>
      <td>X</td>
      <td></td>
      <td>title</td>
      <td>publisher.address <br/>
          publisher.address_number <br/>
          publisher.address_complement <br/>
          publisher.zip <br/>
          publisher.phone <br/>
          publisher.fax <br/>
          publihser.cel 
      </td>
      <td></td>
      <td>endereço do editor</td>
   </tr>
   <tr>
      <td>64</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>publisher.mail</td>
      <td></td>
      <td>e-mail do editor</td>
   </tr>
   <tr>
      <td>66</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td></td>
      <td></td>
      <td>opção de ftp</td>
   </tr>
   <tr>
      <td>67</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td></td>
      <td></td>
      <td>tipo de assinatura</td>
   </tr>
   <tr>
      <td>68</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.acronym</td>
      <td></td>
      <td>identificador da publicação - acrônimo</td>
   </tr>
   <tr>
      <td>69</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>endereço de site externo</td>
   </tr>
   <tr>
      <td>85</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td>title.ctrl_vocabulary</td>
      <td></td>
      <td>descritor normalizado</td>
   </tr>
   <tr>
      <td>100</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.title</td>
      <td></td>
      <td>título da publicação</td>
   </tr>
   <tr>
      <td>110</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>subtítulo da publicação</td>
   </tr>
   <tr>
      <td>117</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td>title.standard</td>
      <td></td>
      <td>norma utilizada</td>
   </tr>
   <tr>
      <td>130</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>título de seção</td>
   </tr>
   <tr>
      <td>140</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>publisher.sponsor <br/>
          title.publisher
      </td>
      <td></td>
      <td>financiador do título (sponsor)</td>
   </tr>
   <tr>
      <td>150</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.abbreviated_title</td>
      <td></td>
      <td>título curto</td>
   </tr>
   <tr>
      <td>151</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.iso_title</td>
      <td></td>
      <td>título curto (LILACS)</td>
   </tr>
   <tr>
      <td>230</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>título paralelo/alternativo</td>
   </tr>
   <tr>
      <td>240</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>outros títulos</td>
   </tr>
   <tr>
      <td>301</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.init_year</td>
      <td></td>
      <td>data de início</td>
   </tr>
   <tr>
      <td>302</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.init_vol</td>
      <td></td>
      <td>volume inicial</td>
   </tr>
   <tr>
      <td>303</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.init_num</td>
      <td></td>
      <td>fascículo inicial</td>
   </tr>
   <tr>
      <td>304</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.final_year</td>
      <td></td>
      <td>data de final</td>
   </tr>
   <tr>
      <td>305</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.final_vol</td>
      <td></td>
      <td>volume final</td>
   </tr>
   <tr>
      <td>306</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.final_num</td>
      <td></td>
      <td>fascículo final</td>
   </tr>
   <tr>
      <td>310</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>publisher.country</td>
      <td></td>
      <td>páis do publicador</td>
   </tr>
   <tr>
      <td>320</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>publisher.state</td>
      <td></td>
      <td>UF do publicador</td>
   </tr>
   <tr>
      <td>330</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td>title.pub_level</td>
      <td></td>
      <td>nível de publicação</td>
   </tr>
   <tr>
      <td>340</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td>title.alphabet</td>
      <td></td>
      <td>alfabeto do título</td>
   </tr>
   <tr>
      <td>350</td>
      <td>X</td>
      <td></td>
      <td>code</td>
      <td></td>
      <td></td>
      <td>idioma do texto</td>
   </tr>
   <tr>
      <td>360</td>
      <td>X</td>
      <td></td>
      <td>code</td>
      <td>title.abst_language</td>
      <td></td>
      <td>idioma do resumo</td>
   </tr>
   <tr>
      <td>380</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td>title.frequency</td>
      <td></td>
      <td>frequência</td>
   </tr>
   <tr>
      <td>400</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.print_issn<br/>
          title.electronic_issn
      </td>
      <td></td>
      <td>ISSN</td>
   </tr>
   <tr>
      <td>420</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.medline_code</td>
      <td></td>
      <td>código Medline</td>
   </tr>
   <tr>
      <td>421</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.medline_short_title</td>
      <td></td>
      <td>título curto Medline</td>
   </tr>
   <tr>
      <td>430</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.classification</td>
      <td></td>
      <td>classificação</td>
   </tr>
   <tr>
      <td>440</td>
      <td>X</td>
      <td></td>
      <td>code</td>
      <td>title.subject_descriptors</td>
      <td></td>
      <td>assunto/descritor</td>
   </tr>
   <tr>
      <td>441</td>
      <td>X</td>
      <td></td>
      <td>code</td>
      <td>title.study_area</td>
      <td></td>
      <td>área do conhecimento</td>
   </tr>
   <tr>
      <td>450</td>
      <td>X</td>
      <td></td>
      <td>code</td>
      <td></td>
      <td></td>
      <td>cobertura da indexação</td>
   </tr>
   <tr>
      <td>480</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.publisher</td>
      <td></td>
      <td>publicador</td>
   </tr>
   <tr>
      <td>490</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>publisher.city</td>
      <td></td>
      <td>cidade de publicação</td>
   </tr>
   <tr>
      <td>540</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>creative commons url</td>
   </tr>
   <tr>
      <td>541</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td>BY-NC</td>
      <td>creative commons code</td>
   </tr>
   <tr>
      <td>550</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>indicador de suplemento</td>
   </tr>
   <tr>
      <td>560</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>suplemento de</td>
   </tr>
   <tr>
      <td>610</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>título anterior</td>
   </tr>
   <tr>
      <td>690</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td>www.scielo.br</td>
      <td>url coleção SciELO</td>
   </tr>
   <tr>
      <td>691</td>
      <td></td>
      <td></td>
      <td>code</td>
      <td></td>
      <td></td>
      <td>rede SciELO máscara de bits</td>
   </tr>
   <tr>
      <td>710</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>título novo</td>
   </tr>
   <tr>
      <td>900</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>notas</td>
   </tr>
   <tr>
      <td>901</td>
      <td>X</td>
      <td></td>
      <td>title</td>
      <td>title.mission_en<br/>
          title.mission_es<br/>
          title.mission_pt
      </td>
      <td></td>
      <td>missão</td>
   </tr>
   <tr>
      <td>930</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.acronym</td>
      <td>ABCD</td>
      <td>siglum</td>
   </tr>
   <tr>
      <td>935</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>ISSN ???</td>
   </tr>
   <tr>
      <td>940</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.created</td>
      <td></td>
      <td>data de criação do registro</td>
   </tr>
   <tr>
      <td>941</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.updated</td>
      <td></td>
      <td>data da última atualização</td>
   </tr>
   <tr>
      <td>942</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>??</td>
   </tr>
   <tr>
      <td>943</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>??</td>
   </tr>
   <tr>
      <td>950</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td>title.creator</td>
      <td></td>
      <td>usuário que criou o registro</td>
   </tr>
   <tr>
      <td>951</td>
      <td></td>
      <td></td>
      <td>title</td>
      <td></td>
      <td></td>
      <td>usuário que atualizou o registro</td>
   </tr>
</table>