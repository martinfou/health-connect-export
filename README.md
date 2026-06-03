# Health Connect Export

> App Android minimaliste qui lit Google Health Connect et exporte vers [hermes-web](https://github.com/martinfou/hermes-web).

## Problème

Les données de santé (Arboleaf, Garmin) sont accessibles sur le téléphone via Health Connect mais nécessitent un export manuel en XLSX/CSV. Aucune intégration directe avec l'infrastructure existante (hermes-web → health dashboard).

## Solution

App Android Kotlin/Compose qui :
1. Lit **body measurements** (poids, body fat, BMI, muscle mass, eau, bone mass, visceral fat, BMR, metabolic age, protéines) depuis Health Connect
2. Lit **activity data** (pas, calories, distance, fréquence cardiaque) depuis Health Connect
3. Envoie directement à l'API hermes-web via HTTP POST

## Stack

| Couche | Technologie |
|--------|-------------|
| **App** | Kotlin 2.0, Jetpack Compose, Health Connect SDK (Android 14+) |
| **Backend** | PHP/Laravel (hermes-web) |
| **Transport** | HTTP REST + Bearer token |
| **Format** | CSV inline dans JSON (matching parser existant) |

## PRD

Le [PRD complet](./PRD.md) détaille le data mapping, le user flow, et les non-goals.

## Status

📋 **Défini** — PRD approuvé, stack choisi. Code à écrire.

## Quick Start (à venir)

```bash
git clone https://github.com/martinfou/health-connect-export
# Ouvrir dans Android Studio
# Configurer API_URL + token dans l'app
# Build & run sur Android 14+
```

## API (hermes-web) ✅ Prêt

Le backend hermes-web a déjà :

| Endpoint | Méthode | Description |
|----------|---------|-------------|
| `/api/health/import` | POST | Import générique (body + activity) — `VerifyHealthToken` middleware |
| `/api/health/ping` | GET | Health check |
| `/health` | GET | Dashboard web existant |
| `/health/export-pdf` | GET | Export PDF |

**Tables DB existantes :** `health_connect_body`, `health_connect_activity`, `health_connect_blood_pressure`
**Models :** `HealthConnectBody`, `HealthConnectActivity`
**Parser :** `HealthConnectParser` (détection auto via `health_connect_` ou `hc_` prefix)

Les API endpoints sont opérationnels — l'app Android n'a qu'à envoyer ses données.

## Prochaines étapes

1. Scaffolding Android Studio (Kotlin/Compose)
2. Health Connect SDK integration + permissions
3. Body measurements reader
4. Activity data reader
5. HTTP client → hermes-web API
6. Settings screen (URL + token + email)
7. Herbes-web API endpoints
