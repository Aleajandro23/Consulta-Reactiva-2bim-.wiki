```

import akka.actor.ActorSystem
import akka.stream.scaladsl._

// Necesitamos un ActorSystem para alojar nuestros Actores
implicit val system = ActorSystem("reactive-programming")
import system.dispatcher // para ejecución asíncrona

// Creamos una fuente que emitirá los números del 1 al 100
val source = Source(1 to 100)

// Creamos un flujo (Flow) que multiplica por 2
val flow = Flow[Int].map(x => x * 2)

// Creamos un sumidero (Sink) que imprime los números
val sink = Sink.foreachInt

// Conectamos la fuente al sumidero a través del flujo y ejecutamos el flujo
val runnable = source.via(flow).to(sink)
runnable.run()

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
sujeto ! Mensaje("Hola Sujeto")




```