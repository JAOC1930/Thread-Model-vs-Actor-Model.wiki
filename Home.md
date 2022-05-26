### Threads Models
Los hilos son otra forma de crear la posibilidad de concurrencia de actividades; sin embargo, la gran diferencia es que los hilos comparten el código y el acceso a algunos datos en forma similar a como un objeto tiene acceso a otros objetos. En Java un hilo es un objeto con capacidad de correr en forma concurrente el método run(). En cierta manera es como tener dos "program counters" para un mismo código. Una diferencia con los procesos es que carece de sentido y no es posible en este enfoque hacer mutar un proceso con algo similar a exec().
### Actor Model
EL actor model es un modelo conceptual para tratar con las computación concurrente.
Un actor es la unidad primitiva de cálculo. La principal diferencia es que los actores están completamente aislados entre si y nunca compartirán memoria. El actor no puede se cambiado y este se mantendrá en privado.
### Diferencias entre el Actor Model y el Thread Model
1. Thread es un concepto de JVM, mientras que un Actor es una clase java normal que se ejecuta en la JVM y, por lo tanto, la pregunta no es tanto sobre Actor vs Thread, sino más sobre cómo Actor usa Threads.
