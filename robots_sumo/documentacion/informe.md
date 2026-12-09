Indice:
Resumen
Objetivos
Desarrollo
código comentado
problemas surcados
fotos
conclusión
Resumen:
Empezamos con el proceso de montaje de la estructura correspondiente del robot sumo,
luego se ajustaron sus piezas y se soldaron sus cable con las herramientas
correspondientes, posteriormente conectamos el puente H sin ningún problema surcado, y
programamos el código.
Comprobamos que no haya ninguna irregularidad en el funcionamiento.
Objetivo:
Nuestro principal objetivo es poder terminar a tiempo el armado correspondiente del robot y
poder competirle a los demás robots de la competencia sin ningún problema, como también
recaudar la mayor cantidad de conocimiento posible para poder mejorar a futuro.
Desarrollo:
El desarrollo del robot comenzó con el armado de un chasis de acrílico, utilizado como
estructura principal para sostener y distribuir los diferentes componentes. Se instalaron dos
motores de corriente continua con reductora en los laterales, cada uno conectado a una
rueda, formando un sistema de tracción diferencial. En la parte delantera se incorporó una
rueda loca para brindar estabilidad y facilitar el desplazamiento.
Sobre el chasis también se ubicaron los componentes electrónicos, procurando mantener
una distribución equilibrada del peso. Se incorporó un módulo controlador de motores,
encargado de recibir las señales del sistema de control y regular el funcionamiento de los
motores.
La instalación eléctrica se realizó mediante cables que conectan los motores, el controlador,
los sensores y la alimentación. Se tuvo especial cuidado con la polaridad, las conexiones
y la alimentación de los componentes, ya que una conexión incorrecta podría provocar
un funcionamiento defectuoso.
Finalmente, se realizaron pruebas de movimiento y conexiones para verificar el sentido de
giro de los motores, el avance, los giros y la respuesta de los sensores. A partir de estas
pruebas se fueron realizando ajustes en la posición de los componentes y en el cableado
para mejorar el funcionamiento general del robot.
Código comentado:
#include "pico/stdlib.h"
// ---------- Definición de pines ----------
// Motor Izquierdo
#define MOTOR_IZQ_IN1 2
#define MOTOR_IZQ_IN2 3
// Motor Derecho
#define MOTOR_DER_IN1 4
#define MOTOR_DER_IN2 5
int main(void) {
stdio_init_all();
// Inicializar pines como salida
gpio_init(MOTOR_IZQ_IN1);
gpio_init(MOTOR_IZQ_IN2);
gpio_init(MOTOR_DER_IN1);
gpio_init(MOTOR_DER_IN2);
gpio_set_dir(MOTOR_IZQ_IN1, GPIO_OUT);
gpio_set_dir(MOTOR_IZQ_IN2, GPIO_OUT);
gpio_set_dir(MOTOR_DER_IN1, GPIO_OUT);
gpio_set_dir(MOTOR_DER_IN2, GPIO_OUT);
while (true) {
// ---- Ambos motores hacia adelante ----
gpio_put(MOTOR_IZQ_IN1, 1);
gpio_put(MOTOR_IZQ_IN2, 0);
gpio_put(MOTOR_DER_IN1, 1);
gpio_put(MOTOR_DER_IN2, 0);
sleep_ms(2000);
// ---- Detener ----
gpio_put(MOTOR_IZQ_IN1, 0);
gpio_put(MOTOR_IZQ_IN2, 0);
gpio_put(MOTOR_DER_IN1, 0);
gpio_put(MOTOR_DER_IN2, 0);
sleep_ms(1000);
// ---- Ambos motores hacia atrás ----
gpio_put(MOTOR_IZQ_IN1, 0);
gpio_put(MOTOR_IZQ_IN2, 1);
gpio_put(MOTOR_DER_IN1, 0);
gpio_put(MOTOR_DER_IN2, 1);
sleep_ms(2000);
// ---- Detener ----
gpio_put(MOTOR_IZQ_IN1, 0);
gpio_put(MOTOR_IZQ_IN2, 0);
gpio_put(MOTOR_DER_IN1, 0);
gpio_put(MOTOR_DER_IN2, 0);
sleep_ms(1000);
}
return 0;
}
Problemas surcados:
Problemas que se nos pueden llegar a presentar, Que la fuente no alcance para los motores
(piden más corriente de la que da la alimentación de la lógica), así que conviene separar la
alimentación de motores y de la Pico. Que falte tierra común entre la parte de potencia y la
Pico, lo que puede hacer que se reinicie sola o lea cualquier cosa. Que el puente H se
caliente si lo exigimos mucho o usamos mal el PWM. Que al robot le cueste responder
rápido en el ring (que patine, pierda tracción, o los sensores de borde no detecten bien).
Que lo que investigamos en teoría no funcione igual en la práctica, eso solo lo vamos a
poder probar en el laboratorio.