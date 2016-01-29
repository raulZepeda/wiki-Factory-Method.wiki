El patrón de diseño Factory Method consiste en utilizar una clase constructora (al estilo del Abstract Factory) abstracta con unos cuantos métodos definidos y otros abstractos: es dedicado a la construcción de objetos de un subtipo de un tipo determinado. Es una simplificación del Abstract Factory, en la que la clase abstracta tiene métodos concretos que usan algunos de los abstractos; según usemos una u otra hija de esta clase abstracta, tendremos uno u otro comportamiento.

ejemplo en java:

abstract class Creator{
    // Definimos método abstracto
    public abstract Product factoryMethod();
}

public class ConcreteCreator extends Creator{
    public ConcreteProduct factoryMethod() {
        return new ConcreteProduct();
    }
}


public interface Product{
    public void operacion();
}

public class ConcreteProduct implements Product{
    public void operacion(){
        System.out.println("Una operación de este producto");
    }
}

public static void main(String args[]){
    Creator aCreator;
    aCreator = new ConcreteCreator();
    Product producto = aCreator.factoryMethod();
    producto.operacion();
}

Ejemplos graficos:


![]( http://ntt.cc/wp-content/uploads/2008/10/clip-image004-thumb1.gif)

![](http://www.codeproject.com/KB/architecture/570183/factory.png)