Die grüne Erfolgsmeldung kommt aus der PROLOGA-Aktion „AssignServices“ und wird noch vor dem Speichern erzeugt. Unsere Prüfung läuft erst beim Speichern und nimmt die Umplanung zurück. Das RAP-Framework gibt aber alle gesammelten Meldungen an die Oberfläche weiter, auch die, die vor dem Fehler entstanden sind. Eine Erweiterung kann Meldungen des PROLOGA-Objekts nicht entfernen, und die Cockpit-App gehört PROLOGA.

Abhilfe gibt es nur bei PROLOGA: entweder die Erfolgsmeldung erst nach erfolgreichem Speichern ausgeben, oder eine Vorprüfung (Precheck) an der Zuordnung ermöglichen. Beides ist eine PROLOGA-Änderung.

Von unserer Seite haben wir den Text der Fehlermeldung so geändert, dass er den Ablauf klar benennt: „Service 8560 im BMS begonnen, Umplanung zurückgenommen (Tour 21)“. Fachlich ist das Verhalten korrekt, der Service bleibt auf seiner Tour.
