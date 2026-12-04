# Titan Game — cadre pour Claude Code

Jeu perso, non commercial. Le but : prendre plaisir à se déplacer en 3D avec des grappins dans une ville attaquée par des titans. Le ressenti du déplacement passe avant tout le reste.

Échanges en français. Code, noms de fichiers et commentaires en anglais.

## Décisions actées

- **Moteur** : Godot 4.7, GDScript uniquement (pas de C#), rendu Forward+.
- **Plateforme** : PC, clavier + souris. Export web éventuel plus tard.
- **Caméra** : 3e personne.
- **Contrôles** : déplacement ZQSD/WASD (touches physiques, pour marcher en AZERTY et QWERTY), clic gauche / clic droit = grappin gauche / droit, Espace = gaz.
- **Direction artistique** : low-poly en cel-shading (couleurs unies, contours, ambiance anime). Géométrie et shaders générés en code tant que c'est possible. Assets externes uniquement en `.glb`, rangés dans `assets/`.
- **Univers** : ambiance clairement inspirée d'Attack on Titan (ville fortifiée derrière de hauts murs, titans humanoïdes, équipement à grappins, corps d'éclaireurs), mais designs, noms et emblèmes originaux. Ne jamais reprendre les personnages, titans ou symboles officiels de la série.
- **Physique du joueur** : faite à la main (CharacterBody3D + corde/ressort codés), pas de moteur ni d'addon externe. Ressenti avant réalisme.

## Périmètre actuel : proto v0

- **Dedans** : ville procédurale (blocs), deux grappins, balancement, boost au gaz avec jauge, 2-3 titans lents avec une nuque à trancher.
- **Dehors (pas maintenant)** : menus, son, scénario, IA élaborée, multijoueur, sauvegarde.

Ne pas élargir le périmètre sans accord explicite.

## Règles de travail

- Toujours la solution la plus simple qui marche. Pas d'architecture anticipée.
- Tous les paramètres de ressenti (gravité, portée et force des grappins, élasticité de la corde, boost, consommation de gaz, sensibilité et FOV caméra) regroupés en un seul endroit et réglables à chaud dans un panneau debug en jeu (touche F1).
- Après chaque changement, vérifier que le projet se lance sans erreur, en headless :
  `<godot> --headless --path . --quit-after 120`
  Godot n'est souvent pas dans le PATH : au premier besoin, demander à l'utilisateur le chemin de son binaire, puis le noter ci-dessous.
- Claude ne peut pas juger le ressenti : après un changement de gameplay, dire à l'utilisateur quoi tester et quels paramètres ajuster.

## Environnement local

- Binaire Godot : _à renseigner_

## Structure

- `scenes/` : scènes `.tscn` (`main.tscn` = point d'entrée, à créer avec le proto)
- `scripts/` : GDScript
- `shaders/` : `.gdshader` (cel-shading, contours…)
- `assets/` : modèles `.glb`, textures, sons
