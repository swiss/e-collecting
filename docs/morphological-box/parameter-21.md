_[Deutsche Version](#d-0)_

## Boîte morphologique : Paramètre 21 - 


**La discussion à ce sujet a lieu [ici]().**


```mermaid
block
  block
    columns 5
    t1["Paramètres"]
    t2["Variantes"]:4
    d["Paramètre 17
    Émission d’une
    confirmation de
    réception de 
    l’attestation de
    soutien"]
    a1["Variante 1:
    Le système de ré-
    colte électronique
    n’émet aucune con-
    firmation de ré-
    ception de 
    l’attestation de
    soutien déposée."]
    a2["Variante 2:
    La réception de
    l’attestation de
    soutien est 
    confirmée 
    immédiatement 
    après son dépôt
    sur l’interface
    utilisateur du 
    système de récolte
    électronique. La
    confirmation ne 
    peut pas être 
    enregistrée 
    séparément."]
    a3["Variante 3:
    Le système de 
    récolte électro-
    nique émet une 
    confirmation de 
    réception 
    électronique 
    pouvant être en-
    registrée et 
    comportant un 
    identifiant de 
    suivi (tracker ID)
    anonyme. Cette 
    confirmation peut
    être conservée en
    dehors du système 
    pendant une durée 
    librement choisie.
    Une éventuelle cer-
    tification 
    ultérieure est 
    affichée sur l’inter-
    face utilisateur. 
    Les identifiants de
    suivi publiés per-
    mettent de vérifier
    si l’attestation de
    soutien a été prise
    en compte lors du
    décompte."]
    a4["&nbsp;"]
    style t1 fill:#a8d5ff,stroke-width:0px
    style t2 fill:#a8d5ff,stroke-width:0px
    style d fill:#a8d5ff,stroke-width:0px,text-valign:top
    style a1 fill:#cdedff,stroke-width:0px
    style a2 fill:#cdedff,stroke-width:0px
    style a3 fill:#cdedff,stroke-width:0px
    style a4 fill:#cdedff,stroke-width:0px
  end
```

## <a name="d-0"> Morphologischer Kasten: Parameter 21 - Ausstellung einer Empfangsbestätigung der Untertstützungsbekundung 

Die digitale Sammlung von Unterstützungsbekundungen ermöglicht es, einen zeitnahen Überblick über die gesammelten und bescheinigten Unterschriften zu erhalten. Werden diese Daten publiziert, stellt sich die Frage, in welcher Form und über welche Zugangswege sie der Öffentlichkeit zur Verfügung gestellt werden.

Die Form der Publikation beeinflusst, wie die Daten genutzt und weiterverarbeitet werden können. Während eine auf der E-Collecting-Benutzeroberfläche eingebettete Darstellung in erster Linie der Information dient, ermöglichen strukturierte, maschinenlesbare Daten weitergehende Nutzungen. So können beispielsweise Komitees und weitere sammelnde Akteurinnen und Akteure, die Forschung und die interessierte Öffentlichkeit eigene Auswertungen und Visualisierungen erstellen oder die Daten in andere Anwendungen integrieren. Ein offener Programmierschnittstellenzugang (API) ermöglicht darüber hinaus einen automatisierten Zugriff auf die Daten und deren Einbindung in andere Systeme.

Es besteht eine funktionale Abhängigkeit zu [Parameter 5 - Anzeige der Anzahl bisher gesammelter Unterschriften](https://github.com/swiss/e-collecting/blob/main/docs/morphological-box/parameter-5.md). Je nach gewählter Ausprägung dieses Parameters wird von einer Publikation abzusehen sein.

Die Fragen in diesem Parameter wurden auch in einem alternativen Parameter-Vorschlag ([NEU Parameter N-17 - Zugriffsform für Transparenzdaten](https://github.com/swiss/e-collecting/issues/32)) eingebracht. Die Bundeskanzlei hat den Vorschlag für die vorliegende Veröffentlichung angepasst und ergänzt.

**Die Diskussion hiezu findet [hier](https://github.com/swiss/e-collecting/issues/49) statt.**


```mermaid
block
  block
    columns 4
    t1["Parameter"]
    t2["Ausprägungen"]:3
    d["Parameter 17
    Ausstellung einer
    Empfangsbestätigung
    der Untertstützungs-
    bekundung"]
    a1["Ausprägung 1:
    Die Daten werden ausschliesslich
    auf der Benutzeroberfläche des
    E-Collecting-Systems publiziert
    und können nicht exportiert werden."]
    a2["Ausprägung 2:
    Die Daten können pro Volksbegehren
    über das E-Collecting-System in
    strukturierter, maschinenlesbarer Form
    (z.B. CSV-, XML- oder JSON-Format)
    exportiert werden."]
    a3["Ausprägung 3:
    Die Daten sind über eine offene und
    frei nutzbare Programmierschnittstelle (API)
    zugänglich, beispielsweise über
    lindas.admin.ch oder ein verwandtes System."]
    a4["&nbsp;"]
   style t1 fill:#a8d5ff,stroke-width:0px
    style t2 fill:#a8d5ff,stroke-width:0px
    style d fill:#a8d5ff,stroke-width:0px,text-valign:top
    style a1 fill:#cdedff,stroke-width:0px
    style a2 fill:#cdedff,stroke-width:0px
    style a3 fill:#cdedff,stroke-width:0px
  end
```
