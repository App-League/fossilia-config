# Fossilia : réglages à distance

L’app lit `fossilia.json` à chaque démarrage. Un changement arrive au démarrage suivant, sans mise à jour.
**L’app lit la copie du dépôt `App-League/fossilia-config`.** Celle du dépôt de l’app sert seulement aux tests : la modifier ne change rien chez les joueurs.
Ce fichier est public : aucun secret, aucune donnée de joueur.

| Réglage | Sens | Limites |
| --- | --- | --- |
| `energy.max` | Barre pleine | 6 à 100 |
| `energy.recharge_minutes` | Minutes pour regagner 1 d’énergie | 1 à 1440 |
| `energy.five_right_bonus` | Bonus après 5 bonnes réponses de suite | 0 à la barre pleine |
| `energy.dust_off_bonus` | Bonus de la révision, une fois par jour | 0 à la barre pleine |
| `ads.enabled` | Affiche les ads | `true` ou `false` |
| `ads.per_day` | Ads par jour | 0 à 2 |
| `ads.energy_video_enabled` | Vidéo contre énergie | `true` ou `false` |
| `ads.energy_video_reward` | Énergie gagnée par la vidéo | 0 à 100 |
| `prices.yearly_usd`, `prices.monthly_usd` | Prix affichés si le store n’en donne pas | Plus de 0, moins de 200 par an et 50 par mois |

- Une valeur hors limites ou un fichier mal écrit : l’app l’ignore en entier et garde les derniers réglages valides.
- Sans réseau : derniers réglages reçus, sinon ceux livrés avec l’app.
- Ne déplace pas ce fichier et ne le renomme pas : les versions installées le cherchent à cette adresse.
