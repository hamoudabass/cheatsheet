# Le workflow universel pour ajouter n'importe quel nouveau logiciel à tes dotfiles
imaginons que tu viennes d'installer un nouveau logiciel (appelons-le "<logiciel>") et que sa configuration se trouve dans ~/.config/<logiciel>/config.conf.

## Étape 1 : Créer la structure dans tes dotfiles
Tu te places dans ton dossier ~/dotfiles et tu crées l'arborescence qui imite exactement celle de ton système.

```bash
cd ~/dotfiles
mkdir -p <logiciel>/.config/<logiciel>
```

## Étape 2 : Déplacer le fichier d'origine
Tu coupes le fichier de configuration officiel du système pour le mettre à l'abri dans tes dotfiles.

```bash
mv ~/.config/<logiciel>/config.conf ~/dotfiles/<logiciel>/.config/<logiciel>/
```

## Étape 3 : Nettoyer le dossier d'origine
Pour éviter que Stow ne crée de conflits, le dossier d'origine dans ~/.config/ doit être vide ou supprimé.

```bash
rm -rf ~/.config/<logiciel>
```

## Étape 4 : Activer avec Stow
Tu laisses Stow recréer le lien symbolique parfait.

```bash
cd ~/dotfiles
stow <logiciel>
```
