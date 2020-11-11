---
title: B612 - Une police de caractères open-source optimisée pour les écrans de cockpit
date: 2020-03-19T16:22:49+09:00
draft: false
categories:
- Software
- Aeronautique
- Informatique
tags:
- Engineering
---

<style>
    @font-face { font-family: B612; src: url('documents\B612-Regular.ttf'); } 
</style>

Les habitués des cockpits, les programmeurs et bien d’autres personnes le savent: le choix d’une mauvaise police de caractères diminue la lisibilité et est source d’erreur.  

Petit exemple, avec la police de caractères actuelle, faites vous bien la différence:
- entre I (i majuscule) et l (L minuscule); 
- entre B et 8;
- entre O (la lettre) et 0 (zéro)? 

La réponse n’est pas si simple comme vous pouvez le constater de vous-même.  
Ces petites erreurs de lecture sont généralement peu handicapantes dans un contexte standard (tel que la lecture de votre quotidien en ligne). Dés lors que l’on est dans un contexte de stress, les choses peuvent ne pas devenir aussi claire et générer de réelles erreurs, occasionnant encore plus de stress qui elles même occasionnent plus d’erreurs, etc.  

Forts de ce constat (connu depuis longtemps, tout du moins depuis que les écrans sont incorporés dans les cockpits, c’est-à-dire aux environs des années 1980), les constructeurs et les équipementiers ont toujours travaillé pour augmenter la lisibilité.  

C’est avec l’objectif d’améliorer la lecture et donc de réduire les erreurs humaines que Airbus a demandé à l’ENAC *la conception et à l’évaluation opérationnelle d’une police de caractères aéronautique* destinée à l’affichage des informations sur l’ensemble des écrans du cockpit pour les futurs programmes Airbus.  

L’ENAC a remis à Airbus en 2013 la police de caractères **AI-B612**. Cette police a été rendue opensource le 17 juin 2017. Elle est donc accessible et utilisable sous licence Eclipse depuis le site [Polarsys – AI-B612](https://projects.eclipse.org/projects/polarsys.b612) et [Github/polarsys/B612](https://github.com/polarsys/b612).  

L'usage de la police B612, permet de faire la différence:
- <span style="font-family: B612;"> entre I (i majuscule) et l (L minuscule)</span>
- <div style="font-family: B612;"> entre O (la lettre) et &#xE007 (zéro)</div>

Il y a également quelques pictogrammes sympas:
<p style="font-family: B612;">&#x2708 &#xE000 &#xE001 &#xE002 &#xE003 &#xE004 &#xE020 &#xE021 &#xE022 &#xE023 &#xE024 &#xE025 &#xE026 &#xE027 &#xE028 &#xE029 &#x26A1<p>

Les fidèles lecteurs de Saint Exupery reconnaitront sans aucun souci le petit clin d’œil (*B612* est le nom de l’astéroide d’où serait originaire le petit Prince).  

Si vous voulez en savoir plus sur cette police, je vous invite à lire le document [B612 – Leaffleet](https://github.com/polarsys/b612/blob/master/docs/B612-Leaflet.pdf).
La police et diverses informations sont disponibles sur [Github/polarsys/B612](https://github.com/polarsys/b612).  

Licences:
 - Eclipse Public License https://www.eclipse.org/legal/epl-v20.html 
 - Eclipse Distribution License http://www.eclipse.org/org/documents/edl-v10.php  
 - SIL Open Font License v1.1 https://scripts.sil.org/OFL  

Source: 
 - http://www.enac.fr/fr/une-police-realisee-par-les-chercheurs-de-lenac-recoit-une-etoile-du-design