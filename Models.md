Much of the implementation around spawning arbitrary models is taken from [Brio](https://github.com/Etheirys/Brio).

Brio is a gposing tool, meaning that its operations are limited to spawning models and props in gpose, and has calls to destroy all custom objects upon exiting gpose. However, its operations to arbitrarily spawn models is perfectly functional outside of gpose.

A natural concern is then would spawning models outside of gpose pose a bannable risk? Through my investigation and testing, I do not believe there's anything abnormal that will be sent to official SE servers *as long as* fake models are set to untargetable.

This testing involves using Dalamud's own tool for tracking outbound network packets.

*under construction*