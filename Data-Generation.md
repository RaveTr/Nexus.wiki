# Fundamentals in Data Generation
Data generation is one of the most useful utilities in Minecraft modding. It allows modders to automatically generate resource/data pack files rather than manually writing them all out. It also generates all that bulk without the caveat of subtle annoyances like basic syntactical mistakes or undefined references through spelling errors and the likes.

## Data Generation and Nexus
Usually, you would use your loader's datagen API (or pick a loader and have it output its data to your ``common`` submodule if you're working with Multiloader/Arch), so it's totally valid to ask yourself: What does Nexus actually provide that would streamline working with datagen?

Nexus actually has a [Data Generator service](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/platform/services/DataGenerator.java) that provides a number of different tools to make working with data generation more convenient. The primary purpose of this service is to manipulate how Nexus itself generates data for your mod (we'll delve into that below, see [ModDatagenConfig](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/ModDatagenConfig.java) for some prelim info), but it still provides a registration entrypoint for data providers to allow for developers working on Multiloader the liberty of writing their providers in their ``common`` submodules.

<details open>
<summary><h2>Getting Started with Nexus Data Generation</h2></summary>

### Configuring Nexus
This is the primary driver for working with Nexus datagen in the first place. Allowing Nexus to generate data for your mod is about as easy as:

```java
@DatagenRegistrarEntry // You can also initialize your class via other means if you want to. Just make sure it's initialized at the correct time to allow for provider registration to pass without any issues
public class TestDatagenRegistrar {
    // Default config, same as new ModDatagenConfig("example_mod", true, Map.of(), Set.of(), Set.of())
    public static final ModDatagenConfig EXAMPLE_MOD_CONFIG = NexusServices.DATA_GENERATOR.registerConfigForMod(ModDatagenConfig.defaultConfig("example_mod_id"));
}
```

Information regarding what each parameter passed in does is provided in ModDatagenConfig (as linked above), but the parameters are essentially, in summary:
- Mod id 
- Whether to generate data/run data providers at all for said mod id
- [Duplicate data policies](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/DuplicateDataPolicy.java) mapped to provider types (how providers should handle duplicate data entries)
- [Provider types](https://github.com/RaveTr/Nexus/blob/1.20.1-multiloader/common/src/main/java/com/mememan/nexus/datagen/NexusProviderTypes.java) whose entries should be thoroughly validated for nullity (i.e. throw an exception if there are missing entries for said providers, more on that below)
- Disabled provider types

</details>
< W.I.P >