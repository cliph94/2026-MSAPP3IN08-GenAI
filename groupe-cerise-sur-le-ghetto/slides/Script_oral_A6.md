# A6 G15 : déroulé de soutenance

Durée cible : 4 min 20. Si le temps est plus court, gardez la question, le graphique, le vote et la conclusion. Aucun appel réseau ni clé API n’est nécessaire pour le vote.

| Temps | Écran | Quoi faire |
| --- | --- | --- |
| 0:00–0:25 | Titre | Poser la question : « Peut-on changer la façon de dire quelque chose sans changer ce qu’on dit ? » |
| 0:25–0:55 | Style et faits | Donner un exemple : « dix jours ouvrés » ne doit pas devenir « dix jours » pour faire plus court. |
| 0:55–1:35 | Protocole | Expliquer simplement : mêmes 40 textes, deux consignes et quatre objectifs, soit 320 réécritures. Qwen génère ; DeepSeek juge sans voir le nom de la méthode. Résultats comparés sur les 32 textes mis de côté pour le test. |
| 1:35–2:15 | Résultats | Montrer lisibilité, 15 contre 23 sur 32 ; puis longueur, 16 contre 0. La version structurée aide sur la lisibilité et dépasse la cible de réduction sur la longueur. |
| 2:15–2:50 | Vote | Ouvrir [Demo_A6.html](Demo_A6.html) en local ou utiliser les deux écrans du diaporama. Lire le cas des horaires et demander « Qui pense qu’un fait manque ? ». Attendre cinq secondes. |
| 2:50–3:10 | Révélation | Sur l’écran suivant, montrer que 8 h est écrit. Le juge l’avait signalé à tort. |
| 3:10–3:45 | Contrôle exploratoire | La seconde IA, sans accès aux verdicts initiaux pendant la cotation, est d’accord avec le verdict final sur 6 cas sur 16 et avec DeepSeek seul sur 8. Un accord entre IA ne mesure pas l’exactitude. |
| 3:45–4:20 | Conclusion | « On choisirait la consigne en fonction du résultat recherché et on vérifierait les cas où le sens est important. » Préciser que la validation humaine reste à faire. |

## Si le jury demande

- **Pourquoi 0 sur la longueur ?** L’objectif n’était pas « le plus court possible ». La cible était une plage et certaines réécritures sont trop courtes. Le résultat conjoint demande d’atteindre la cible et de conserver les faits.
- **Est-ce que la structure de la consigne suffit à expliquer le gain ?** Non : la consigne structurée reçoit aussi les faits explicites. Le test ne sépare pas les deux changements.
- **Pourquoi un autre modèle pour évaluer ?** Pour que le générateur et l’évaluateur aient des rôles distincts et masquer la méthode au juge. Cela n’en fait pas une vérité de référence.
- **Est-ce 320 textes différents ?** Non. 40 textes, 8 sorties chacun : 2 méthodes, 4 objectifs. 32 textes de test donnent 32 observations pour chaque paire méthode/objectif.
- **Que mesure la similarité ?** Une estimation du juge, pas une distance calculée à partir d’embeddings.
- **À quoi ressemble un faux positif ?** « Aucun versement immédiat n’est garanti » devient « il ne sera pas immédiat ». Le montant et le délai restent, mais une absence de garantie devient une certitude.
- **Qu’est-ce qui a été fait avec une IA ?** L’assistance au développement et à la documentation figure dans le README. Les 320 sorties enregistrées sont réelles, les textes sont synthétiques, et la seconde cotation est une contre-relecture IA exploratoire. Les annotations humaines et la trace des contributions restent à fournir.
- **Que montrer si internet ne fonctionne pas ?** Les deux écrans du cas 08. La démo HTML fonctionne aussi hors ligne à partir des cas enregistrés.

Sources : [prototype intégré et retour enseignant](https://github.com/jsboigeEPF/2026-MSAPP3IN08-GenAI/pull/11#issuecomment-7212637285), [README et données du groupe](../README.md).
