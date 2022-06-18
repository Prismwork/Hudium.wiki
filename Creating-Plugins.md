Hudium itself defined two kinds of plugins: BlockInfoPlugin and EntityInfoPlugin.

By implementing BlockInfoPlugin, you can add custom thingy into the block info.

By implementing EntityInfoPlugin, you can add custom thingy into the entity info.

## Creating a plugin

Create a class implementing BlockInfoPlugin or EntityInfoPlugin:

```java
package example.info.plugin;

import dev.intelligentcreations.hudium.api.info.plugin.BlockInfoPlugin;
import net.minecraft.block.BlockState;
import net.minecraft.client.MinecraftClient;
import net.minecraft.client.font.TextRenderer;
import net.minecraft.client.util.math.MatrixStack;
import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.util.math.BlockPos;

public class ExamplePlugin implements BlockInfoPlugin {
    @Override
    public void addInfo(MatrixStack matrices, MinecraftClient client, PlayerEntity camera, float tickDelta, TextRenderer textRenderer, BlockState state, BlockPos pos, int renderX, int renderY) {
        // Do our things here
    }

    // Method below can be optionally overridden.

    @Override
    public boolean occupySpace() {
        // Defines whether the plugin should take effect.
        // If you are creating plugins that are optionally shown, override this instead of enabled().
        return true;
    }

    @Override
    public int occupySpaceLines() {
        // Defines how many lines the plugin will be shown.
        // Useful when if you want to add info that takes multiple lines.
        return BlockInfoPlugin.super.occupySpaceLines();
    }

    @Override
    public boolean enabled() {
        // Defines whether the plugin is enabled.
        return BlockInfoPlugin.super.enabled();
    }
}
```

Then add the plugin into the "hudium_info" entrypoint in your fabric.mod.json:
```json
{
  "schemaVersion": 1,
  "id": "example",
  "version": "1.0.0",

  "name": "Example",
  "description": "im an example hahaye",
  "authors": [
    "exampleAuthor"
  ],

  "environment": "*",
  "entrypoints": {
    "main": [
      "example.ExampleInitializer"
    ],
    "hudium_info": [
      "example.info.plugin.ExamplePlugin"
    ]
  },
  "mixins": [
    "example.mixins.json"
  ],

  "depends": {
    "fabricloader": ">=0.14.6",
    "fabric": "*",
    "minecraft": "1.19.*",
    "java": ">=17"
  }
}
```

**UNDER CONSTRUCTION**