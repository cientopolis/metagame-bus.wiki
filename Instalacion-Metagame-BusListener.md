# Instalación Metagame-BusListener
## 1. Prerequisitos

Se necesita tener las siguientes tecnologías para utilizar Metagame-BusListener:
* Lenguaje Ruby
* Bundler

## 2. Instalación y uso
**NOTA:** En caso de poseer Kafka instalado, saltear el paso número 1.

1. En caso de no poseer Kafka instalado, se encuentra dentro del proyecto un script con el nombre kafka.sh, que instalará Kafka en su versión 0.9. En caso de desear otra versión de Kafka, dentro del script se puede modificar la versión a instalar.
Para ejecutar el script, debemos hacerlo de la siguiente manera:
```
     $ sudo ./kafka.sh
```
2. Nos situamos en la carpeta config/ y creamos un archivo con el nombre **application.yml** siguiendo **application_example.yml** como ejemplo. Dentro se configurarán las siguientes variables de entorno:
- KAFKA_SERVER: URL del servidor Kafka. (Ej: http://localhost:9092)
- KAFKA_TOPIC: Nombre del tópico que se le asignará a metagame. (Ej: “metagame”)
- METAGAME_API: URL de la API de Metagame (Ej: "http://localhost:5000" )
- METAGAME_TOKEN: Token para interactuar con la [API de Metagame](https://github.com/cientopolis/metagame-api/wiki/Instalacion-Metagame-API)

3. Una vez configuradas las variables de entorno, nos situamos en la carpeta principal del proyecto y ejecutamos:
```
     $ bundle install
```
4. Finalmente, para ejecutar el BusListener de Metagame, ejecutamos:
```
     $ bundle exec ruby application.rb
```
**application.rb** es el script que se encargará de transformar y reenviar todos los mensajes publicados en el KAFKA_TOPIC a la API de Metagame.
NOTA: Dentro de la carpeta test/ se encuentra un “mock-producer”, es decir un productor de kafka, que genera mensajes aleatorios bajo el tópico de metagame. Para ejecutarlo basta con situarse en la carpeta test/mock-producer/ y ejecutar:
```
     $ bundle exec producer “generalist”
```