_[Deutsche Version](#d-0)_

## Boîte morphologique : Paramètre 18 - Désactivation de feuilles de signatures numériques pour les référendums facultatifs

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

## <a name="d-0"> Morphologischer Kasten: Parameter 18 - Deaktivierung digitaler Sammelbögen bei fakultativen Referenden 

Bei fakultativen Referenden können sich verschiedene Akteurinnen und Akteure unabhängig voneinander an der Unterschriftensammlung beteiligen. Sie reichen ihre gesammelten Unterschriften innerhalb der gesetzlichen Sammelfrist ein.

Im Unterschied zu Volksinitiativen, bei denen ein Initiativkomitee die Unterschriftensammlung als Ganzes ruhen lassen oder abbrechen kann (vgl. [Parameter 16-Abbruch eines Volksbegehrens](https://github.com/swiss/e-collecting/blob/main/docs/morphological-box/parameter-16.md#d-0)), gibt es bei fakultativen Referenden keine einzelne Akteurin bzw. keinen einzelnen Akteur, die bzw. der den gesamten Sammelprozess für alle Beteiligten beenden kann. Die einzelnen sammelnden Akteurinnen und Akteure können hingegen entscheiden, ihre eigene Sammlung einzustellen. Die gesetzliche Sammelfrist des fakultativen Referendums läuft davon unabhängig weiter, wie auch die Unterschriftensammlung der weiteren Sammelorganisationen oder sammelnder Einzelpersonen.

Es stellt sich daher die Frage, ob und gegebenenfalls wie die Einstellung der Sammlung durch einzelne Akteurinnen und Akteure im E-Collecting-System abgebildet werden soll. Insbesondere ist zu klären, ob einzelne leere digitale Sammelbögen deaktiviert werden können und wer diese Deaktivierung vornehmen darf. Die bereits geleisteten Unterschriften wären davon nicht betroffen. 

Es besteht eine funktionale Anhängigkeit zu [Parameter 4-Zuordnung von Unterstützungsbekundungen](https://github.com/swiss/e-collecting/blob/main/docs/morphological-box/parameter-4.md).

Die Fragen in diesem Parameter wurden auch in einem alternativen Parameter-Vorschlag (siehe [NEU Parameter N-23-1-Aussetzung von digitalen Sammelbögen](https://github.com/swiss/e-collecting/issues/39) eingebracht. Die Bundeskanzlei hat den Vorschlag für die vorliegende Veröffentlichung angepasst und ergänzt.

**Die Diskussion hiezu findet [hier]() statt.**


```mermaid
block
  block
    columns 3
    t1["Parameter"]
    t2["Ausprägungen"]:2
    d["Parameter 18
    Deaktivierung digitaler
    Sammelbögen bei
    fakultativen Referenden"]
    a1["Ausprägung 1:
    Keine Deaktivierungsmöglichkeit:
    Die Deaktivierung eines digitalen
    Sammelbogens während der Sammelfrist
    ist nicht möglich. Die digitalen
    Sammelbögen bleiben bis zum Ende
    der Sammelfrist aktiv."]
    a2["Ausprägung 2:
    Deaktivierungsmöglichkeit: 
    Die Deaktivierung eines digitalen
    Sammelbogens während der Sammelfrist
    ist möglich. Bereits geleistete Unterschriften
    sind davon nicht betroffen."]
    style t1 fill:#a8d5ff,stroke-width:0px
    style t2 fill:#a8d5ff,stroke-width:0px
    style d fill:#a8d5ff,stroke-width:0px,text-valign:top
    style a1 fill:#cdedff,stroke-width:0px
    style a2 fill:#cdedff,stroke-width:0px
  end
```
