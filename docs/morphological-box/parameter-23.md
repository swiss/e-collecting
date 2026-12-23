_[Deutsche Version](#d-0)_

## Boîte morphologique : Paramètre 23 - Secret du vote et publication du nombre de déclarations de soutien

Le paramètre 5 ([«Affichage du nombre de signatures recueillies à ce jour»](https://github.com/swiss/e-collecting/blob/main/docs/morphological-box/parameter-5.md)) traite de la question fondamentale de savoir si le nombre actuel de signatures recoltées est affiché et à qui ces informations sont accessibles.  Le paramètre 20 précise si les états antérieurs de la récolte doivent également être conservés et rester consultables. Si un affichage public du nombre de déclarations de soutien est prévu, se pose en outre la question de savoir avec quelle résolution temporelle et géographique les informations relatives à l’état de la récolte peuvent être publiées sans compromettre le secret du vote. 

Dans le cas des récoltes de signatures sur papier, les comités d’initiative et de référendum publient parfois des informations sur l’état d’avancement de la récolte. À l’issue de la procédure de récolte, la Chancellerie fédérale publie des informations sur le nombre de signatures remises et valides. Ces données sont présentées au niveau cantonal.

Outre le nombre total de déclarations de soutien récoltés, des informations plus détaillées sur la collecte des signatures pourraient également être publiées. Une publication plus détaillée pourrait toutefois permettre d’identifier certaines personnes ayant apporté leur soutien et porter ainsi atteinte au secret du vote. La publication doit donc être conçue de manière à préserver le secret du vote. Cela concerne en particulier les informations relatives à la répartition géographique des déclarations de soutien (cantons, districts, communes), à la répartition entre les différentes feuilles de récolte ou à la date exacte d’une déclaration de soutien. Plus les informations publiées sont détaillées et précises dans le temps, plus il est facile d’attribuer des déclarations de soutien individuelles à une personne donnée.

À cet égard, il convient de tenir compte du fait que, lors de la récolte traditionnelle dans l'espace public, les organisations qui récoltent des signatures peuvent connaître directement l'identité d'une personne qui appose sa signature. Dans le cadre de la récolte électronique, l’identité des signataires est en principe mieux protégée. On ne peut toutefois pas exclure que, notamment dans le cas de petites entités géographiques et en combinaison avec d’autres informations disponibles, il soit possible de remonter à des signataires individuels. L’ampleur réelle de ce risque dépend notamment du niveau de détail et du moment de la publication, ainsi que de la taille des entités géographiques concernées.

Afin de rendre plus difficile toute identification des personnes signataires individuelles, deux mesures en particulier peuvent être envisagées : une publication différée ou groupée (voir paramètre 20 : [« Évolution dans le temps de l'état de la récolte»](https://github.com/swiss/e-collecting/blob/main/docs/morphological-box/parameter-20.md)) ou une agrégation des données géographiques au niveau d’unités plus grandes. Ainsi, la publication au niveau communal pourrait, par exemple, être subordonnée à l’atteinte d’un certain nombre minimum de déclarations de soutien. Dans le cas contraire, les données seraient regroupées au niveau du district ou du canton. Les seuils correspondants devraient être justifiés sur le plan technique, en tenant compte notamment des connaissances scientifiques.

Les thèmes abordés dans ce paramètre ont également été évoqués dans deux propositions de paramètres alternatives ([N-16 – Historisierung des Sammelstandes](https://github.com/swiss/e-collecting/issues/31) und [N-20 – Datenschutz und Aggregation von Transparenzdaten](https://github.com/swiss/e-collecting/issues/35)). La Chancellerie fédérale a adapté et complété la proposition relative à la présente publication.

**La discussion à ce sujet a lieu [ici](https://github.com/swiss/e-collecting/issues/55).**


```mermaid
block
  block
    columns 5
    t1["Paramètres"]
    t2["Variantes"]:4
    d["Paramètre 23
    Secret du vote et publication
    du nombre de déclarations de soutien"]
    a1["Variante 1:
    La publication est aussi détaillée que
    possible, sans restrictions supplémentaires
    quant au niveau de détail temporel ou géographique."]
    a2["Variante 2:
    La publication est différée dans le temps
    ou est effectuée par lots, à intervalles
    réguliers prédéfinis."]
    a3["Variante 3:
    Les données géographiques sont agrégées,
    si nécessaire, à des niveaux supérieurs
    (p. ex. districts ou cantons)."]
    a4["Variante 4:
    La publication intervient, conformément
    à la pratique en vigueur dans le cadre de
    la procédure sur support papier, uniquement
    après la clôture de la procédure de récolte
    et porte sur l'état global de la récolte à
    l'échelle de la Suisse, ainsi que sur la
    répartition par canton."]
    style t1 fill:#a8d5ff,stroke-width:0px
    style t2 fill:#a8d5ff,stroke-width:0px
    style d fill:#a8d5ff,stroke-width:0px,text-valign:top
    style a1 fill:#cdedff,stroke-width:0px
    style a2 fill:#cdedff,stroke-width:0px
    style a3 fill:#cdedff,stroke-width:0px
    style a4 fill:#cdedff,stroke-width:0px
  end
```

## <a name="d-0"> Morphologischer Kasten: Parameter 23 - Stimmgeheimnis und Publikation der Zahl der Unterstützungsbekundungen

Parameter 5 ([«Anzeige der Anzahl bisher gesammelter Unterschriften»](https://github.com/swiss/e-collecting/blob/main/docs/morphological-box/parameter-5.md)) behandelt die grundsätzliche Frage, ob der aktuelle Sammelstand angezeigt wird und wem diese Informationen zugänglich sind.  Parameter 20 klärt, ob dabei auch frühere Sammelstände erhalten und weiterhin einsehbar bleiben sollen. Sofern eine öffentliche Anzeige der Zahl der Unterstützungsbekundungen vorgesehen ist, stellt sich ergänzend die Frage, in welcher zeitlichen und geografischen Auflösung die Informationen zum Sammelstand publiziert werden können, ohne das Stimmgeheimnis zu gefährden. 
Bei papierbasierten Unterschriftensammlungen veröffentlichen die Initiativ- und Referendumskomitees teilweise Angaben zum Sammelstand. Die Bundeskanzlei publiziert nach Abschluss des Sammelverfahrens Informationen zur Anzahl der eingereichten und gültigen Unterschriften. Die Angaben werden auf Kantonsebene ausgewiesen.

Neben der Gesamtzahl der gesammelten Unterstützungsbekundungen könnten auch weitergehende Informationen zur Unterschriftensammlung veröffentlicht werden. Eine detailliertere Veröffentlichung könnte jedoch Rückschlüsse auf einzelne unterstützende Personen ermöglichen und damit das Stimmgeheimnis verletzen. Die Publikation muss deshalb so ausgestaltet sein, dass das Stimmgeheimnis gewahrt bleibt. Dies betrifft insbesondere Angaben zur geografischen Verteilung der Unterstützungsbekundungen (Kantone, Bezirke, Gemeinden), zur Verteilung auf unterschiedliche Sammelbögen oder zum genauen Zeitpunkt einer Unterstützungsbekundung. Je detaillierter und zeitlich genauer die Informationen publiziert werden, desto eher könnten einzelne Unterstützungsbekundungen einer Person zugeordnet werden.

Dabei ist zu berücksichtigen, dass sammelnde Organisationen bei der traditionellen Sammlung im öffentlichen Raum die Identität einer Person, die eine Unterschrift leistet, unmittelbar erfahren können. Bei der elektronischen Sammlung ist die Identität der unterstützenden Person grundsätzlich besser geschützt. Dennoch kann nicht ausgeschlossen werden, dass sich insbesondere bei kleinen geografischen Einheiten und in Verbindung mit weiteren verfügbaren Informationen Rückschlüsse auf einzelne Personen ziehen lassen. Wie gross dieses Risiko tatsächlich ist, hängt unter anderem vom Detaillierungsgrad und vom Zeitpunkt der Publikation sowie von der Grösse der betroffenen geografischen Einheiten ab.

Um mögliche Rückschlüsse auf einzelne unterstützende Personen zu erschweren, kommen insbesondere zwei Massnahmen in Betracht: eine zeitlich verzögerte beziehungsweise gebündelte Publikation (siehe Parameter 20: [«Rhythmus der Aktualisierung und Publikation des Sammelstands»](https://github.com/swiss/e-collecting/blob/main/docs/morphological-box/parameter-20.md#d-0)) oder eine Aggregation der geografischen Angaben auf grössere Einheiten. So könnte die Publikation auf Gemeindeebene beispielsweise davon abhängig gemacht werden, ob eine bestimmte Mindestzahl an Unterstützungsbekundungen erreicht ist. Andernfalls würden die Angaben auf Bezirks- oder Kantonsebene zusammengefasst. Die entsprechenden Schwellenwerte wären fachlich, insbesondere unter Berücksichtigung wissenschaftlicher Erkenntnisse, zu begründen.

Die Themen in diesem Parameter wurden auch in zwei alternativen Parameter-Vorschlägen ([N-16 – Historisierung des Sammelstandes](https://github.com/swiss/e-collecting/issues/31) und [N-20 – Datenschutz und Aggregation von Transparenzdaten](https://github.com/swiss/e-collecting/issues/35)) angesprochen. Die Bundeskanzlei hat den Vorschlag für die vorliegende Veröffentlichung angepasst und ergänzt.

**Die Diskussion hiezu findet [hier](https://github.com/swiss/e-collecting/issues/55) statt.**


```mermaid
block
  block
    columns 5
    t1["Parameter"]
    t2["Ausprägungen"]:4
    d["Parameter 23
    Stimmgeheimnis und Publikation der
    Zahl der Unterstützungsbekundungen"]
    a1["Ausprägung 1:
    Die Publikation erfolgt so granular
    wie möglich, ohne zusätzliche Einschränkungen
    hinsichtlich des zeitlichen oder
    geografischen Detaillierungsgrads."]
    a2["Ausprägung 2:
    Die Publikation erfolgt zeitlich
    verzögert, respektive in festgelegten
    Zeitabständen gebündelt."]
    a3["Ausprägung 3:
    Die geografischen Angaben werden bei
    Bedarf auf grössere Einheiten
    (z.B. Bezirke oder Kantone) aggregiert."]
    a4["Ausprägung 4:
    Die Publikation erfolgt gemäss Praxis
    des papierbasierten Prozesses erst nach
    Abschluss des Sammelverfahrens und bezieht
    sich auf den gesamtschweizerischen Sammelstand
    sowie die kantonale Aufschlüsselung."]
    style t1 fill:#a8d5ff,stroke-width:0px
    style t2 fill:#a8d5ff,stroke-width:0px
    style d fill:#a8d5ff,stroke-width:0px,text-valign:top
    style a1 fill:#cdedff,stroke-width:0px
    style a2 fill:#cdedff,stroke-width:0px
    style a3 fill:#cdedff,stroke-width:0px
    style a4 fill:#cdedff,stroke-width:0px
  end
```
