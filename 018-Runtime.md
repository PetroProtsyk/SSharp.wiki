# Run-time #

![](/PetroProtsyk/SSharp/wiki/004%20Runtime/RuntimeInfrastructure.GIF)

This class diagram shows the base classes of Runtime infrastructure. Numbers shows the order in which items will be activated during Initialization of RuntimeHost. If they are already manually set value will not be overriden. So, it is possible to provide RuntimeHost with a custom implementation for those classes