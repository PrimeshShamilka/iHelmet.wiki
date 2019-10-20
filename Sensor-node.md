![](https://github.com/PrimeshShamilka/iHelmet/blob/wiki_files/sensor_node.jpeg)

In this project to detect carbon monoxide gas we used mq9 sensor and to detect gases methane and ammonia we used mq4 and mq135 sensors respectively. We used a stm32f103c8t6 board as the development board.

### How does mq-x sensors work?

This sensor consists of two separate circuits, one circuit to heat up the heater and other circuit to get the reading of gas concentration.

![](https://github.com/PrimeshShamilka/iHelmet/blob/wiki_files/WhatsApp%20Image%202019-10-20%20at%2010.25.25%20PM.jpeg)

The circuit show by the red color path is the circuit for heating of the coil and path shown by the blue color path is the circuit use to get the reading of the gas concentration.

By heating up the coil sensor increases the movement of gas particles around the coil and a resistance is generated between two nodes in the blue the path   corresponding to the concentration of the targeted gas present in the environment.

When the targeted gas concentration is high the resistance decreases as there is more gas particles to conduct and when targeted gas concentration is low resistance between two nodes rises because there are fewer gas particles to conduct.

The sensor outputs the voltage drop across RL variable resistor as the output. Therefore, when gas concentration is high output of the sensor also high because resistance between two nodes decrease and voltage drop across RL rises. And when gas concentration is low sensor output also decreases as the resistance between nodes increases and as a result voltage drop across RL decreases. So we can say that,
### Targeted gas concentration in the environment is directly proportional to the sensor output voltage.