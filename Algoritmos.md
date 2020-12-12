Patrones de diseño
Se utilizaron estos patrones de diseño en Super Tree Bros para poder simplificar el código y tener una mejor configuración en cada parte del código donde se utilizan.

Singleton

El patrón de diseño Singleton permite que una clase tenga una única instancia y que proporcione un punto de acceso global a dicha instancia. Este patrón de diseño se implementó en Super Tree Bros para manejar todas las conexiones de sockets entre Java y Python. Con este método se simplifica y se entiende mucho mejor esta parte del código. El siguente es un ejemplo del Singleton que creamos:




private EventHandler(String type, int elems){
    this.elems = elems;
    this.type = type;
    this.defineType(); 
}

public static EventHandler getInstace(String type, int elems){
    if (instance == null){
        instance = new EventHandler(type, elems);
        instance.won1 = false;
        instance.won2 = false;
    }
        
    else{
        instance.elems = elems;
        instance.type = type;
        instance.won1 = false;
        instance.won2 = false;
        instance.defineType();
    }
    return instance;
}


Template Method

Este es un patrón de diseño de comportamiento, en la superclase se define un esqueleto de un algoritmo y esto permite que las subclases sobrescriban diferentes pasos del algoritmo sin cambiar su estructura original. Este patrón se utilizó para los árboles binarios, ya que estos tienen una parte parecida (imagen del token, momento de caída, colección del jugador, etc) entonces se implementa un template donde se coloca toda la información necesaria del árbol en cuestión.


public abstract class BinaryTree {
    protected Node root = null;
    public abstract void append(int data);
    protected abstract Node append(int data, Node current);
        protected String getTree(Node initial){
        String output = "";
        if (this.root != null)
            output = BinTreePrinter.printGetTree(this.root);
        return output;
    }
}


Flujo del programa


1-Primero para poder jugar se debe de correr el servidor en java.
2-Una vez iniciado el programa de Python se puede acezar a dos ventanas, la primera es la ventana de juego y la segunda es la ventana de los controles la cual explica los controles que se utilizan para poder jugar el juego.
3-Al tocar el botón de jugar, se despliega una ventana en la cual los dos jugadores deben de escoger entre los cinco personajes disponibles y fijarlos.
4-Una vez que ambos personajes estén fijados se despliega una nueva ventana por seis segundos en donde se muestran las reglas del juego.
5-Cuando terminan los seis segundos se despliega la ventana de juego, ambos jugadores tienen tres vidas y empiezan la partida sin ningún poder, después de unos segundos empiezan a caer los power ups y los tokens de los arboles. Hay tres powerups diferentes air jump, force push y shield. Constantemente existe una comunicación entre java y python en la cual se construyen los árboles basados en los tokens recolectados, realizando envíos cada 2 segundos durante el evento. El evento acaba cuando un jugador complete el árbol, o bien, cuando se acabe el tiempo, el cual es de 90 segundos.
6-Hay dos maneras de ganar, uno el primer jugador que construya un árbol completo o si el contrincante pierde todas sus vidas.
Cuando uno de los dos jugadores gana, se despliega una ventana en donde sale el nombre y la imagen del jugador que ganó.