Die Blühstreifenrechner-App wurde unter Verwendung von React Native Expo entwickelt und besteht aus vier zentralen Komponenten: App, BlühstreifenrechnerApp, ViewModal und NeuePlanzenart. Eine separate Style-Komponente konzentriert sich ausschließlich auf das Design und Styling der App und wird daher nicht im Rahmen dieser Dokumentation behandelt.

React Native Expo bietet eine effiziente Möglichkeit, plattformübergreifende Anwendungen zu erstellen, wodurch die App auf verschiedenen Geräten konsistent und performant läuft. Im Folgenden wird eine tiefgehende Analyse der Funktionalität dieser Hauptkomponenten durchgeführt, um das Verständnis für den Code und die Interaktionen innerhalb der App zu vertiefen. Dies ermöglicht es, mögliche Verbesserungen und Optimierungen besser zu identifizieren.

## App
Die bereits bestehende App-Komponente nimmt eine zentrale Stellung in der React-Anwendung ein. Sie dient als Ausgangspunkt und Hauptkomponente, von der aus die gesamte Anwendung gesteuert wird. Hier wird die Komponente BlühstreifenrechnerApp gerendert.


## BlühstreifenrechnerApp
In der BlühstreifenrechnerApp werden die benötigten Daten vom Benutzer eingegeben, nämlich die Ausstattung in Quadratmetern, die gewünschte Pflanzenart und die CO2-Emissionen in Millionen Tonnen. Sobald die Daten eingegeben sind, wird der Benutzer aufgefordert, auf den "Speichern"-Button zu klicken, um die eingegebenen Daten zu speichern. Dieser Schritt kann mehrmals wiederholt werden, wenn der Benutzer mehrere Pflanzenarten mit unterschiedlichen Angaben berechnen möchte. Um eine vorhandene Pflanzenart zu löschen, kann der Benutzer auf das entsprechende Symbol klicken und dann auf die Alert-Meldung reagieren, um den Vorgang zu bestätigen.


## ViewModal

Wenn auf "Berechnen" geklickt wird, erfolgt die Berechnung der App anhand der eingegebenen Parameter, und das Ergebnis wird in Form eines Arrays an ViewModal übergeben, um die Ergebnisse anzuzeigen. Diese Ergebnisse umfassen die benötigte Saatgutmenge, den Aussaattermin, die Vegetationszeit, den Gesamtzeitraum, die Bienenernährung in Quadratmetern pro Tag und während der Vegetationszeit, die CO2-Bindung und den positiven CO2-Beitrag zum Stadtklima.


## NeuePlanzenart

Neue Pflanzenarten können vom Benutzer hinzugefügt werden, wenn sie noch nicht in der Datenbank vorhanden sind. Dies erfolgt durch Klicken auf das entsprechende Symbol und das Eingeben der neuen Daten. Sobald der Benutzer auf "Speichern" klickt, wird die neue Pflanzenart mithilfe der Komponente NeuePlanzenart in der Datenbank angelegt.


***
***



| Benutzeroberfläche | Pflanze entfernen | Ergebnisse darstellen| Pflanze anlegen|
|:---:|:---:|:---:|:---:|
| <img height="500" width="385" alt="Benuzeroberfläche" src="https://github.com/alghanim-lab/Bienenweidenrechner-App/blob/main/img/bs1.png"><br> | <img height="500" width="385" alt="Löschen" src="https://github.com/alghanim-lab/Bienenweidenrechner-App/blob/main/img/bsl.png"><br>  | <img height="500" width="385" alt="Ergebnisse" src="https://github.com/alghanim-lab/Bienenweidenrechner-App/blob/main/img/bs2.png"><br> |<img height="500" width="385" alt="Addieren" src="https://github.com/alghanim-lab/Bienenweidenrechner-App/blob/main/img/bsa.png"><br> |



<table align="center" style="width: 100%; border-collapse: collapse;">
  <tr>
    <td style="width: 200%; border: 0;">
      <a href="https://github.com/alghanim-lab/Bienenweidenrechner-App/wiki/Implementierung" title="Implementierung">Vorherige Seite</a>
    </td>
    <td style="text-align: center; border: 0;">
      <a href="https://github.com/alghanim-lab/Bienenweidenrechner-App/wiki" title="Home">Homepage</a>
    </td>
    <td style="text-align: right; border: 0;">
      <a href="https://github.com/alghanim-lab/Bienenweidenrechner-App/wiki/Testphase" title="Testphase">Nächste Seite</a>
    </td>
  </tr>
</table>

