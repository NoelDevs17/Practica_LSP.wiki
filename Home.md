Welcome to the Practica_LSP wiki!
Introducción:

Este documento describe la refactorización realizada en el código de ejemplo que viola el Principio de Sustitución de Liskov (LSP) en C#. Se explica el problema original, las opciones de refactorización implementadas y los beneficios de cumplir con el LSP.

Problema original:

El código original contenía una clase Cuadrado que heredaba de la clase base abstracta FiguraGeométrica. Sin embargo, el método CalcularArea() de la clase Cuadrado no devolvía el área correcta de un cuadrado, sino que devolvía el área de un rectángulo con el mismo lado que el lado del cuadrado. Esto violaba el LSP, ya que un objeto Cuadrado no podía ser sustituido por un objeto FiguraGeométrica genérico sin causar errores.

Refactorización:

Se implementaron dos opciones de refactorización para cumplir con el LSP:

Opción 1:
Redefinir el método CalcularArea() en la clase Cuadrado para que devuelva el área correcta de un cuadrado.

Opción 2:

* Modificar la clase base FiguraGeométrica para agregar un método abstracto CalcularAreaBase().
* Las clases derivadas, como Cuadrado y Rectángulo, deben implementar el método CalcularAreaBase() para calcular su área específica.
* El método CalcularArea() de la clase base devuelve el valor del método CalcularAreaBase().

Beneficios de cumplir con el LSP:

* Código más robusto y confiable: El código que cumple con el LSP es menos propenso a errores y fallos inesperados, ya que las clases derivadas siempre se comportarán de manera consistente con la clase base.
* Mayor flexibilidad y reutilización: El código que cumple con el LSP es más flexible y reutilizable, ya que las clases derivadas pueden ser utilizadas en cualquier lugar donde se espera una instancia de la clase base.
* Facilita el mantenimiento del código: El código que cumple con el LSP es más fácil de mantener y depurar, ya que las clases derivadas están bien definidas y sus responsabilidades están claramente separadas.

Conclusión:
Cumplir con el LSP es una práctica importante para escribir código C# sólido y confiable. Las opciones de refactorización descritas en este documento pueden ser utilizadas para corregir violaciones del LSP y mejorar la calidad del código.