Voici un **README d’environ 500 mots**, rédigé professionnellement, basé directement sur ton fichier **index.html** .

---

# BOUTIN — Boutique de Livres

Projet Front-End en HTML + Tailwind CSS

## Introduction

BOUTIN est une interface web moderne destinée à la présentation et à la vente de livres. Le projet met l’accent sur une expérience utilisateur fluide, une mise en page responsive et une identité visuelle forte basée sur plusieurs jeux de couleurs harmonieuses (nuances de hsl). Le site utilise principalement **HTML5**, **Tailwind CSS**, **Font Awesome**, **Bootstrap Icons**, ainsi qu’un fichier CSS externe pour des personnalisations supplémentaires.

Il s’agit d’un template de boutique de livres complet, comprenant un header interactif, un système de sidebar responsive, plusieurs sections produits, un blog, un espace newsletter et un footer détaillé. Le projet peut être utilisé comme base pour un e-commerce, un site de bibliothèque ou une vitrine d’édition.

---

## Technologies utilisées

### Tailwind CSS

Le framework CSS utilitaire constitue la base du design. Il permet de gérer rapidement le layout, les marges, le responsive, les couleurs personnalisées et les effets interactifs (hover, scale, transition).

### Icônes

Le projet importe deux bibliothèques :

* **Bootstrap Icons**
* **Font Awesome 6**

Ces icônes assurent un affichage moderne pour les boutons, catégories, interactions utilisateur et éléments décoratifs.

### CSS externe

Un fichier `style.css` complémentaire permet d’ajouter des styles personnalisés comme `btn1`, `btn1-hover`, `box-shadow1`, ou encore des effets non disponibles directement dans Tailwind.



## Structure générale du projet

### 1. **Header et Navigation**

La navigation comprend une barre de recherche stylisée, le logo de la boutique et des icônes utilisateur (favoris, sauvegardes, profil).
Sur mobile, un **menu hamburger** active une sidebar grâce à un système basé sur un input checkbox (`peer` + `peer-checked`), une technique courante pour créer un menu sans JavaScript.

### 2. **Hero Section**

Une première bannière met en avant un événement (“Books Event 2019”), une promotion (-20%) et une image de livre. Elle est suivie d’un second encart affichant une réduction de -50%.

### 3. **Catégories**

Une série de cinq catégories présentées sous forme de cartes avec icône, effet hover et transition animée (`scale-110`, `group-hover`), démontrant l’utilisation avancée de Tailwind.

### 4. **Produits en vedette**

Les livres sont présentés dans différentes sections : Featured, Best Selling, Special Offers.
Chaque carte produit inclut :

* Image
* Titre et auteur
* Évaluation par étoiles
* Prix
* Bouton d'ajout au panier

### 5. **Sections promotionnelles**

Trois grandes cartes mettent en avant des livres avec un message marketing :

> “Get 20% off on your first order”

### 6. **Blog**

Une section dédiée présente plusieurs articles, chacun illustré par une image et des informations telles que la date et la catégorie.

### 7. **Newsletter**

Un encart coloré invite les utilisateurs à rester connectés via une newsletter.

### 8. **Footer**

Le footer est riche en contenu :

* Informations de contact
* Liens rapides (Contact, About Us, Track Order…)
* Section “My Account”
* Images Instagram
* Réseaux sociaux


## Responsive Design

Grâce à Tailwind, le site est entièrement responsive :

* Disposition en grille sur mobile
* Structure en colonnes sur desktop
* Sidebar optimisée pour petits écrans


## Conclusion

Ce projet représente une base solide pour une boutique de livres ou tout autre site e-commerce graphique. L’association de Tailwind, d’icônes modernes et d’un HTML structuré permet un rendu professionnel, cohérent et facile à maintenir.
Son architecture peut être enrichie avec un backend, un système d’authentification ou un panier dynamique afin de le transformer en plateforme complète.





![projet](capture1.png)