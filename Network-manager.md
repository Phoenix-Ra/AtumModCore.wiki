## Basics

This class simplifies the registering and working with the packets.

So, you need to worry only about implementing the classes to handle packets


**Registering packets:**

The registering of the packets has to be made on FMLInitializationEvent.

If you do that before the FMLInitializationEvent, you will get an error.
Cause this feature initializes on FMLPreInitializationEventevent.

The method to register the packet: AtumMod#getNetworkManager#registerMessage(IMessageHandlerclass, IMessage class, Side)

Example: 

    @Mod.EventHandler
    public void init(FMLInitializationEvent event) {
            getNetworkManager().registerMessage(PacketHandlerPerformDisplayAction.class,
                    PacketPerformDisplayAction.class,
                    Side.CLIENT
            );
            getNetworkManager().registerMessage(PacketHandlerDisplayEvent.class,
                    PacketDisplayEvent.class,
                    Side.SERVER
            );
    }

**Sending the packets**

Important: You have to register packet first


You can use the following methods to send packets:

- sendToServer(IMessage packet)

- sendTo(IMessage message, EntityPlayerMP player)

- sendToAll(IMessage message)

These are the basic methods, the class contains few extra methods you can check.


## Advanced

Here you can learn extra methods to use, which are mostly attached to atummod features like display.

### Display network

Currently, you can send [display events](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/network/NetworkManager.java#L71) to the server and catch them on a server with [events](https://github.com/Phoenix-Ra/AtumModCore/tree/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/events/network).

Also, you can [send actions](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/network/NetworkManager.java#L64) to perform on a client side.




