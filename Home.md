Willkommen im Wiki des Projekts!
***
[Beschreibung](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki#beschreibung)<br/>
[Verwendete Hardware](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki#verwendete-hardware)<br/>
[Bilder und Videos](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki#bilder-und-videos)

Hier findest du die Schritt-für-Schritt-Anleitung:

[1. Download, Installation und erste Einrichtung](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki/1.-Download,-Installation-und-erste-Einrichtung)<br/>
[2. Download des Projekts](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki/2.-Download-des-Projekts)<br/>
[3. Projekt konfigurieren](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki/3.-Projekt-konfigurieren)<br/>
[4. Herunterladen auf den Arduino](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki/4.-Herunterladen-auf-den-Arduino)<br/>
[5. Der Schaltplan](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki/5.-Der-Schaltplan)<br/>
[6. Debugging Funktionen](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki/6.-Debugging-Funktionen)<br/>
[7. Anpassen der Pins für andere Arduinos](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki/7.-Anpassen-der-Pins-f%C3%BCr-andere-Arduinos)<br/>
***
## Beschreibung
Grundsätzliche Funktionsweise ist es, über zweit Taster einen Motor, in Stufen, die Drehzahl hoch und runter fahren zulassen.
Die Anzahl der möglichen Stufen ist anpassbar.

Der Motor wird dabei über eine Heli Fahrregler mit Brushless Motor gesteuert. Dieser hat ein Recht lineares verhalten mit nur einer Drehrichtung.
Der verwendete Fahrregler hat außerdem einen Drehzahl Impulsausgang über welche die Drehzahl angezeigt werden kann.

Außerdem wird die Spannung des Akkus überwacht.

Über ein I2C Display können die einzelnen Daten angezeigt werden.
1. Akkuspannung
2. Stufe
3. Drehzahl

![Display](https://raw.githubusercontent.com/SheepCreativeSoftware/BrushlessMotorcontroller/17ef158e8854fa49e351950c27a79363cce3a59d/Images/Testaufbau2.jpg)
***
### Initialisierung
Zusätzlich lässt sich der Fahrregler initialisieren.
Hierfür drückt man beide Tasten, für Hoch und Runter gleichzeitig und schaltet den Arduino bzw. die Schaltung ein. Dann wird der Fahrregler mit 100% angesteuert. Daraufhin muss man ein paar Sekunden, auf den Fahrregler warten (piepen) und danach lässt man die Tasten los.
Die Ansteuerung geht daraufhin auf 0%.
Nach ein paar Sekunden piept der Fahrregler erneut.
Die Initialisierung ist abgeschlossen.

***
## Verwendete Hardware
* [Arduino Nano](https://store.arduino.cc/arduino-nano)
* [Heliregler Hobbywing Platinium V4 60A](https://www.hobbywing.com/goods.php?id=481&filter_attr=)
* Brushless Motor
* I2C OLED Display 128*64 mit ssd1306 Treiber z.B. [Amazon](https://www.amazon.de/gp/product/B07J2QWF43/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
* Diverse Widerstände und Taster ([Siehe Schaltplan](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/wiki/5.-Der-Schaltplan))
***
## Bilder und Videos
Display Darstellung im Testaufbau mit einem Servo:

![Testaufbau](https://github.com/SheepCreativeSoftware/BrushlessMotorcontroller/blob/master/Images/Testaufbau.jpg?raw=true)

Video zum Testaufbau mit einem Servo:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=33eDtuQwI4g
" target="_blank"><img src="http://img.youtube.com/vi/33eDtuQwI4g/0.jpg" 
alt="Motorsteller Teil 2 mit Display | Test mit Servo" width="240" height="180" border="10" /></a>
***