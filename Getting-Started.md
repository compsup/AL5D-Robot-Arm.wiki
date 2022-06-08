To get started using this project you need a [AL5D-Robot-Arm by Lynxmotion](http://www.lynxmotion.com/c-130-al5d.aspx). Then you need too assemble it. [This guide](http://www.lynxmotion.com/images/document/PDF/PLTW%20-%20AL5D%20Guide.pdf) is useful for doing that. After assembly you need a Arduino and a few male-to-female jumper connectors for communicating with the ssc-32u (the servo controller). Connect the wires as follows:

- Ground on Arduino too G on the ssc-32u
- Pin 13 to RX
- Pin 12 to TX

After this you should be ready to program the Arduino with either some of our [example](https://github.com/compsup/AL5D-Robot-Arm/tree/main/Examples) code, or your own. It's highly recommended that you understand how Arduino's work as that is way out of the scope of this project.