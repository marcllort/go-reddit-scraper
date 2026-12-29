# Reddit image downloader

This Go prototype explores a queue-based pipeline for downloading and organizing images. The [entry point](main.go) connects the [download helpers](downloadHelper/), [database layer](database/) and [RabbitMQ code](rabbitmq/).

The original design also proposed a publishing service and a scheduling interface. The diagram shows the broader design. Check provider support and permissions before connecting any external service.

![Pipeline architecture](REDDIT-1.jpg)
