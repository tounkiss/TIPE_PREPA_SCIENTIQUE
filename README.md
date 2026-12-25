# Échangeur de chaleur air-air à faible coût (TIPE)

TIPE réalisé en classes préparatoires scientifiques (PCSI/PC, Lycée Pierre de La Ramée, Saint-Quentin), 2024-2025.

## Problématique

Comment concevoir un échangeur de chaleur air-air compact et à faible coût, capable de limiter les pertes de chaleur liées à la ventilation, en réchauffant l'air extérieur entrant jusqu'à une température proche de celle de la pièce ?

## Principe

Aérer une pièce en hiver fait entrer de l'air froid et perdre de la chaleur. L'idée est de récupérer la chaleur de l'air qui sort de la pièce pour réchauffer l'air frais qui entre, **sans mélanger les deux flux** :

- l'air chaud sortant circule **autour** de canettes en aluminium ;
- l'air froid entrant circule **à l'intérieur** des canettes ;
- la chaleur passe de l'un à l'autre par **conduction** dans l'aluminium et par **convection forcée** grâce aux ventilateurs.

## Réalisation

- **Conception** inspirée du tutoriel Instructables [« Air heat exchanger made from soda cans and PVC pipe »](https://www.instructables.com/Air-heat-exchanger-Made-from-soda-cans-and-pvc-pip/).
- **Fabrication** : canettes en aluminium (λ = 237 W·m⁻¹·K⁻¹) assemblées dans un tube en PVC, isolation thermique, ventilateurs.
- **Instrumentation** : quatre capteurs de température, relevés chaque seconde :
  - **F** : air froid qui entre (source froide)
  - **S** : air qui sort de l'échangeur vers la pièce
  - **A** : air ambiant de la pièce
  - **R** : air rejeté après être passé dans l'échangeur

## Résultats

Moyennes sur l'ensemble des mesures :

| Capteur | Température moyenne |
|---|---|
| Air froid entrant (F) | 8,8 °C |
| Air entrant dans la pièce après l'échangeur (S) | 22,0 °C |
| Air ambiant (A) | 22,4 °C |

L'air froid est réchauffé de plus de 13 °C en traversant l'échangeur. L'efficacité vaut :

η = (S − F) / (A − F) = (22,01 − 8,77) / (22,40 − 8,77) ≈ **97 %**

## Bilan thermique

Paramètres : section de passage A = 48 cm², vitesse de l'air v = 0,3 m/s, masse volumique de l'air ρ = 1,225 kg/m³, capacité thermique massique cp = 1005 J·kg⁻¹·K⁻¹.

| Grandeur | Calcul | Résultat |
|---|---|---|
| Débit volumique | Q = A × v = 48 × 10⁻⁴ × 0,3 | 1,44 × 10⁻³ m³/s (≈ 5,2 m³/h) |
| Débit massique | ṁ = ρ × Q = 1,225 × 1,44 × 10⁻³ | 1,76 × 10⁻³ kg/s |
| Échauffement de l'air froid | ΔT = S − F = 22,01 − 8,77 | 13,24 °C |
| Puissance échangée | Φ = ṁ × cp × ΔT | ≈ **23 W** |

L'échangeur récupère donc environ 23 W de chaleur, qui sinon seraient perdus à chaque renouvellement d'air.

## Difficultés rencontrées

- La fixation des ventilateurs
- L'isolation de la source froide

## Pistes d'amélioration

- Améliorer l'isolation pour limiter les pertes
- Étudier l'influence du débit d'air sur les performances

## Ce que j'ai travaillé

- Conception et fabrication d'un prototype à partir de matériaux simples
- Mise en place des capteurs et acquisition des mesures
- Traitement des données dans un tableur et tracé des courbes
- Bilan thermique : débit d'air, puissance échangée, efficacité

## Présentation

La présentation complète est dans [`docs/TIPE_echangeur_presentation.pdf`](docs/TIPE_echangeur_presentation.pdf).

## Autrice

Aissata Tounkara – élève ingénieure en Systèmes Robotiques et Interactifs à l'UPSSITECH
