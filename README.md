# ACEHN_26-27_analyse
projets pour le cours de méthode et outils d'analyse 


```mermaid
classDiagram

class QuestionnaireEx2a["Questionnaire Ex2a - All the Things You Do"] {
    +String Title
    +String Description
    +Integer NombreDeReponses
}

class SophieMartin["Sophie Martin"] {
    +String Poste : Assistante administrative
    +String TachesAppreciees : Création et conception
    +String TachesMoinsAppreciees : Saisie et traitement de données
    +String Frequence : Une fois par jour
    +String TachesReportees : Tâches administratives
    +String TachesFacultatives : Veille professionnelle
    +String TachesFondamentales : Planification et organisation
    +String TachesFastidieuses : Saisie de données
    +String Competences : Créativité et innovation
    +String TempsConsacre : Gestion administrative
    +String Ressources : Achat de matériel et équipements
}

class KarimBenali["Karim Benali"] {
    +String Poste : Responsable des opérations
    +String TachesAppreciees : Organisation et planification
    +String TachesMoinsAppreciees : Réunions fréquentes
    +String Frequence : Plusieurs fois par semaine
    +String TachesReportees : Rédaction de rapports
    +String TachesFacultatives : Formation et apprentissage
    +String TachesFondamentales : Communication
    +String TachesFastidieuses : Classement et archivage
    +String Competences : Rigueur et précision
    +String TempsConsacre : Réunions et communication
    +String Ressources : Logiciels et outils numériques
}

class JulieMoreau["Julie Moreau"] {
    +String Poste : Chargée de clientèle
    +String TachesAppreciees : Communication et échanges
    +String TachesMoinsAppreciees : Tâches répétitives
    +String Frequence : Une fois par semaine
    +String TachesReportees : Préparation de réunions
    +String TachesFacultatives : Recherche de nouvelles idées
    +String TachesFondamentales : Conception et création
    +String TachesFastidieuses : Vérification des informations
    +String Competences : Capacité d'analyse
    +String TempsConsacre : Recherche et analyse
    +String Ressources : Formation professionnelle
}

QuestionnaireEx2a "1" --> "1" SophieMartin : Réponse
QuestionnaireEx2a "1" --> "1" KarimBenali : Réponse
QuestionnaireEx2a "1" --> "1" JulieMoreau : Réponse
```
