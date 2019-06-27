# Better documentation coming soon

### If you don't have Custom Items, you can still include the Custom Items API in your plugin! Just use this placeholder jar:
https://github.com/jojodmo/CustomItems/blob/master/API/CustomItemsAPI_PLACEHOLDER.jar
Note that this is non-functional, but when a server with Custom Items installed uses your plugin, the API will work as intended!

# API Documentation

One way you can check if the server has Custom Items installed by using

```java
boolean customItemsInstalled = Bukkit.getPluginManager().getPlugin("CustomItems") != null;
```

The API can be accessed using the class
`com.jojodmo.customitems.api.CustomItemsAPI`

Each method has JavaDocs attached, so you can read the documentation by looking at those. The most important methods are:

```java
ItemStack getCustomItem(String id)
```

and

```java
String getCustomItemID(ItemStack stack)
```

You can also view the source code of the API here: https://github.com/jojodmo/CustomItems/blob/master/API/CustomItemsAPI.java