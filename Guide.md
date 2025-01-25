This is the guide for adding your own patches to the Avatar mod.

### Warning. The mod wasn't intended to be a "framework" or a robust rendering system, so future updates can always break your patches. Use at your own risk.

First of all, you will want to set up a Mod folder following [this](https://rimworldwiki.com/wiki/Modding_Tutorials/Mod_Folder_Structure). Put your textures in the `Textures` folder, and then add the appropriate defs into the `Defs` folder according to the following sections.

Alternatively, you can directly modify the mod itself. In this case you could instead put your textures in the `Assets` folder; the textures here will not be compressed by the game, and can be reloaded in-game with a dev-action without needing to restart the game. However you will need to handle yourself the mod-updates in the future.

## Basic def entry
A basic XML def entry would look like
```xml
<Avatar.AvatarSomethingDef>
    <defName>Some_Name</defName>
    <typeName>Used_For_This_Type</typeName>
    <geneName>Used_For_This_Gene</geneName> <!-- for xenogenes only -->
    <unisexPath>Path/To/Your/Texture</unisexPath>
    <!-- other fields -->
</Avatar.AvatarSomethingDef>
```
where you should replace `Something` with the type of thing that you want to patch. Here is a complete list:
- stylings: `FaceTattoo`, `BodyTattoo`, `Beard`, `Hair`, `HeadHediff` and `BodyHediff` (e.g., bionics, tentacles);
- apparels: `Backgear`, `Bodygear`, `Facegear`, `Headgear`;
- xenogene: `Head`, `Body`, `Ears`, `Nose`, `Mouth`, `Brows`, `Facial`, `Headbone`, `Eyes`, `Back` (rendered behind body).

For a complete list, see the [source](https://github.com/bolphen/rimworld-avatar/blob/main/Source/DataTypes.cs).

**Optional.** For all defs, you can specify different textures used for children and newborns, as well as gender-specific ones.
```xml
    <unisexChildPath>Path/To/Texture/For/Kids</unisexChildPath>       
    <unisexNewbornPath>Path/To/Texture/For/Babies</unisexNewbornPath>
    <femalePath>Path/To/Texture/For/Ladies</femalePath>
    <femaleChildPath>Path/To/Texture/For/Girls</femaleChildPath>
    <!-- and all other female/male + Child/Newborn combinations -->
```
**Optional.** Texture paths follow the vanilla scheme for masks: for a texture named `texture.png`, you can create a `texturem.png` next to it, whose red channel will then be used to determine the mask for recoloring. For example, for prestige cataphract helmet, here are the basic texture and the mask file: the red area is marked for recoloring so that the golden part won't be touched.

<img src="https://github.com/bolphen/rimworld-avatar/blob/main/Assets/Core/Apparel/Headgear/ArmorHelmetCataphractPrestige.png" width=100/>
<img src="https://github.com/bolphen/rimworld-avatar/blob/main/Assets/Core/Apparel/Headgear/ArmorHelmetCataphractPrestigem.png" width=100/>

## Stylings
For beard and hair, `defName` should be `Hair_HairName` or `Beard_BeardName`.

## Apparels
`defName` should be identical to that of the apparel.

The four types of apparels are separated based on their rendering order.
- `Backgear`: backpacks and quivers, rendered behind the torso
- `Bodygear`: other body gear, rendered in front of the torso
- `Facegear`: masks, etc., that go above the face but under the hair
- `Headgear`: helmets, etc., that are at the top

For headgear you can also add the extra fields `hideHair`, `hideBeard`, `hideTop` to fine tune the behavior of hair/beard.
```xml
    <hideHair>true</hideHair>   <!-- hide hair entirely                    -->
    <hideTop>10</hideTop>       <!-- only hide the top 10 rows of the hair -->
    <hideBeard>true</hideBeard> <!-- hide beard entirely                   -->
```

## Xenogene
`defName` can be arbitrary. `geneName` should be identical to the defName of the gene.

Eye colors can be specified with the fields `color1` (sclera) and `color2` (iris).

There are a few other ad hoc fields, subjected to future changes. See [here](https://github.com/bolphen/rimworld-avatar/blob/main/Defs/Misc.xml) for examples.

## Custom head

For robots or aliens, it's probably better to replace the whole head and facial features. In this case, you can use an `AvatarHeadDef` with `ParentName="custom"`. The `defName` should be `Head_HeadName` if you have a human or `Head_HeadName_RaceName` if you have a custom race.

The `custom` template uses the following
```xml
    <Avatar.AvatarHeadDef Name="Custom" Abstract="True">
        <hideHair>true</hideHair>
        <hideBeard>true</hideBeard>
        <hideTattoo>true</hideTattoo>
        <hideWrinkles>true</hideWrinkles>
        <hideEyes>true</hideEyes>
        <hideEars>true</hideEars>
        <hideNose>true</hideNose>
        <hideMouth>true</hideMouth>
    </Avatar.AvatarHeadDef>
```
The body graphics can be tied to the head by adding the follwing to the `AvatarHeadDef`
```xml
        <forceBodyType>BodyName</forceBodyType>
```
which will link to an `AvatarBodyDef` with `defName` `Body_BodyName`.


