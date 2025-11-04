# Spring AI Examples

Ce projet présente plusieurs exemples d'utilisation de **Spring AI** dans des cas pratiques réels : optimisation de tournées, extraction de données, analyse de sentiment, génération de recommandations et résumé de texte.

---

## 1. Optimisation de tournées de livraison

### Description
Optimise les tournées des camions en fonction des entrepôts et des livraisons pour minimiser la distance totale et respecter les contraintes horaires.

### Exemple de code
```java
String prompt = "Tu es un expert en logistique.\n" +
"Voici les données actuelles :\n" +
"Entrepôts :\n" +
"1. Casablanca (8h-18h)\n" +
"2. Rabat (8h-17h)\n" +
"Livraisons :\n" +
"- Casablanca -> Rabat, 10kg, 10h-12h\n" +
"- Casablanca -> Mohammedia, 5kg, 9h-10h\n" +
"- Rabat -> Salé, 8kg, 13h-15h\n" +
"Optimise les tournées pour réduire la distance totale et respecte les contraintes horaires.\n" +
"Donne-moi le résultat en JSON.";
String result = chatClient.prompt(prompt);
System.out.println(result);
```

### Exemple de réponse
```json
{
  "camion_1": {
    "départ": "Casablanca",
    "itinéraire": [
      {"ville": "Mohammedia", "heure": "09:00"},
      {"ville": "Rabat", "heure": "11:00"}
    ]
  },
  "camion_2": {
    "départ": "Rabat",
    "itinéraire": [
      {"ville": "Salé", "heure": "13:30"}
    ]
  }
}
```

---

## 2. Extraction de données d’un document

### Description
Convertit un texte structuré en JSON pour faciliter l’exploitation côté backend.

### Exemple de code
```java
String document = "Client: Ahmed Benkrara\nDate: 04/11/2025\nMontant: 2300 MAD\nStatut: Payé";
String prompt = "Transforme ce document en JSON avec les champs client, date, montant et statut.\n" + document;
String result = chatClient.prompt(prompt);
System.out.println(result);
```

### Exemple de réponse
```json
{
  "client": "Ahmed Benkrara",
  "date": "04/11/2025",
  "montant": 2300,
  "statut": "Payé"
}
```

---

## 3. Analyse de sentiment

### Description
Analyse le sentiment d’un texte pour déterminer s’il est positif, neutre ou négatif.

### Exemple de code
```java
String text = "J'adore ce produit, il fonctionne parfaitement !";
String prompt = "Analyse le sentiment de ce texte : " + text;
String sentiment = chatClient.prompt(prompt);
System.out.println(sentiment);
```

### Exemple de réponse
```
Sentiment positif
```

---

## 4. Génération de recommandations personnalisées

### Description
Propose des produits adaptés en fonction du profil d’un client.

### Exemple de code
```java
String profile = "Client : 28 ans, développeur, passionné de technologie et productivité.\nPropose 3 produits adaptés.";
String recommendations = chatClient.prompt(profile);
System.out.println(recommendations);
```

### Exemple de réponse
```
1. Montre connectée
2. Clavier mécanique
3. Application de gestion de tâches
```

---

## 5. Résumé de texte

### Description
Résume automatiquement un texte en une seule phrase.

### Exemple de code
```java
String article = "Spring AI est un framework qui simplifie l'intégration de l'intelligence artificielle dans les applications Spring. Il permet d'utiliser facilement des modèles OpenAI, Azure et autres pour générer du texte, analyser des documents et automatiser des tâches.";
String prompt = "Résume ce texte en une phrase :\n" + article;
String summary = chatClient.prompt(prompt);
System.out.println(summary);
```

### Exemple de réponse
```
Spring AI facilite l'utilisation de modèles IA dans les applications Spring pour générer du texte et analyser des documents.
```
