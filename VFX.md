Much of the implementation around arbitrarily spawning VFX was taken from [VFXEditor](https://github.com/0ceal0t/Dalamud-VFXEditor).

FFXIV stores VFX objects such as explosions, fireballs, AOE indicators (a.k.a. omens), tethers, etc. under `.avfx` file paths. If you have one of these paths, you can enter it into VFXEditor to spawn it or edit it.

A VFX is classified as either a static VFX or an actor VFX. A static VFX can be placed in arbitrary positions and rotations around the game space as well as having additional controls for its transparency and scale. An actor VFX must be attached to a GameObject actor, and may or may not inherit the transform of its attached actor.

Spawning these VFXs involve using FFXIV hooks. [FFXIVClientStructs](https://github.com/aers/FFXIVClientStructs) contains the known signatures and function input structures for creating and removing VFX objects, and this is bundled into the Dalamud library. At a low level, the game calls the function located at the known signature location when it spawns real VFX, and a plugin can call the same function at that memory signature to replicate that behavior but with custom arguments.

## Static VFX

The signature of the `StaticVfxCreate` function looks something like `E8 ?? ?? ?? ?? F3 0F 10 35 ?? ?? ?? ?? 48 89 43 08`, but FFXIVClientStructs also exposes it as `FFXIVClientStructs.FFXIV.Client.Graphics.Scene.VfxObject.Addresses.Create`. The function input structure is declared in the Delegates class, under `VfxObject.Delegates.Create`. By writing the following C# code:

```csharp
var staticVfxCreateAddress = sigScanner.ScanText(VfxObject.Addresses.Create.String);
StaticVfxCreate = Marshal.GetDelegateForFunctionPointer<VfxObject.Delegates.Create>(staticVfxCreateAddress);
```

where `sigScanner` is Dalamud's `ISigScanner` plugin service, we can create an arbitrarily callable function to create a static VFX.

There is also another native function to call to run the static VFX once created, but all put together, arbitrarily spawning a static VFX is called like so:

```csharp
public void CreateStaticVfx(string path, Vector3 position, float rotation)
{
    Vfx = VfxObject.Create(path, "Client.System.Scheduler.Instance.VfxObject");

    resourceLoader.StaticVfxRun(Vfx, 0.0f, 0xFFFFFFFF);

    UpdatePosition(position);
    UpdateRotation(rotation);
    Update();
}
```

Calling the `VfxObject.Create` function returns a pointer to a native object that holds the data of the VFX object. FFXIVClientStructs already contains the layout of this data under the `VfxObject` struct, so plugin code can easily modify the known parameters of this VFX object. One of these known parameters is the object's position, which can be modified at any time by calling the following function:

```csharp
public void UpdatePosition(Vector3 position)
{
    if (Vfx == null) { return; }
    Vfx->Position = new Vector3
    {
        X = position.X,
        Y = position.Y,
        Z = position.Z
    };
}
```

Same thing goes with rotation, transparency, and other properties.

The result is a static VFX object placed anywhere and anyhow the plugin wants. The most apparent case of static VFX usage in RaidsRewritten is for AOE indicators, or omens. This is for example an orange circle on the ground before an attack snapshots. Through a lot of normal gameplay, most of us have internalized that real attacks snapshot when the omen disappears and not necessarily when the attack VFX is visible. To recreate this, omen VFX objects are set to fade their transparency value moments before "snapshot". The system in charge of this is

```csharp
world.System<FadeOmen>()
    .Each((Iter it, int i, ref FadeOmen fade) =>
    {
        var entity = it.Entity(i);
        fade.ElapsedTime += it.DeltaTime();

        var alpha = Math.Clamp(1.0f - (fade.ElapsedTime / fade.Duration), 0, 1);
        entity.Set(new Alpha(alpha));
    });
```

This particular function goes more into the overall architecture that RaidsRewritten was made under, which is using the [flecs](https://www.flecs.dev) ECS architecture. Another system then applies the new alpha value set to the native `VfxObject` struct.

To make things look nice, destroying static VFX objects also applies a fade-away transparency just like with omens fading. Omens are coded to fade much faster though, to appear consistent with how the game normally fades out omens. The actual native VFX object isn't destroyed until the fade away is done.

## Actor VFX

Actor VFX are handled similarly, but their creation function must contain an existing GameObject to attach to. An actor VFX can be created like so:

```csharp
public void CreateActorVfx(string path, GameObject* caster, GameObject* target)
{
    var pathBytes = Encoding.UTF8.GetBytes(path + '\0');
    fixed (byte* pathPtr = pathBytes)
    {
        Vfx = resourceLoader.ActorVfxCreate(pathPtr, caster, target, -1, (char)0, 0, (char)0);
    }
}
```

The return result in this case is a `VfxData` object, which has basically no mapped memory value controls. Through testing and referencing other projects, I have at least found one memory offset value that controls the scale of some actor VFX objects. The code to declare this mapping looks like this:

```csharp
[StructLayout(LayoutKind.Explicit, Size = 480)]
public struct ActorVfxStruct
{
    [FieldOffset(112)]
    public Vector3 Scale;
}
```

Since there's no controls for the transparency of actor VFX, destroying them will instantly remove their visual. It's an unfortunate limitation but most game VFX are actor VFX.

## Finding VFX

Almost all of the fake visuals in RaidsRewritten come from existing in-game VFX. As long as there's a .avfx path, the code above will be able to arbitrarily spawn it. The process for finding a particular VFX usually goes like this:

- First, have an idea of what VFX is wanted. Most of the time I think hard about what encounter contains a VFX I like.
- Enter that encounter, and with Penumbra's Resource Logger active, play out the encounter until that VFX appears.
- Scroll through the Resource Logger logs to find the .avfx path of the VFX, and try spawning it through RaidsRewritten to evaluate its fit.

Sometimes avfx file paths are grouped by some kind of encounter identifier, and through file listing tools such as [Alpha](https://github.com/NotNite/Alpha), it's possible to scroll through other avfx that are associated with that encounter. Mileage usually varies with this approach.

## Custom VFX

Sometimes, an in-game VFX comes close to the desired effect but isn't quite right. VFXEditor is first used to tweak VFX parameters. This can include anything about the VFX, including its size, attachment point, and duration. Once edited, the custom VFX file is exported as an .avfx file. RaidsRewritten can then load this through a mini-Penumbra implementation.

Under the hood, Penumbra is a file-replacement system. It hooks the game load events and detours them to load an arbitrary file path rather than the real game file path. RaidsRewritten contains just this file-replacement system. The key functions to hook are `GetResourceSyncPrototype` and `GetResourceAsyncPrototype`.

To load custom VFX, each load instance is assigned a real VFX to replace. Right before loading that real VFX path, a file-replacement entry is added that points to the custom VFX path. Then when the game tries to load the real VFX, it will instead load the custom VFX that is bundled with the plugin. In code, the declaration and spawn of the custom VFX looks like this:

```csharp
var vfxPath = component.Direction == Direction.Clockwise ? RotationClockwiseVfxPath : RotationCounterclockwiseVfxPath;
var vfxPathReplacement = component.Direction == Direction.Clockwise ? RotationClockwiseVfxPathReplacement : RotationCounterclockwiseVfxPathReplacement;

var rotationVfx = it.Stage().Entity()
    .Set(new ActorVfx(vfxPath))
    .Set(new ActorVfxSource(component.Target))
    .Set(new ExpectFileReplacement());

var vfxReplacementPath = dalamud.PluginInterface.GetResourcePath(vfxPathReplacement);
it.Stage().Entity()
    .Set(new FileReplacement(vfxPath, vfxReplacementPath))
    .ChildOf(rotationVfx);
```

The component that handles file replacement is `FileReplacement`, and its system looks like this:


```csharp
world.System<ActorVfx, FileReplacement>().TermAt(0).Up()
    .Each((ref ActorVfx vfx, ref FileReplacement replace) =>
    {
        if (vfx.VfxPtr == null && replace.FramesSinceApplication < 0)
        {
            resourceLoader.AddFileReplacement(replace.OriginalPath, replace.ReplacementPath);
            replace.FramesSinceApplication = 0;
            return;
        }

        if (replace.FramesSinceApplication >= 0)
        {
            if (vfx.VfxPtr != null)
            {
                replace.FramesSinceApplication++;
            }

            // Replacements need to stay for a few frames for loading systems to pick them up
            if (replace.FramesSinceApplication == 30)
            {
                resourceLoader.RemoveFileReplacement(replace.OriginalPath);
                replace.FramesSinceApplication = -1;
            }
        }
    });
```

Within `ResourceLoader`, there's this file replacement dictionary that tracks the active file replacements:

```csharp
public struct ReplacementEntry(string path, int count)
{
    public string Path = path;
    public int Count = count;
}

private readonly Dictionary<string, ReplacementEntry> fileReplacements = [];
```

A count is needed in case there are multiple instances of the same file replacement.

---

Now with careful placement and timing of arbitrary VFX objects, it's very possible to make a fake attack that *looks* real, but is of course, unable to actually damage or displace the player.