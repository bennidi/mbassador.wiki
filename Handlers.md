MBassador allows a variety of message handler configurations that will affect how a message
is delivered to a specific listener. There are properties to control the handling of subclasses
of the specified message (the method parameter), the execution order of handlers for the same message type, filters, delivery modes etc.


## Handler declaration

The standard message handler definition looks like the following. It will
receive all messages of type TestMessage or any subtype sequentially.

        // every message of type TestMessage or any subtype will be delivered
        // to this handler
        @Handler
		public void handleTestMessage(TestMessage message) {
			// do something
		}


This handler will receive all messages of type SubTestMessage or any subtype concurrently

        // this handler will be invoked concurrently
		@Handler(delivery = Invoke.Asynchronously)
		public void handleSubTestMessage(SubTestMessage message) {
            // do something more expensive here
		}

This handler will receive all messages of type SubTestMessage or any subtype sequentially, given that they pass the specified filters. This handler will be invoked before the formerly defined one, since it specifies a higher priority.

		// this handler will receive messages of type SubTestMessage
        // or any of its sub types that passes the given filter(s)
        @Handler(priority = 10,
                  delivery = Invoke.Synchronously,
                  filters = {@Filter(Filters.SpecialMessage.class)})
        public void handleFiltered(SubTestMessage message) {
           //do something special here
        }


        @Handler(delivery = Invoke.Synchronously, rejectSubtypes = true)
        @Enveloped(messages = {TestMessage.class, TestMessage2.class})
        public void handleVariousEvents(MessageEnvelope envelope) {
            // the envelope will contain either an instance of TestMessage or TestMessage2
            // if rejectSubtypes were set to 'false' (default) also subtypes of TestMessage or TestMessage2 would be allowed
        }

Note that MBassador invokes the handlers via reflection (under the hood, handlers are found by calling getDeclaredMethods() on each class that subscribed to the bus). For this reason, it is possible to declare handler methods with any modifier. They can be public, protected, package-friendly or even private.

## Annotation properties

|Property|Description|Default|
|---|---|---|
|delivery|Message delivery can either run sequentially(i.e. one listener at a time) or concurrently (i.e. multiple threads are used to deliver the same message to different listeners). Note:The number of parallel threads is configurable per instance using the BusConfiguration|Synchronously|
|priority|The priority is used to determine the order in which a message is delivered to different message handlers that consume the same message type. Higher priority means higher precedence in message delivery.|0|
|rejectSubtypes|The primary message type consumed by a message handler is determined by the type of its parameter.Polymorphism does allow any sub type of that message type to be delivered to the handler as well, which is the default behaviour of any message handler. The handler can be configured to not receive any sub types by specifying thus using this property.|false|
|enabled|A handler can be explicitly disabled to not take part in message delivery.|true|

## Enveloped messages

Since one parameter (the message) does not offer a great deal of flexibility if different types of messages should be consumed, there exists the possibility to wrap a message inside an envelope. An enveloped message handler specifies the message type it consumes by using the @Enveloped annotation in addition to the @Handler annotation. All configurations of @Handler apply to each of the specified message types.

        @Handler(delivery = Invoke.Synchronously, rejectSubtypes = true)
        @Enveloped(messages = {TestMessage.class, TestMessage2.class})
        public void handleVariousMessages(MessageEnvelope envelope) {
            // the envelope will contain either an instance of TestMessage or TestMessage2
            // if rejectSubtypes were set to 'false' (default) also subtypes of TestMessage or TestMessage2 would be allowed
        }


## Inheritance

Message handler inheritance corresponds to inheritance of methods as defined in the Java language itself. A subclass of any class that defines message handlers will inherit these handler and their configuration. It is possible to change (override) the configuration simply by overriding the super class' method and specifying a different configuration. This way, it is also possible to deactivate a message handler of a super class by using the "enabled" property on the overridden method. If a class overrides a method that is configured as a message handler in one of its super classes it is still considered a message handler but of course the implementation of the overriding class will be used.



