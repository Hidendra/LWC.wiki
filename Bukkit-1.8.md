New builds are available to support the doors added in Minecraft 1.8 on [Jenkins](http://ci.griefcraft.com/job/LWC/). Use build [#922](http://ci.griefcraft.com/job/LWC/922/) or higher.

## Config Updates

**You will not be able to protect the new doors by default**. If you want them to be protectable, you must edit `plugins/LWC/core.yml` and add the new blocks to the `protections.blocks` section. For example:

<pre>
    blocks:
        chest:
            enabled: true
            autoRegister: private
        furnace:
            enabled: true
            autoRegister: private
        dispenser:
            enabled: true
            autoRegister: private
        sign:
            enabled: true
            autoRegister: private
        wooden_door:
            enabled: true
        iron_door:
            enabled: true
        spruce_door:
            enabled: true
        birch_door:
            enabled: true
        jungle_door:
            enabled: true
        acacia_door:
            enabled: true
        dark_oak_door:
            enabled: true
        trap_door:
            enabled: true
        fence_gate:
            enabled: true
        trapped_chest:
            autoRegister: private
            enabled: true
</pre>

Notice the added `spruce_door` down to `dark_oak_door`.

Once you've added those to your config, restart the server and you will be able to protect the new doors!