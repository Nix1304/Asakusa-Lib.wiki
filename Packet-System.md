This library provides an advanced packet system. It's add a 2 class: `BaseMessage<T: Any>` and `BaseMessageHandler<T: BaseMessage>`.
You need to create a class that extends a `BaseMessage`. In generic put this class. Add needed variables in the class body, then create an empty constructor and constructors that you need.

Inside class create another class, that extends `BaseMessageHandler`. In generic put your message class. In Handler you can override two methods: `client` and `server`. `client` calls when packet on client, `server` calls when a packet on the server.

You can mark a class with `@Packet(side: Side)`. That will auto-register it.

Example:

```kotlin
@Packet(Side.CLIENT, Side.SERVER)
class TestMessage: BaseMessage<TestMessage> {
    var toSend: String
    var toSendInt = 0

    constructor(toSend: String, toSendInt: Int): super() {
        this.toSend = toSend
        this.toSendInt = toSendInt
    }
    constructor(): this("", 0)

    class Handler: BaseMessageHandler<TestMessage>() {
        override fun client(msg: TestMessage, handler: NetHandlerPlayClient) {
            println(StatCollector.translateToLocal(msg.data?.toSend))
        }
    }
}

```

Sending:

```kotlin
NetworkManager.networkInstance.sendTo(TestMessage("ru.test", 228), e.entity as EntityPlayerMP)
```