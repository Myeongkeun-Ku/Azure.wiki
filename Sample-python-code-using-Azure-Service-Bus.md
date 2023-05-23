```python
import os
from azure.servicebus import ServiceBusClient, ServiceBusMessage

# Connection string and queue name
connection_str = os.environ['SERVICE_BUS_CONNECTION_STRING']
queue_name = os.environ['SERVICE_BUS_QUEUE_NAME']

# Send message to the queue
def send_message(message_body):
    # Create a Service Bus client
    servicebus_client = ServiceBusClient.from_connection_string(connection_str)

    # Create a sender for the queue
    sender = servicebus_client.get_queue_sender(queue_name)

    # Create a message
    message = ServiceBusMessage(message_body)

    # Send the message
    sender.send_messages(message)
    print("Message sent successfully")

    # Close the client
    servicebus_client.close()

# Receive messages from the queue
def receive_messages():
    # Create a Service Bus client
    servicebus_client = ServiceBusClient.from_connection_string(connection_str)

    # Create a receiver for the queue
    receiver = servicebus_client.get_queue_receiver(queue_name)

    with receiver:
        # Receive messages from the queue
        for message in receiver:
            print("Received message: ", message)
            message.complete()

# Example usage
if __name__ == '__main__':
    # Send a message
    send_message("Hello, Azure Service Bus!")

    # Receive messages
    receive_messages()
````

Make sure to replace **`SERVICE_BUS_CONNECTION_STRING`** and **`SERVICE_BUS_QUEUE_NAME`** with the actual values for your Azure Service Bus instance.

This code defines two functions: **`send_message`** and **`receive_messages`**. The **`send_message`** function creates a Service Bus client, creates a sender for the specified queue, and sends a message. The **`receive_messages`** function creates a Service Bus client, creates a receiver for the specified queue, and receives messages from the queue.

In the example usage section, the code sends a message "Hello, Azure Service Bus!" using the send_message function and then receives messages from the queue using the receive_messages function.

Remember to install the **`azure-servicebus`** package before running this code. You can install it using the following command:
```shell
pip install azure-servicebus
```