# Beschreibung der Daten

| Spaltenname | Beschreibung
| :-- | :-- 
| startDay |  Tag des Einschlafens (Primary Key in Kombination mit startTime)
| startTime| Uhrzeit des Einschlafens (Primary Key in Kombination mit startDay)
| endDay|  Tag des Aufwachens
| endTime| Uhrzeit des Aufwachens
| deepSleepSeconds| Zeit in Sekunden im Tiefschlaf (Optimal: 16 bis 33 % der gesamten Schlafzeit)
| lightSleepSeconds| Zeit in Sekunden leichter Schlaf (Optimal: 30 bis 64 % der gesamten Schlafzeit)
| REMSleepSeconds| Zeit in Sekunden REM-Schlaf (Optimal: 21 bis 31 % der gesamten Schlafzeit)
| awakeSeconds| Zeit in Sekunden Wachzeit. (Optimal: weniger als 20 Minuten Wachzeit)
| unmeasuredSeconds| Nicht messbare Zeit in Sekunden
| averageRespRate| Durchschnittliche Atemfrequenz
| lowestRespRate| Geringste Atemfrequenz
| highestRespRate| Höchste Atemfrequenz
| overallScore| Zahl (von 0 bis 100) zur Einstufung der Schlafqualität. Dabei werden folgende Kategorien in Betracht gezogen: Schlafdauer, durchschnittlicher Stresswert beim Schlafen, gesamter Tiefschlaf, gesamter leichter Schlaf, gesamter REM-Schlaf und Wach/Unruhe. (Ausgezeichnet: 90 -100, Gut: 80 -89, Ausreichend: 60 - 79, Schlecht: Unter 60)
| qualityScore| The date the patient was born.
| durationScore| Wert, der anhand der Schlafdauer bestimmt wird. Optimale Schlafdauer sind 8 Stunden.
| recoveryScore| Wert, der anhand der Erholung durch den Schlaf bestimmt wird
| deepScore| Wert, der abhängig vom Tiefschlaf bestimmt wird
| REMScore| Wert, der abhängig vom REM-Schlaf bestimmt wird
| lightScore| Wert, der abhängig vom leichten Schlaf bestimmt wird
| awakeningsCountScore| Wert, der abhängig der Aufwachhäufigkeit während des Schlafs bestimmt wird (Optimal: Aufwachzeit mit einer Dauer von mehr als 5 Minuten)
| awakeTimeScore| Wert, der abhängig der Wachzeit während des Schlafs bestimmt wird
| combinedAwakeScore| Wert, der abhängig der Aufwachhäufigkeit und Wachzeit während des Schlafs bestimmt wird
| restfulnessScore| Wert, der anhand der Erholung durch den Schlaf bestimmt wird
| interruptionsScore| Wert, der anhand der Unterbrechungsshäufigkeit des Schlafs bestimmt wird
| sleepFeedback| schriftliches Feedback zum Schlaf
| insight| mögliche Gründe, die den Schlaf beeinflusst haben können
| RestingHeartRate| Herzfrequenz im Wachzustand in Ruhe
| minAvgHeartRate| minimale durchschnittliche Herzfrequenz 
| maxAvgHeartRate| maximale durchschnittliche Herzfrequenz
| AsleepAverageStressLevel| Schlafenszeitstress (liegt idealerweiße unter 15)


