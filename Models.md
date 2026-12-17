Much of the implementation around spawning arbitrary models is taken from [Brio](https://github.com/Etheirys/Brio).

Brio is a gposing tool, meaning that its operations are limited to spawning models and props in gpose, and has calls to destroy all custom objects upon exiting gpose. However, its operations to arbitrarily spawn models is perfectly functional outside of gpose.

A natural concern is then would spawning models outside of gpose pose a bannable risk? Through my investigation and testing, I do not believe there's anything abnormal that will be sent to official SE servers *as long as* fake models are set to untargetable.

This testing involves using Dalamud's own tool for tracking outbound network packets.

## Model Creation

A fake model is created by calling

```csharp
var idx = ClientObjectManager.Instance()->CreateBattleCharacter();
```

This returns an object index, which can then be used to get the `Character*` pointer:

```csharp
var character = ClientObjectManager.Instance()=>GetObjectByIndex(idx)
```

From here, this character object can be casted to a `BattleChara*` object and then have its properties modified. The most important value to set is

```csharp
battleChara->TargetableStatus = 0;
```

as this will prevent targeting a fake actor and sending an invalid target request to official game servers.

Models in FFXIV are typically targetable entities that can perform animated actions. Every model has its own ID, although player character models have an ID of 0. To make our fake model load the appearance of a real model, set its `ModelCharaId` like so:

```csharp
(&battleChara->ModelContainer)->ModelCharaId = modelId;
```

Then, enable its visibility by calling

```csharp
if (battleChara->IsReadyToDraw())
    battleChara->EnableDraw();
```

There's a few other operations to call on the fake model before enabling draw if needed:

```csharp
// Needed to get Actor VFX to play on GameObject
battleChara->RenderFlags = 0;
// Get idle/movement sounds working
var go = dalamud.ObjectTable.CreateObjectReference((nint)battleChara);
battleChara->CharacterSetup.CopyFromCharacter((Character*)go.Address, CharacterSetupContainer.CopyFlags.None);
```

Typically if an actor VFX needs to be played at a location without a real actor present, a fake, invisible actor is first spawned there, and then the actor VFX is attached to that fake actor.

## Model Deletion

A fake model is deleted like so:

```csharp
var obj = (BattleChara*)ClientObjectManager.Instance()->GetObjectByIndex(objectId);
if (obj != null)
{
    obj->DisableDraw();
    ClientObjectManager.Instance()->DeleteObjectByIndex(objectId, 0);
}
```

One gotcha to lookout for is earlier during model creation, it's possible to create an `IGameObject` reference to the fake model through `IObjectTable`. When the fake model is deleted, this `IGameObject` reference is not invalidated in any way, and will crash the game if any operation is then performed on it. It's recommended to store the fake model object ID and retrieve the `Character*` pointer from `ClientObjectManager` any time the native reference is needed.

## Animations



*under construction*