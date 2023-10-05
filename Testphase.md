In der Testphase wurde die Blühstreifenrechner-App mithilfe von End-to-End (E2E)-Tests mit [Detox](https://wix.github.io/Detox/docs/introduction/getting-started/) überprüft. E2E-Tests sind eine wichtige Methode, um sicherzustellen, dass die Anwendung ordnungsgemäß funktioniert und die erwarteten Ergebnisse liefert.

Vor jedem einzelnen Testfall wurde die App gestartet, und vor der Ausführung jedes Tests wurde die React Native-Anwendung zurückgesetzt, um sicherzustellen, dass die Tests in einer sauberen Umgebung durchgeführt werden.

### Berechnung der Bienenweide 
In diesem Testfall wurde überprüft, ob die App die Berechnung der Bienenweide korrekt durchführt. Hierbei wurde die Aussaatfläche, die gewünschte Pflanzenart und die CO2-Emissionen eingegeben. Nach dem Tippen auf die Schaltfläche "Berechnen" wurde erwartet, dass die App die Berechnung entsprechend durchführt.

### Anzeigen von Ergebnissen nach dem Tippen auf "Berechnen"
Dieser Testfall überprüfte, ob die App nach dem Tippen auf die Schaltfläche "Berechnen" die Ergebnisse korrekt anzeigt. Die verschiedenen Ergebnisfelder, einschließlich der benötigten Saatgutmenge und des Aussaatzeitpunkts, wurden ohne konkrete Zahlenangaben überprüft.

### Anzeigen eines Bestätigungsdialogs nach dem Löschen
In diesem Testfall wurde überprüft, ob die App einen Bestätigungsdialog anzeigt, wenn der Benutzer versucht, eine Pflanze zu löschen. Der Benutzer hatte die Möglichkeit, auf "Abbrechen" oder "Bestätigen" zu reagieren.

### Anzeigen der Ansicht "Neue Pflanzenart" nach dem Hinzufügen einer Pflanze
Hier wurde überprüft, ob die Ansicht "Neue Pflanzenart" angezeigt wird, nachdem der Benutzer auf die Schaltfläche zum Hinzufügen einer neuen Pflanzenart getippt hatte. Die Ansicht und das Feld "Pflanzenartname" wurden auf ihre korrekte Darstellung hin überprüft.

Detox ermöglichte die Automatisierung dieser Tests, wodurch Fehler frühzeitig erkannt und behoben werden konnten. Die E2E-Tests trugen dazu bei, die Qualität und Zuverlässigkeit der Blühstreifenrechner-App sicherzustellen, um ein reibungsloses Benutzererlebnis zu gewährleisten.





<table align="center" style="width: 100%; border-collapse: collapse;">
  <tr>
    <td style="width: 200%; border: 0;">
      <a href="https://github.com/alghanim-lab/Bienenweidenrechner-App/wiki/Funktionsweise-der-App" title="Funktionsweise der App
">Vorherige Seite</a>
    </td>
    <td style="text-align: center; border: 0;">
      <a href="https://github.com/alghanim-lab/Bienenweidenrechner-App/wiki" title="Home">Homepage</a>
    </td>
    <td style="text-align: right; border: 0;">
      <a href="https://github.com/alghanim-lab/Bienenweidenrechner-App/wiki/Abw%C3%A4gung" title="Abwägung">Nächste Seite</a>
    </td>
  </tr>
</table>