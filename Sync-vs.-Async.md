MBassador natively supports synchronous and asynchronous modes for message publication as well as handler invocation. These two notions are explained in more detail in the following sections.

## Message publication
Publishing a message via one of the bus' publication methods will either block until the message has been delivered to all listeners (synchronous) or return immediately (asynchronous). An asynchronous message publication will be queued and processed by one of the workers which will then take care of invoking the handlers in the same way a synchronous publication would. The queue uses a FIFO model such that asynchronously published messages are processed in the order of publication. Albeit, messages might still arrive out of order since multiple message publications can run concurrently and the in case that the handling of the first messages takes is more expensive than the second, the second message might outrun the first and arrive earlier for some handlers.

## Handler invocation
Independently of the message publication mode, a handler can be invoked either synchronously or asynchronously. Synchronous handler invocation simply means that the handler invocation blocks the running message publication until the handler has done its work. Asynchronous invocation will invoke the handler in a different thread and the message publication immediately continues to invoke the next handler.

