# CLAUDE.md — SYSTÈME DE GESTION & CHAÎNE NUMÉRIQUE BATIDESC SARL

## 1. Identité officielle (configuration centrale unique)
Toutes les pages, rapports PDF, devis, bons de réception, attachements, PV et dossiers de soumission lisent ces valeurs depuis un fichier de configuration unique :
- Raison sociale : BATISSEURS DES DESTINS ET CONFLUENCES SARL (sigle : BATIDESC)
- Slogan : « Construisons l'avenir ensemble ! »
- Forme juridique : SARL pluripersonnelle (OHADA) · Capital social : 2 500 000 CDF
- RCCM : CD/KGA/RCCM/24-B-00028
- Id. Nat. : 15-J6100-N49557X (strictement avec deux zéros)
- NIF : A2633413Y
- Agrément ITPR : N° 0434/EC-C/04-24/KN (catégorie C, valable jusqu'au 09/09/2027)
- Bureaux : 52, avenue Cocotier, Q/Plateau, C/Kananga, Kasaï-Central, RD Congo
- Contacts : (+243) 891 053 113 · (+243) 825 185 006 · batidescgroup@gmail.com · batidesc@outlook.fr
- Compte bancaire USD : Trust Merchant Bank S.A. (TMB), agence de Tshikapa, RIB 00017-23200-96056970001-03, SWIFT TRMSCD3L (paiements clients exclusivement par virement sur le compte de la société ; compte CDF paramétrable)
- Charte graphique : appliquer strictement le projet Claude « charte graphique » (bleu marine, jaune/or, bleu vif, titres bâton en capitales).

## 2. Philosophie produit & discipline d'interface
- Règle centrale : « Saisir une seule fois, prouver chaque franc et chaque brique, et fonctionner même sans réseau. »
- Standard d'ordre et de sobriété (inspiré des systèmes institutionnels rigoureux comme ceux de l'Église de Jésus-Christ des Saints des Derniers Jours) : navigation épurée à intitulés stables entre bureau, tablette et site web, beaucoup d'espace blanc, séparation systématique entre saisie, rapprochement et validation.
- Nomenclature uniforme obligatoire sur chaque enregistrement et PDF : `BTD-AAAA-PROJET-TYPE-NNN` (ex. `BTD-2026-MTC-ATT-001`, `BTD-2026-MTC-AUD-001`, `BTD-2026-VIN-REC-001`).

## 3. Structure métier des projets
Chaque dossier porte trois axes indépendants :
1. Origine du dossier (`origine`) :
   - `client_direct` : demande entrante au bureau ou via le formulaire du site vitrine.
   - `soumission` : appel d'offres en ligne (travaux d'environnement), marché public de l'État ou partenaire institutionnel (ex. Église de Jésus-Christ des Saints des Derniers Jours, Témoins de Jéhovah). Champs dédiés : organisme, référence DAO, date limite de dépôt, montant soumissionné, statut (`en_preparation`, `depose`, `gagne`, `non_retenu`).
2. Mission active (`type_mission`, distinctes mais reliables) :
   - `conception_architecturale` : fidélisation et validation horodatée des idées/esquisses du client (`V1`, `V2`, `V3`), facturation d'honoraires d'études, et action explicite « Convertir en contrat de construction » uniquement si le client confie aussi les travaux.
   - `construction_entrepreneur` (bâtiment et environnement) : rattachée à un contrat écrit (référence, clauses clés, durée, modalités de réception).
3. Régime des matériaux (`regime_materiaux`, sur les contrats de construction) :
   - `tout_confie` : BATIDESC fournit matériaux et main-d'œuvre (les achats avec reçu photo se déduisent du budget du lot).
   - `materiaux_client` : le client achète et livre tout ou partie des matériaux (les réceptions exigent quantité, lot et photo du bon/matériau, sans impacter la trésorerie BATIDESC).

Domaines d'intervention (6 catégories de référence) :
1. Études et conception
2. Construction neuve
3. Réhabilitation et entretien
4. Eau, assainissement et énergie
5. Fourniture de matériaux
6. Conseil et gestion de projet

Lots de budget par défaut (modifiables par projet) :
- Études, relevés et implantation
- Terrassement et fondations
- Maçonnerie, béton armé et blocs
- Charpente, toiture et étanchéité
- Électricité et alimentation solaire
- Plomberie, eau et assainissement
- Menuiseries, carrelage, peinture et finitions
- Fourniture et transport de matériaux

## 4. Les 5 écrans de base (Phase 1)
Bureau (ordinateur) :
1. Clients, demandes et soumissions (onglet Clients directs : `a_rappeler`, `devis_envoye`, `signe`, `refuse` ; onglet Soumissions / Appels d'offres).
2. Contrats, honoraires et budget par lot (en conception : versions d'idées validées + échéancier d'honoraires ; en construction/environnement : contrat écrit, régime matériaux et budget prévu vs dépensé vs reste par lot).
3. Paiements et rapport client (honoraires d'études, décomptes de travaux par virement TMB, factures fournisseurs, export PDF officiel BATIDESC avec photos, signatures et solde).

Terrain (tablettes Android durcies Blackview Active 5 LTE, écran 8,68", mode PWA hors ligne) :
4. Journal et mesures du jour (`chef_chantier`) : saisie ultra-sobre des tâches, effectif, contrôle EPI, mesures brutes par poste, photos compressées et signature tactile.
5. Magasin, dépenses et livraisons (`magasinier`, et achats terrain autorisés selon affectation) : entrées en stock (`achat_batidesc` ou `materiaux_client`), sorties de stock affectées à un chantier et un lot, photo justificative obligatoire et signature tactile.

## 5. Sécurité par grade côté serveur (5 grades étanches)
Contrôle d'accès appliqué strictement côté serveur (jamais uniquement en masquant des boutons) :
- `direction` (Gérante : TSHITUKA NTUMBA Noëlla ; Associé fondateur, chef de projet & BIM : TSHIMANGA NGALAMULUME Roger ; Directeur technique : TUBADI MANDE Emery) : accès intégral, validation des devis/contrats, verrouillage des budgets, gestion des comptes, lecture et clôture signée des audits internes.
- `admin_finance` (DAF : HOKEN'S KATONKOLA Floribert ; Comptable : OKAKO BEMBE Dorcas) : gestion clients/soumissions, brouillons de devis, saisie et pointage des paiements, validation des reçus, lecture déléguée des audits, sans suppression définitive.
- `supervision` (Ingénieur superviseur : TSHIMANGA NTUALA Victor ; Conducteur des travaux : MFUAMBA KABINDA Albert) : lecture des quantités par lot (sans marges confidentielles), suivi d'avancement, visa technique des journaux et attachements.
- `chef_chantier` : accès limité à ses chantiers affectés pour saisir ses mesures brutes, le journal du jour, les photos et sa signature tactile. Aucun accès aux prix, marges, comptabilité, mouvements du magasinier ni résultats d'audit.
- `magasinier` : accès limité à ses chantiers affectés pour saisir les entrées en magasin (`achat_batidesc` ou `materiaux_client`) et les sorties vers un lot, avec photo et signature tactile. Aucun accès aux mesures/attachements du chef de chantier, prix de vente client ni résultats d'audit.

## 6. Saisie terrain minimaliste, calcul silencieux et audit interne
- UX terrain neutre (ne rien faire suspecter) : les écrans `chef_chantier` et `magasinier` sont dépouillés, à gros boutons lisibles au soleil, sans prix, sans alerte d'écart, sans compteur d'audit ni formule affichée.
- Calcul automatique silencieux (`regles_calcul_postes`) : paramétré par le bureau (ex. `Maconnerie bloc 15` épaisseur `0.15 m`, `Maconnerie bloc 20` épaisseur `0.20 m`, `Fouilles`, `Beton`, `Enduit/Carrelage`). Le chef de chantier saisit uniquement les cotes brutes (ex. `longueur_ml`, `hauteur_m`, `nombre`) ; l'application calcule silencieusement `surface_m2` et `volume_m3` et génère automatiquement un `attachement_journalier` simple et propre, exportable en PDF.
- Séparation des tâches et audit interne (`audits_internes`) : `magasinier` et `chef_chantier` saisissent à l'aveugle dans deux couloirs séparés. Côté serveur uniquement, comparer les sorties déclarées par le `magasinier` avec la consommation théorique déduite des ouvrages mesurés chez le `chef_chantier` (ratios paramétrables dans `regles_calcul_postes`). Dès qu'un écart dépasse le seuil de tolérance, ne rien afficher sur les tablettes : ouvrir automatiquement un dossier dans `audits_internes` (`ouvert` -> `en_verification` -> `cloture`) liant en lecture seule les déclarations, photos et signatures des deux parties jusqu'à clarification signée par `direction`.

## 7. Intégrité des données, hors ligne et signature tactile
- Ajout seul sur les données sensibles : aucun `DELETE` sur les écritures financières, dépenses, mouvements de stock, attachements, audits ni signatures. Toute correction crée une écriture ou un acte rectificatif lié à l'original (auteur, motif, horodatage).
- Hors ligne (Kananga) : stockage local persistant sur tablette Android, compression automatique des photos avant envoi et synchronisation silencieuse dès le retour du réseau 4G/Wi-Fi.
- Signature physique sur écran (`signatures`) : composant tactile plein écran (Pointer Events, utilisable au doigt même avec écran légèrement humide ou gants fins), export PNG/SVG léger.
  - Signataire interne : vérification obligatoire du code PIN personnel à 4 chiffres avant de signer.
  - Signataire tiers (livreur, fournisseur, représentant client) : nom complet, fonction et téléphone obligatoires.
  - Champs figés : `id`, `type_acte`, `id_acte`, `type_signataire` (`interne` | `tiers`), `utilisateur_id`, `nom_complet`, `fonction`, `telephone`, `image_signature`, `signe_le_local`, `synchronise_le`, `latitude`, `longitude`, `appareil_id`, `hash_contenu_signe`.
  - Tout acte signé passe immédiatement en lecture seule côté serveur ; la signature (trait + nom + fonction + date/heure) s'imprime automatiquement dans les PDF officiels BATIDESC SARL.

## 8. Feuille de route évolutive (Phases 2 à 4 — prévoir les clés étrangères propres dès la Phase 1)
- Phase 2 : Chambre des idées (validation client horodatée des versions d'esquisses), Passeport chantier privé par QR code en lecture seule (sans marges internes) et Audit anti-doublon silencieux côté serveur (empreinte hash photo + vérification GPS par rapport au périmètre du chantier).
