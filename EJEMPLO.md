```
package com.mycompany.investigacion2b;
import io.reactivex.rxjava3.core.Observable;
import io.reactivex.rxjava3.core.Observer;
import io.reactivex.rxjava3.disposables.Disposable;

public class EjemploReactiveX {
    public static void main(String[] args) {
        // Creamos el Observable
        Observable<String> sujeto = Observable.just("HOLAA!!");

        // Creamos el Observer
        Observer<String> observador = new Observer<String>() {
            @Override
            public void onSubscribe(Disposable d) {
            }

            @Override
            public void onNext(String mensaje) {
                System.out.println("Observador recibió: " + mensaje);
            }

            @Override
            public void onError(Throwable e) {
            }

            @Override
            public void onComplete() {
                System.out.println("¡Terminado!");
            }
        };

        // El sujeto envía un mensaje al observador
        sujeto.subscribe(observador);
    }
}

---------------------------------------------------------------------------


```


```

import akka.actor.{Actor, ActorSystem, Props}

// Definimos el mensaje que los actores van a intercambiar
case class Mensaje(mensaje: String)

// Definimos el actor Observador
class Observador extends Actor {
  def receive = {
    case Mensaje(mensaje) => println(s"Observador recibió: $mensaje")
  }
}

// Definimos el actor Sujeto
class Sujeto extends Actor {
  def receive = {
    case Mensaje(mensaje) =>
      println(s"Sujeto recibió: $mensaje")
      context.system.actorSelection("/user/observador") ! Mensaje("Hola Observador")
  }
}

// Creamos el sistema de actores
val system = ActorSystem("SistemaDeActores")

// Creamos los actores
val observador = system.actorOf(Props[Observador], "observador")
val sujeto = system.actorOf(Props[Sujeto], "sujeto")

// El sujeto envía un mensaje
sujeto ! Mensaje("HOLAA!!")




```