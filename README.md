# FurCash

Une caisse pour vendre des goodies et des billets d'événement, sous Windows.

## En images

![Écran de vente avec un panier rempli](captures/caisse.png)
Vendre : on touche les articles et les billets, le panier et le ticket se remplissent.

![Paiement en espèces](captures/paiement.png)
Encaisser : on choisit le mode de règlement, la caisse calcule la monnaie à rendre.

![Événements et billets](captures/evenements.png)
Préparer ses événements : date, lieu, jauge et billets en vente.

![Historique des commandes](captures/historique.png)
Retrouver une vente pour la réimprimer, l'annuler, faire un retour ou une facture.

![Livre des recettes et registre des achats](captures/registres.png)
En usage professionnel, suivre ses recettes et noter ses achats, puis exporter en CSV.

![Facture d'une vente](captures/facture.png)
Imprimer une facture ou l'enregistrer en PDF.

## Ce qu'elle fait

- Vente, paiement et monnaie à rendre. Espèces, carte, virement, chèque, PayPal ou Wero : FurCash note le mode de règlement, elle n'encaisse pas la carte elle-même.
- Catalogue, stock et billets à code.
- Historique, annulations, retours et factures.
- Ouverture et fermeture de caisse, avec comptage des espèces.

## Deux usages

**Personnel** (par défaut) : les ventes entre particuliers.

**Professionnel**, pour une micro-entreprise sans TVA : nom « EI », adresse et SIREN sur les tickets et les factures, avec la mention « TVA non applicable, art. 293 B du CGI » ; livre des recettes, registre des achats et totaux par jour pour l'e-reporting, exportables en CSV. FurCash n'envoie rien à l'administration.

## FurCash n'est pas une caisse certifiée

Elle n'a ni certificat ni attestation, et ne gère pas la TVA. Elle ne remplace pas vos démarches : vérifiez les obligations qui s'appliquent à votre situation.

## Installer

Téléchargez `FurCash-Installation-x.y.z.exe` dans la [dernière version](https://github.com/NitraFox/FurCash/releases/latest) puis lancez-le, ou installez FurCash depuis [Fur Suite](https://github.com/NitraFox/FurSuite).

## Matériel

Une imprimante ticket Epson en USB (essayée avec une TM-T20II) et, si vous voulez, un tiroir-caisse branché dessus. Sans imprimante, la vente reste possible et les tickets attendent.

## Mode d'emploi

Le [wiki](https://github.com/NitraFox/FurCash/wiki) explique la vente, les billets, la clôture, l'usage professionnel et le matériel.

## À savoir

Ce dépôt ne contient que les versions publiées, pas le code source. Les captures montrent des données inventées.
