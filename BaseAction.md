# 技能使用

在每个职业的[CustomCombo](https://github.com/ArchiDog1998/XIVAutoAttack/tree/main/XIVAutoAttack/Combos/CustomCombo)中都有该职业能够使用的所有技能，这些技能均为[BaseAction](https://github.com/ArchiDog1998/XIVAutoAttack/tree/main/XIVAutoAttack/Actions/BaseAction)类。本插件基于大量的技能状态来判断当前循环的所处阶段。因此先介绍有关技能冷却相关的API。

## 技能冷却

技能可用属性

| 属性                                                         | 描述                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [IsCoolDown](https://github.com/ArchiDog1998/XIVAutoAttack/blob/main/XIVAutoAttack/Actions/BaseAction/BaseAction_Cooldown.cs#L81) | 该技能是否处于冷却状态。其中充能类技能如果没满依然认为还在冷却中。 |
| [MaxCharges](https://github.com/ArchiDog1998/XIVAutoAttack/blob/main/XIVAutoAttack/Actions/BaseAction/BaseAction_Cooldown.cs#L96) | 技能的最大充能数目，大多数技能仅有一层。                     |
| [CurrentCharges](https://github.com/ArchiDog1998/XIVAutoAttack/blob/main/XIVAutoAttack/Actions/BaseAction/BaseAction_Cooldown.cs#L104) | 当前技能的充能数目                                           |

技能可用方法

| 方法                                                         | 描述                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [ElapsedAfterGCD](https://github.com/ArchiDog1998/XIVAutoAttack/blob/main/XIVAutoAttack/Actions/BaseAction/BaseAction_Cooldown.cs#L19-L24) | 技能进入冷却后多少GCD及能力技了，这个GCD的时长为当前技能引发的GCD时长。 |
| [ElapsedAfter](https://github.com/ArchiDog1998/XIVAutoAttack/blob/main/XIVAutoAttack/Actions/BaseAction/BaseAction_Cooldown.cs#L32-L37) | 技能进入冷却后多少秒了。                                     |
| [WillHaveOneChargeGCD](https://github.com/ArchiDog1998/XIVAutoAttack/blob/main/XIVAutoAttack/Actions/BaseAction/BaseAction_Cooldown.cs#L46-L51) | 在加下来几个GCD及能力技后，是否有起码一层可以释放。          |
| [WillHaveOneCharge](https://github.com/ArchiDog1998/XIVAutoAttack/blob/main/XIVAutoAttack/Actions/BaseAction/BaseAction_Cooldown.cs#L59-L64) | 在几秒后，是否起码有一层可以释放。                           |

上述API能保证在一个GCD中返回的值不变，以保证教学模式正常运行。

## 常规信息

与技能本身有关的常见信息

| 属性 | 描述 |
| ---- | ---- |
| [CastTime](https://github.com/ArchiDog1998/XIVAutoAttack/blob/main/XIVAutoAttack/Actions/BaseAction/BaseAction_Cooldown.cs#L86) | 技能的咏唱时间，和技能描述中的咏唱时间相同。                 |
| EnoughLevel | 当前玩家等级是否达到该技能的释放等级条件。 |
| IsRealGCD | 该技能是否为GCD，即是否会让GCD开始冷却。 |
| MPNeed | 返回当前状态下释放该技能所需蓝量。 |

## 技能目标

与技能的释放目标有关的信息。注意，以下属性只有在使用了`ShouldUse`，且返回为`true`时才有访问查看的价值。

| 属性          | 描述                                                         |
| ------------- | ------------------------------------------------------------ |
| Target        | 当前技能如果要释放，那么目标是谁。                           |
| IsTargetBoss  | 当前技能的目标是否为Boss，判断方法为总血量是否够厚。         |
| IsTargetDying | 当前技能的目标是否快要死了，用于判断倾泻资源，判断方法为当前血量是否够少。 |

## 技能使用

技能使用中最为重要的，同时也是调用次数最多的为`ShouldUse` 。

### ShouldUse

该方法用于判断技能是否能够被基本使用，其中有较多参数。

| 参数             | 描述                                                         |
| ---------------- | ------------------------------------------------------------ |
| act              | 技能本身，用于返回。                                         |
| mustUse          | 是否必须使用，忽略技能提供的buff，忽略AOE怪的数量判断，大部分大招需要设为true |
| emptyOrSkipCombo | 跳过连击判断或者如果是充能技能，不保留层数释放。             |

默认情况下，充能的能力技能只会保证技能始终在冷却，也就是尽可能保持最大层数，不溢出。一般来说在爆发期会将empty设为true。

### AddOtherCheck

该方法用于加入用户自己的在判断该技能必要的判断。往往和自己的循环特征有关，为保证技能的额外判断只添加一次，需要将这些判断写在类的静态构造器内。

``` c#
using XIVAutoAttack.Actions;
using XIVAutoAttack.Combos.Basic;
using XIVAutoAttack.Data;
using XIVAutoAttack.Helpers;
using static XIVAutoAttack.Combos.Tank.WARCombos.WARCombo_Qiushui;

namespace XIVAutoAttack.Combos.Tank.WARCombos;

internal class WARCombo_Qiushui :WARCombo_Base<CommandType>
{
    public enum CommandType : byte
    {
        None,
    }
    
    static WARCombo_Qiushui()
    {
        //保证原初之魂释放期间内，战场风暴能覆盖到
        InnerBeast.AddOtherCheck(b => !Player.WillStatusEndGCD(3, 0, true, StatusID.SurgingTempest));
    }
}
```

