## Plugin not working

Q: I installed TerraformGenerator, why isn't it working?
   
A: Here are 2 common reasons why:

* You didn't install [Drycell](https://www.spigotmc.org/resources/drycell.73386/), Drycell is needed for TerraformGenerator to work.
* You didn't follow methods [1](https://github.com/Hex27/TerraformGenerator/wiki/Getting-Started#method-one) or [2](https://github.com/Hex27/TerraformGenerator/wiki/Getting-Started#method-two). These methods are needed in order for TerraformGenerator to generate the world.

If you did both of the fixes suggested above, you should find the startup log of TerraformGenerator, and the reason why it's disabled/not working should be there. You can always join our [discord server](https://discord.gg/yW7JcqM) for further support

***

## Pregenerating the World

Q: How do I pre-generate the world?
   
A: There are a _lot_ of plugins that can do this, I'll list some of them:

* [Fast Chunk Pregenerator](https://www.spigotmc.org/resources/fast-chunk-pregenerator.74429/) - `/fcp start <radius> [worldName]`
* [Chunkmaster](https://www.spigotmc.org/resources/chunkmaster.71351/) - `/chm generate [worldName] <radius> `
* [Chunky](https://www.spigotmc.org/resources/chunky.81534/) - `/chunky radius <radius>` then `/chunky start`

The commands listed _can_ be used. However, we recommend taking a look at their respective wiki/spigot page for more information. Pregenerating the world may take some time, and a bit of resources. We don't recommend pre-generating while players are online.