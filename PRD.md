# Health Connect Export — PRD

## Vision
Une app Android minimaliste qui lit les données de Google Health Connect et les exporte directement vers l'API hermes-web (martinfournier.com).

## Problème
Les données de santé (Arboleaf, Garmin) sont accessibles sur le téléphone via Health Connect mais doivent être exportées manuellement en XLSX/CSV. Aucune intégration directe avec hermes-web.

## Solution
App Android Kotlin/Compose avec Health Connect SDK :
1. Lecture des body measurements (poids, body fat, BMI, muscle %, eau %, bone mass, visceral fat, BMR, metabolic age, protéines %)
2. Lecture des activity data (pas, calories actives/totales, distance, fréquence cardiaque)
3. Envoi direct via HTTP POST à l'API hermes-web
4. Config : URL API + token + email

## Non-goals
- Pas de stockage local complexe (envoi direct)
- Pas de synchro automatique en arrière-plan (export manuel)
- Pas d'UI sophistiquée

## User Flow
1. Ouvrir l'app → écran principal
2. Configurer URL API + token + email (une fois)
3. Choisir date début/fin
4. Sélectionner types de données (body / activity / les deux)
5. Appuyer sur "Exporter"
6. L'app lit Health Connect → génère CSV(s) → envoie à API → affiche résultat

## Data Mapping

### Body Measurements → `health_connect_body` table
| Champ API | Health Connect Type | Unité |
|-----------|-------------------|-------|
| date | MeasureTime | Y-m-d |
| weight_kg | Weight | kg |
| body_fat_pct | BodyFat | % |
| bmi | BMI | |
| muscle_mass_pct | LeanMass | % |
| water_pct | BodyWaterMass | % |
| bone_mass_kg | BoneMass | kg |
| visceral_fat | VisceralFat | |
| bmr_kcal | BasalMetabolicRate | kcal |
| metabolic_age | MetabolicAge | |
| protein_pct | Protein | % |
| height_cm | Height | cm |

### Activity Data → `health_connect_activity` table
| Champ API | Health Connect Type | Unité |
|-----------|-------------------|-------|
| date | | Y-m-d |
| steps | Steps | count |
| active_calories | ActiveCaloriesBurned | kcal |
| total_calories | TotalCaloriesBurned | kcal |
| distance_m | Distance | m |
| heart_rate_avg | HeartRate | bpm |
| heart_rate_max | HeartRate | bpm |
| resting_heart_rate | HeartRate | bpm |

## Stack
- **Frontend** : Kotlin 2.0, Jetpack Compose, Health Connect SDK (Android 14+)
- **Backend** : PHP/Laravel (hermes-web)
- **Transport** : HTTP REST + Bearer token
- **Format** : CSV inline dans JSON (matching parser actuel)

## Security
- Token API stocké dans SharedPreferences encryptées (EncryptedSharedPreferences)
- Health Connect permissions demandées à l'installation
- Aucune donnée stockée sur le device après export
