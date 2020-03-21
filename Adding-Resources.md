Assets and data are both resources, these are the things you put in your (guess where) assets and data folder!

adding a resource
```java
net.devtech.rrp.api.RuntimeResourcePack.INSTANCE.addXXX();
```
the RuntimeResourcePack has all the methods you need for creating assets on the fly, all the methods there are documented, but I will provide a few examples

```java
public MyMod implements ModInitializer {
   @Override
   public void onInitialize() {
      Identifier itemId = new Identifier("my_mod", "test_item");
      Registry.register(ITEM, itemId, new Item(new Item.Settings().group(ItemGroup.MISC)));
      RuntimeResourcePack.INSTANCE.addDefaultItemModel(itemId);
      RuntimeResourcePack.INSTANCE.addAsyncTexture(new Identifier("my_mod", "items/test_item"), () -> {
         BufferedImage image = new BufferedImage(16, 16, BufferedImage.TYPE_INT_RGB);
         ... // draw your texture
         return image;
      });
   }
}
```

RRP works in conjunction with regular old assets of course, so you can choose to autogenerate some assets, and make the rest normal assets, you don't have to generate that texture, you just have to make sure it's in the right directory.

RRP doesn't support every possible json *yet*, there are a few builders to help with a few, but the rest you can use
templates, or raw strings if you want, the methods you should look at are RuntimeResourcePack#addRawResource, and RuntimeResourcePack#addRawStringResource, and their Async counterparts