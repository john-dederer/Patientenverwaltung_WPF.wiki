Um SVG icons in XAML zu konvertieren sind folgende Schritte notwendig:

[Inkscape](https://inkscape.org/de/) öffnen:

* SVG Datei öffen.
* Speichern unter

![Speichern_unter](https://raw.githubusercontent.com/john-dederer/Patientenverwaltung_WPF/master/Documentation/pictures/Inkscape_Save_As.png)

* Speichern als XAML

![Save_as_XAML](https://raw.githubusercontent.com/john-dederer/Patientenverwaltung_WPF/master/Documentation/pictures/Inkscape_Save_As_XAML.png)

* Silverlight Kompatibilität markieren

![Silverlight_Compatible](https://raw.githubusercontent.com/john-dederer/Patientenverwaltung_WPF/master/Documentation/pictures/Inkscape_Save_As_XAML_Silverlight_Compatible.png)

* Jetzt in Visual Studio (oder auch Blend) die XAML Datei hinzufügen

![Add_to_IDE](https://raw.githubusercontent.com/john-dederer/Patientenverwaltung_WPF/master/Documentation/pictures/Inkscape_Add_to_IDE.png)

* Hier müssen jetzt nicht bekannte Tags entfernt werden. Bei mir war noch der Fall, dass die Strokecolor(Linienfarbe) immer undefined war. Diese einfach auf die gewollte Farbe setzen.

![Remove_unwanted_Tags](https://raw.githubusercontent.com/john-dederer/Patientenverwaltung_WPF/master/Documentation/pictures/Inkscape_Remove_Unneeded_Tags_And_Define_Color.png)

![Finished_XAML](https://raw.githubusercontent.com/john-dederer/Patientenverwaltung_WPF/master/Documentation/pictures/Inkscape_Finished_XAML.png)



Jetzt kann man das fertige XAML in seiner WPF-Anwendung verwenden.

Z.B. 
`<Canvas xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" Name="svg30" Width="24" Height="24">
  <Canvas.RenderTransform>
    <TranslateTransform X="0" Y="0"/>
  </Canvas.RenderTransform>
    <Canvas.Resources/>
    <Ellipse xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" Canvas.Left="9" Canvas.Top="2" Width="6" Height="6" Name="circle24" StrokeThickness="2" Stroke="White" StrokeLineJoin="Round" StrokeStartLineCap="Round" StrokeEndLineCap="Round"/>
  <Line xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" X1="12" Y1="22" X2="12" Y2="8" Name="line26" StrokeThickness="2" Stroke="White" StrokeLineJoin="Round" StrokeStartLineCap="Round" StrokeEndLineCap="Round"/>
  <Path xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" Name="path28" StrokeThickness="2" Stroke="White" StrokeLineJoin="Round" StrokeStartLineCap="Round" StrokeEndLineCap="Round" Data="M5 12H2a10 10 0 0 0 20 0h-3"/>
</Canvas>`

für diesen Anker.
