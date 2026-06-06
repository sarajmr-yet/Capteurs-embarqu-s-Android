# Sensors Lab — Android

Application Android d'exploration des capteurs embarqués.

## Structure du projet

```
app/src/main/java/com/example/sensors/
│
├── MainActivity.java
├── fragments/
│   ├── SensorsListFragment.java       — Liste tous les capteurs disponibles
│   ├── SensorGraphFragment.java       — Graphe pour température, humidité, proximité, magnétique
│   ├── MotionSensorFragment.java      — Accéléromètre, gravité, gyroscope (x, y, z)
│   ├── StepCounterFragment.java       — Compteur de pas
│   ├── CompassFragment.java           — Boussole numérique
│   └── ActivityRecognitionFragment.java — Reconnaissance d'activité (marche, saut, stable...)
│
├── utils/
│   └── SensorFormatter.java           — Formatage des infos techniques d'un capteur
│
└── views/
    └── LineChartView.java             — Composant graphique personnalisé (sans lib externe)
```

## Capteurs couverts

| Menu | Capteur Android |
|------|----------------|
| Capteurs disponibles | `Sensor.TYPE_ALL` |
| Température | `TYPE_AMBIENT_TEMPERATURE` |
| Humidité | `TYPE_RELATIVE_HUMIDITY` |
| Proximité | `TYPE_PROXIMITY` |
| Magnetic | `TYPE_MAGNETIC_FIELD` |
| Accéléromètre | `TYPE_ACCELEROMETER` |
| Gravité | `TYPE_GRAVITY` |
| Gyroscope | `TYPE_GYROSCOPE` |
| Compteur de pas | `TYPE_STEP_COUNTER` |
| Boussole | `TYPE_ACCELEROMETER` + `TYPE_MAGNETIC_FIELD` |
| Reconnaissance d'activité | `TYPE_ACCELEROMETER` (filtre passe-bas) |

## Permission requise

```xml
<uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />
```

## Dépendances

- `androidx.appcompat:appcompat:1.6.1`
- `com.google.android.material:material:1.9.0`
- `androidx.fragment:fragment:1.6.1`
- `androidx.drawerlayout:drawerlayout:1.2.0`

## Ouvrir dans Android Studio

1. Ouvrir Android Studio
2. File → Open → sélectionner ce dossier `SensorsLab`
3. Attendre la synchronisation Gradle
4. Run sur un appareil physique (recommandé pour les capteurs réels)

> **Note :** Si un capteur est absent du dispositif ou de l'émulateur, une simulation automatique est activée (température, humidité, proximité, magnétique).
