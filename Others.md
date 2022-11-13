# 其他判定方法

本篇内容中所描述的方法均为不推荐的判定方法。只有在别的判断方法均无法完成判断的时候才建议使用该方法判断。

## 上一个技能

可以通过判断上一个完成使用判定的技能来判断技能情况。

其中` isAdjust`为是否需要判断技能的调整ID是否相同，一般情况下不需要判断，除非出现技能的上下位替换，这种情况下，优先放入下位技能。

`actions`为一个列表，只要其中任何一个action为上一个技能，则返回为true。

| 方法              | 描述                             |
| ----------------- | -------------------------------- |
| IsLastSpell       | 判断上一个魔法是否为指定魔法     |
| IsLastAbility     | 判断上一个能力技是否为指定能力技 |
| IsLastWeaponSkill | 判断上一个战技是否为指定战技     |
| IsLastAction      | 判断上一个技能是否为指定技能     |

还提供以下属性，但尽量不要用。

| 属性                | 描述                                                      |
| ------------------- | --------------------------------------------------------- |
| TimeSinceLastAction | 距离上一次成功释放技能所经过的时间                        |
| RecordActions       | 从最近到最远，成功释放的技能们。第0个为刚刚成功释放的技能 |

## 自定义字段

大多数情况下不建议使用自定义字段，因为自定义字段很难在复杂多变的日常战斗中灵活变化。除非实在没有办法，否则尽可能不要使用自定义字段。

有一种情况是不算不推荐的方法，就是配置文件为非静态，如果需要将配置文件的信息输入到静态方法中，就可以通过自定义字段，在`UpdateInfo`方法中更新配置。

`UpdateInfo`方法为每帧最先进行计算的方法，在这里是专门用来更新自定义的字段，请把所有的有关字段更新的内容放在该方法中。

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

    private protected override void UpdateInfo()
    {
        //需要更新字段的信息，请写在这里。
    }
}
```

