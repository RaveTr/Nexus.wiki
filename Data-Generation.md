# Fundamentals in Data Generation
Data generation is one of the most useful utilities in Minecraft modding. It allows modders to automatically generate resource/data pack files rather than manually writing them all out. It also generates all that bulk without the caveat of subtle annoyances like basic syntactical mistakes or undefined references through spelling errors and the likes.

## Data Generation and Nexus
Usually, you would use your loader's datagen API (or pick a loader and have it output its data to your ``common`` submodule if you're working with Multiloader/Arch), so it's totally valid to ask yourself: What does Nexus actually provide that would streamline working with datagen?

Nexus actually has a [Data Generator service](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/platform/services/DataGenerator.java) that provides a number of different tools to make working with data generation more convenient. The primary purpose of this service is to manipulate how Nexus itself generates data for your mod (we'll delve into that below, see [ModDatagenConfig](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/ModDatagenConfig.java) for some prelim info), but it still provides a registration mechanism for data providers to allow developers working on Multiloader the liberty of writing their providers in their ``common`` submodules.

<details open>
<summary><h2>Getting Started with Nexus Data Generation</h2></summary>

### Configuring Nexus
This is the primary driver for working with Nexus datagen in the first place. Allowing Nexus to generate data for your mod is about as easy as:

```java
@DatagenRegistrarEntry // You can also initialize your class via other means if you want to. Just make sure it's initialized at the correct time to allow for provider registration to pass without any issues
public class TestDatagenRegistrar {
    // Default config, same as 'new ModDatagenConfig("example_mod", true, Map.of(), Set.of(), Set.of())'
    public static final ModDatagenConfig EXAMPLE_MOD_CONFIG = NexusServices.DATA_GENERATOR.registerConfigForMod(ModDatagenConfig.defaultConfig("example_mod_id"));
}
```

Information regarding what each parameter passed in does is provided in ModDatagenConfig (as linked above), but the parameters are essentially, in summary:
- Mod id 
- Whether to generate data/run data providers at all for said mod id
- [Duplicate data policies](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/DuplicateDataPolicy.java) mapped to provider types (how providers should handle duplicate data entries)
- [Provider types](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/NexusProviderTypes.java) whose entries should be thoroughly validated for nullity (i.e. throw an exception if there are missing entries for said providers, more on that below)
- Disabled provider types

Nexus ignores generating data for mods without ``ModDatagenConfig`` objects mapped to them.

</details>

<details open>
<summary><h2>Nexus Data Providers</h2></summary>

### Standard Data Providers

Nexus API natively supports auto datagen for all provider types listed in the [NexusProviderTypes](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/NexusProviderTypes.java) class (support for custom provider types can be added by implementing the [ProviderType](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/ProviderType.java) interface in your own enum/class/etc.). Each provider type has its own corresponding implementation (e.g. [StandardModelProvider](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/standard/resource_pack/StandardModelProvider.java) for ``NexusProviderTypes#MODEL_PROVIDER``). 

The way these providers work is that they gather a list of ``DataGenPropertyWrapper`` instances (see the [Property Wrappers](https://github.com/RaveTr/Nexus/wiki/property-wrappers) page for more info) and process them based on both individual configuration and provider configuration, where individual configuration always takes priority. For example, if some instance of ``DataGenPropertyWrapper`` had ``excludeFromNativeDataGen`` set to ``true``, it would be filtered out and thus not accounted for, even if ``validateAllEntries`` is set to ``true`` for any given provider.

### Provider Config Specification

As mentioned above, you can configure how Nexus API's data providers handle cases such as duplicates and missing entries for a mapped ``PropertyWrapper`` object.

For handling duplicate cases, providers can be mapped to use a specific [DuplicateDataPolicy](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/DuplicateDataPolicy.java):
- ``CRASH`` - Default behaviour, Nexus API throws an ``IllegalStateException`` detailing the duplicate objects' info.
- ``EXCLUDE_WARN`` - Skips processing duplicate objects, retaining generated data for the original. Logs the duplicate objects' info.
- ``EXCLUDE_SILENT`` - Same as ``EXCLUDE_WARN`` but without logging.
- ``OVERRIDE_WARN`` - Duplicate objects overwrite their previous counterparts. Logs the duplicate objects' info.
- ``OVERRIDE_SILENT`` - Same as ``OVERRIDE_WARN``, but without logging.

Now, there are cases where you may want to enforce the presence of data for some of your own objects. Perhaps you want to enforce loot table datagen for blocks whose ``PropertyWrapper`` objects inherit from some template ``PropertyWrapper`` via ``DataGenPropertyWrapperBuilder#requiresDatagenEntry(...)``:

```java
// Wherever you store your templates

public static final BlockPropertyWrapper<Block> SOME_BLOCK_TEMPLATE = new BlockPropertyWrapper<>()
        .builder() // Since we don't define a loot table mapping function here using #withLootTable(...), any BPW inheriting from this template will have to do so by itself
        .requiresDatagenEntry(NexusProviderTypes.LOOT_TABLE_PROVIDER, true)
        .build();

// Wherever you store your actual blocks (doesn't have to look like this verbatim, this is just an example)

public static final Supplier<Block> SOME_BLOCK = BlockPropertyWrapperTemplates.registerBlockWithItemFromTemplate(new ResourceLocation("your_mod_id", "your_block_id"), () -> ..., SOME_BLOCK_TEMPLATE); // Problem: We didn't define a loot table for this block and its template doesn't specify a loot table mapping function, since we didn't use #registerWithItemAndChain(...) or similar
```

(You could also enforce provider-wide validation through your ``ModDatagenConfig``, as mentioned above.)

Since we didn't define a loot table mapping function anywhere for ``SOME_BLOCK``, we'll get a crash that looks like this:

```
java.lang.IllegalStateException: Missing loot table: your_mod_id:blocks/your_block_id (required by mod of ID: your_mod_id), either because validateAllEntries is set to true for this provider or the object itself requires validation through DataGenBasedPropertyWrapper#getProviderTypeRequisites().
```

Which in-turn indicates that our provider validation is working as expected, and ensures that we don't forget to map loot tables to blocks inheriting from ``SOME_BLOCK_TEMPLATE``.

If you want to disable specific native Nexus API data providers while keeping some others enabled, you can do so through your ``ModDatagenConfig``:

```java
// If you want to disable the StandardModelProvider, responsible for generating data for all ModelBasedPropertyWrapper types
public static final ModDatagenConfig YOUR_MOD_CONFIG = new ModDatagenConfig("your_mod_id", true, Map.of(), Set.of(), Set.of(NexusProviderTypes.MODEL_PROVIDER));
```

Nexus will always output data corresponding to each mod under its namespace (e.g. ``data/your_mod_id``, ``assets/some_other_mod_that_uses_nexus_in_your_workspace``). It also behaves as expected on Forge when you specify multiple mod IDs to run ``GatherDataEvent`` for in your ``build.gradle`` file (e.g. ``your_mod_id/data/...``, ``some_other_mod_id/data/...``).

</details>

<details open>
<summary><h2>Registering your own Data Provider</h2></summary>

As mentioned above, Nexus API provides a few methods to allow for the registration of your own data providers.

There are 2 methods (excluding their overloads) that you can call to register your own providers to Nexus: [DataGenerator#registerDataProvider](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/platform/services/DataGenerator.java#L73) and [DataGenerator#registerModDataProvider](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/platform/services/DataGenerator.java#L86).

```java
@DatagenRegistrarEntry
public class ExampleDatagenRegistrar {
    public static final ModDatagenConfig EXAMPLE_MOD_CONFIG = NexusServices.DATA_GENERATOR.registerConfigForMod(ModDatagenConfig.defaultConfig("example_mod_id"));

    // Doesn't have to be in a static constructor block, but you get the point
    static {
        NexusServices.DATA_GENERATOR.registerDataProvider("your_mod_id", (targetPackOutput, registryLookupProvider) -> new CustomBareDataProvider(targetPackOutput, registryLookupProvider, ...)); // You're responsible for the arguments passed in (duh), so you could probably do lambda method references, etc.
        NexusServices.DATA_GENERATOR.registerModDataProvidedr("your_mod_id", (targetPackOutput, registryLookupProvider) -> new CustomModDataProvider(targetPackOutput, registryLookupProvider, ...));
    }
}
```

As for the differences between both methods:
- ``#registerDataProvider(...)`` - Allows for an output of any type implementing Minecraft's ``DataProvider`` interface. Nexus won't interfere beyond queuing registered bare data providers to the respective loader's own data generation mechanism.
- ``#registerModDataProvider(...)`` - Allows for an output of any type implementing Nexus API's ``ModDataProvider``. Note that you are still responsible for handling duplicate and nullity validation cases. Nexus handles the rest of the config evaluation as specified above.

</details>

To summarize, Nexus API provides the convenience of automatically generating data interfacing with its robust [PropertyWrapper](https://github.com/RaveTr/Nexus/wiki/property-wrappers) system while giving you, the end-developer, the flexibility to tinker with how it behaves or implement your own custom providers as needed.