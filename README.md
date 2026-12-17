# Invoice Microservice with RabbitMQ (.NET)

Coursework for the MSc in *Advanced Informatics and Computing Systems – Software Development and Artificial Intelligence* (track: *Artificial Intelligence and Smart Software Applications*), Department of Informatics, University of Piraeus. Course: **Artificial Intelligence and Microservices in Web**.

## Purpose
Asynchronous communication between microservices through a message queue. An invoice service
creates invoices and publishes an `InvoiceCreated` message; a payment service consumes it.
As the assignment required, the implementation is based on the *MessageMicroservices* example from
Apress, *Pro Microservices in .NET 6*, Chapter 5.

| Project | Role |
|---|---|
| `MessageContracts` | Shared message types (`InvoiceCreated`, `InvoiceToCreate`, `InvoiceItems`) |
| `InvoiceMicroservice` | Console app: on each key press creates an invoice and publishes it to the `invoice-service` queue |
| `PaymentMicroservice` | Console app that consumes the published invoice messages |

`docs/MessageMicroservices_Presentation.pptx` is the project presentation (in Greek).

Scope: this repository holds Topic 1 of the assignment (the invoice microservice). The other
topics of the assignment (consumer-driven contract testing and the elective topic) are not part of it.

## Technologies
C#, .NET 10, RabbitMQ.Client 7.

## Installation
1. Install the .NET 10 SDK.
2. Run RabbitMQ on `localhost` with the default port, for example:
   ```bash
   docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
   ```

## Running
In two terminals:
```bash
dotnet run --project PaymentMicroservice
dotnet run --project InvoiceMicroservice
```
Press any key in the invoice service to create an invoice, `q` to exit.
