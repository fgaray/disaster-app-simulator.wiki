Libcppsim básicamente utiliza dos componentes para definir los elementos de la simulación:

* process (process.hh)
* resources (resource.hh)

Los process son aquellos elementos que se ejecutan, que tienen algún cambio en el estado de la simulación consumiendo tiempo, mientras que los resources pueden utilizar process para ejecutarse.

La clase process tiene 3 métodos principales:

* hold(double t): espera un tiempo t a ser despertado
* passivate(): Detiene el process hasta que le llegue un activate()
* activate(): Vuelve a ejecutar el process.