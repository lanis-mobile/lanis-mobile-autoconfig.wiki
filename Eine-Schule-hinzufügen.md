**Voraussetzungen:**
Stelle sicher, dass [Node.js und npm](https://nodejs.org/en/download) auf deinem System installiert sind.

### Schritte zum Mitwirken:

1. **Fork erstellen:**
   Gehe auf GitHub und erstelle einen Fork dieses Projekts.
   ![image](https://github.com/alessioC42/lanis-mobile-autoconfig/assets/84250128/70c912d2-a56b-463f-839f-2ad56083a362)

2. **Fork klonen:**
   Nutze einen Git-Client wie [GitHub Desktop](https://desktop.github.com/), um die Repository auf deinen Computer zu kopieren.

3. **Neuen Branch erstellen:**
   Benenne den Branch "add-school-{schulnummer}".
   ![image](https://github.com/alessioC42/lanis-mobile-autoconfig/assets/84250128/9976b3bd-bc09-4361-972d-197b2faea3b6)

4. **Projekt im Editor öffnen:**
   Öffne das Projekt in deinem bevorzugten Editor (bsp. [VScode](https://code.visualstudio.com/) oder [WebStorm](https://www.jetbrains.com/webstorm/)).
   ![image](https://github.com/alessioC42/lanis-mobile-autoconfig/assets/84250128/92dee869-801c-4ea5-bc57-ea0495bd4045)

6. **in die richtige directory wechseln**
   ```
   cd lanis-mobile-api
   ```

5. **Notwendige Module installieren:**
   Führe den Befehl `npm install` aus.

6. **Projekt ausführen:**
   Starte das Projekt mit dem Befehl `npm run dev`.
   In der Konsole siehst du eine URL, auf der die API automatisch bei code-änderungen aktualisiert wird. 

7. **Schule hinzufügen:**
   Bearbeite die Datei `src/endpoints/filterGenerate.ts`. Deine Änderungen werden sofort übernommen. Teste die API am besten mit einem REST client wie Insomnia oder direkt über das SwaggerUI im Browser. 

8. **Änderungen committen:**
    Commite deine Änderungen entweder direkt im Editor oder über GitHub Desktop und pushe sie anschließend.

9. **Pull Request erstellen:**
    Erstelle eine Pull Request von deinem Fork zur ursprünglichen Repository über die GitHub-Website.