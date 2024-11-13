# PySide6-sovellus
Qt-yhtiö julkaisee Python-pohjaisten Qt-sovellusten luontia varten PySide-kirjastoa. Sen avulla alunperin C++ ympäristöön tarkoitetut käyttöliittymäkomponentit saadaan toimimaan Python sovelluksessa. Käyttöliittymä voidaan luoda puhtaasti koodaamalla tai siten, että käyttöliittymä piirretään QtDesignerillä tai QtCreator ohjelmien avulla. Ohjelmat tuottavat XML-pohjaisia käyttöliittymän kuvaustiedostoja. Microsoftin vastine tähän työhön on **XAML**, jota käsiteltiin WPF-sovellusten yhteydessä.

## Käyttöliittymäntiedostot
Sovellus voi käyttää käyttöliittymätiedostoa käyttöliittymän piirtämiseen tai käyttöliittymätiedostoa voidaan kääntää Python-koodiksi, jossa elementit ovat suoraan käytettävissä ja suurin osa IntelliSense- ohjeista on ohjelmoijan käytettävissä.

Seuraavassa esimerkissä on yksinkertainen käyttöliittymän `.ui`-kuvaustiedosto:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ui version="4.0">
 <class>MainWindow</class>
 <widget class="QMainWindow" name="MainWindow">
  <property name="geometry">
   <rect>
    <x>0</x>
    <y>0</y>
    <width>800</width>
    <height>600</height>
   </rect>
  </property>
  <property name="windowTitle">
   <string>MainWindow</string>
  </property>
  <widget class="QWidget" name="centralwidget">
   <widget class="QLineEdit" name="lineEdit">
```
