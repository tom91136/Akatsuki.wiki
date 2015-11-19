The only classes you will need are:

* `com.sora.util.akatsuki.Akatski` - The only public API
* `com.sora.util.akatsuki.Arg` - The `@Arg` annotation
* `com.sora.util.akatsuki.ArgConfig` - The `@ArgConfig` annotation for `@Arg`
* `com.sora.util.akatsuki.Retained` - The `@Retained` annotation
* `com.sora.util.akatsuki.RetainedConfig` - The `@RetainedConfig` annotation for `@Retained'

All calls are to be made with static methods in `Akatsuki`, two major features of this class is save and restore.

**Save**

To be called when you want to save instance fields to a bundle. For example:
```
Akatsuki.save(Object, Bundle);
```

**Restore**

To be called when you want to restore instance fields from a bundle. For example:
```
Akatsuki.restore(Activity, Bundle);
```
