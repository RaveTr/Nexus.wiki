# Registrars: Definition
In Nexus, registrars are essentially the object registration mechanism used to register your custom objects to the game. Fundamentally, they're just a service that delegates registration appropriately to Neo/Forge/Fabric's own registration systems safely. Registrars also handle edge-cases and ensure namespace segregation of registered objects from different mods using this system in order to avoid any sort of namespace collision.

Registrars are split into 3 main types: Standard, dynamic, and special.

<details open>
<summary><h2>Standard Registrars</h2></summary>

These are probably the ones you'd be most acquainted with as a mod developer. Standard registrars are defined as any <code>net.minecraft.core.Registry<T></code> type. In other words, they're mostly the registries you'd find in <code>net.minecraft.core.registries.BuiltInRegistries</code>. They hold hardcoded objects that aren't serialized for the most part and are only registered once on startup during the registry bootstrap phase.

You would typically use standard registrars to register normal objects like items or blocks. A typical example of registering your own custom block would look something like this:
```java
@RegistrarEntry // Optional, you can use bootstrap methods or some other way to statically initialize this class
public class MyModBlocks {
    private static final ObjectArrayList<Supplier<Block>> BLOCKS = new ObjectArrayList<>(); // Collection type can vary based on your use-case, but this is generally how you'd do it for a standard registry. This is totally optional
    private static final ObjectArrayList<Supplier<Item>> BLOCK_ITEMS = new ObjectArrayList<>(); // If your blocks are going to have their own items, you should also store those separately

    // Can be combined to automatically register a block item and add it to the appropriate collection via other methods within the same class, your own custom methods, etc. This is just a verbose example to showcase the versatility of what the template classes enable you to do when registering objects
    public static final Supplier<Block> EXAMPLE_BLOCK = BlockPropertyWrapperTemplates.registerBlockWithItemFromTemplate(NexusConstants.prefix("example_block"), () -> ..., BlockPropertyWrapperTemplates.BASIC, BLOCKS, BLOCK_ITEMS);

    // You would typically want others to have read-only access to your registered objects
    // Note that others modifying your custom collections won't actually affect objects you've registered to the game (i.e. If they, for instance, try BLOCKS.remove(EXAMPLE_BLOCK), it won't actually remove the block from the game)

    public static ImmutableList<Supplier<Block>> getBlocks() {
        return ImmutableList.copyOf(BLOCKS);
    }

    public static ImmutableList<Supplier<Item>> getBlockItems() {
        return ImmutableList.copyOf(BLOCK_ITEMS);
    }
}
```

Let's break the snippet above down to understand its purpose more clearly:
- We define our block registrar class and annotate it with ``@RegistrarEntry`` (more info on that [below]()).
- We define 2 separate collections to store both our blocks and their respective block items. Note that the generic type here doesn't have to be a wildcard that extends the base classes, we're only doing this for convenience when defining our entries so that we can simply write something like ``Supplier<MyBlockType>`` instead of having to typecast every time we reference our block (assuming it isn't already the base ``net.minecraft.block.Block`` class).
- We define our static ``Supplier<Block>`` entry using ``BlockPropertyWrapperTemplates`` (See the [Property Wrappers]() page for more info).
- Below that, we define the actual shortcut utility methods responsible for registering our custom block using ``NexusServices.REGISTRAR.registerObject(...)``.
- Finally, we define 2 getter methods that wrap our collection of registered blocks and block items in an ``ImmutableList`` so that other mods that interact with ours can have easy (read-only) access to our blocks and items directly instead of having to stream through the registrar to actually find them (assuming they want to iterate through all of our blocks/items instead of referencing any particular one of them).

This process is generally identical for the majority of use-cases when it comes to standard registrars and their object types.
</details>

<details open>
<summary><h2>Dynamic Registrars</h2></summary>

Dynamic registrars are defined as any registry type that can be accessed via <code>net.minecraft.core.RegistryAccess</code> (with the exception of <code>net.minecraft.world.level.Level</code> and <code>net.minecraft.world.level.dimension.LevelStem</code>). They're mainly found within <code>net.minecraft.core.registries.Registries</code> as <code>ResourceKey</code> objects pertaining to their actual registry types. Such pertaining registries typically have Codecs for de/serializing the registered objects from/to their respective JSON files.

For such types, object registration happens on a per-world basis within datapacks (inside of <code>data/{modid}/{registry_key}/</code>), as well as when the ``/datapack reload`` command runs in any given world, and is entirely data-driven via JSON files located within their respective datapack registry directory (e.g. <code>data/mymodid/worldgen/placed_features/my_placed_feature.json</code>). For convenience, though, you would usually define these as object entries within your own registrar class to be automatically data-generated via <code>net.minecraft.core.RegistrySetBuilder</code> and later accessed using <code>net.minecraft.world.level.ServerLevel#registryAccess()</code>. Nexus internally handles that automatically for your mod, as seen in the example below:

```java
@RegistrarEntry // Optional, you can use bootstrap methods or some other way to statically initialize this class
public class DamageTypeRegistrar {
    private static final ObjectArrayList<Supplier<ResourceKey<DamageType>>> DAMAGE_TYPES = new ObjectArrayList<>();

    public static final Supplier<ResourceKey<DamageType>> EXAMPLE_DAMAGE_TYPE = DamageTypeWrapper.create(registerDamageType("example_damage_type", () -> new DamageType("example_damage_type", 0.1F)))
            .builder()
            .withLocalizedDeathMessageComponent("%1$s died due to this example damage type!")
            .build()
            .getOwnerDamageType();


    private static Supplier<ResourceKey<DamageType>> registerDamageType(ResourceLocation id, Supplier<DamageType> actualDamageTypeSup) {
        Supplier<ResourceKey<DamageType>> damageTypeSup = NexusServices.REGISTRAR.registerDatapackObject(id, b -> actualDamageTypeSup, Registries.DAMAGE_TYPE);
        DAMAGE_TYPES.add(damageTypeSup);
        return damageTypeSup; // Nexus internally handles generating data for all serializable datapack objects. After registering your damage type here, for example, just run data and the file will automatically generate right where it needs to be
    }

    private static Supplier<ResourceKey<DamageType>> registerDamageType(String id, Supplier<DamageType> actualDamageTypeSup) {
        return registerDamageType(NexusConstants.prefix(id), actualDamageTypeSup);
    }
    
    public static ImmutableList<Supplier<ResourceKey<DamageType>>> getDamageTypes() { // Read-only view of our collection
        return ImmutableList.copyOf(DAMAGE_TYPES);
    }

    // Can be in its own separate class
    public static DamageSource exampleDamageType(Level targetLevel) {
        return new DamageSource(targetLevel.registryAccess().lookupOrThrow(Registries.DAMAGE_TYPE).getOrThrow(DamageTypeRegistrar.EXAMPLE_DAMAGE_TYPE.get()), null, null);
    }
}
```
Let's break this one down as well:
- We define our damage type registrar class and annotate it with ``@RegistrarEntry`` (more info on that [below]()).
- We define our own collection of custom damage type resource keys for easy access later on if needed without needing to stream through using the ``REGISTRAR`` service once again.
- We define our own damage type using ``DamageTypePropertyWrapper.create(...)`` (See the [Property Wrappers]() page for more info).
- We define our actual shortcut utility registration methods using ``NexusServices.REGISTRAR.registerDatapackObject(...)``.
- Finally, we define an ``ImmutableList`` wrapping around our collection for a nice and clean read-only view of our custom damage types.

Dynamic object registration is more or less similar across most cases, though different datapackable objects have their own nuances depending on what you're working with (e.g. ``DimensionType``, ``Biome``, and ``LevelStem`` each differ in the actual objects you're meant to return by consuming ``net.minecraft.data.worldgen.BootstapContext`` to register them accordingly). Nexus provides template examples through javadocs in the ``com.mememan.nexus.template.example`` package.

</details>

<W.I.P>