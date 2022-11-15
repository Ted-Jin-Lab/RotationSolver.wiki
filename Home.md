# AutoAttack 四次开发教学

AutoAttack重视的是PVE普通本的循环体验，请不要加入副本轴线，或者技能的释放过于精确。

本插件对于下一个技能的判断推荐通过以下方式判定：

- 技能的冷却状态
- 自身的Buff状态
- 敌人的Buff状态
- 职业量谱上的信息

本插件不是很推荐的判定方法有：

- 上一个成功释放的技能
- 自定义字段

本插件已经内置的判定有：

- 等级判定
- 怪的聚集程度判定
- MP需求判定
- 部分怪和自身的Buff判定
- 冷却时间判定
- Combo判定

## 创建Combo类

首先你需要`Fork`本仓库，再选择一个`职业`创建自己的`CustomCombo`类。在`XIVAutoAttack.Combos`文件夹或命名空间下可以找到各职业的Combo文件夹。

![Combo目录](Home.assets/image-20221113202221729.png)

找到合适的职业后，在对应文件夹下创建一个类，命名为`XXXCombo_你的名字`，并继承于对应类`XXXCombo_Base`然后实现该抽象类。

``` c#
using System;
using XIVAutoAttack.Actions;
using XIVAutoAttack.Combos.Basic;
using static XIVAutoAttack.Combos.Tank.WARCombos.WARCombo_Qiushui;

namespace XIVAutoAttack.Combos.Tank.WARCombos;

internal class WARCombo_Qiushui :WARCombo_Base<CommandType>
{
    public enum CommandType : byte
    {
        None,
    }

    public override string Author => throw new NotImplementedException();

    private protected override bool AttackAbility(byte abilityRemain, out IAction act)
    {
        throw new NotImplementedException();
    }

    private protected override bool GeneralGCD(out IAction act)
    {
        throw new NotImplementedException();
    }
}
```

其中泛型为自定义命令，暂时可掠过，Author为作者名，`GeneralGCD`为GCD期间所需要释放的技能，`AttackAbility`为攻击用的能力技。

## 写出最简单的循环

在这个继承的类中，包含了所有的该职业能够使用的技能，并且这些技能都有最基本的判定，如是否满足等级需求、是否有必要的Buff、Dot类技能是否需要续、是否需要某些特殊的资源、技能的冷却时间、有连击的技能是否有连击等。所以一旦返回为能够使用，那么这个技能起码能够打出去。

``` c#
using XIVAutoAttack.Actions;
using XIVAutoAttack.Combos.Basic;
using static XIVAutoAttack.Combos.Tank.WARCombos.WARCombo_Qiushui;

namespace XIVAutoAttack.Combos.Tank.WARCombos;

internal class WARCombo_Qiushui :WARCombo_Base<CommandType>
{
    public enum CommandType : byte
    {
        None,
    }

    public override string Author => "秋水Demo";

    private protected override bool AttackAbility(byte abilityRemain, out IAction act)
    {
        //动乱 
        if (Upheaval.ShouldUse(out act)) return true;

        return false;
    }

    private protected override bool GeneralGCD(out IAction act)
    {
        //暴风碎
        if (StormsEye.ShouldUse(out act)) return true;

        //暴风斩
        if (StormsPath.ShouldUse(out act)) return true;

        //凶残裂
        if (Maim.ShouldUse(out act)) return true;

        //重劈
        if (HeavySwing.ShouldUse(out act)) return true;

        return false;
    }
}
```



该代码能打出不会掉`战场风暴`的情况下，尽可能多的打出`连击暴风斩`，且动乱不会断。 

ShouldUse即为技能基本判断，所有技能在使用前都必须测一下ShouldUse，详见？。

一般情况下，写在前面的技能优先级更高。大多数情况下`AOE`应该放在`单体`的前面（记`AOE `> `单体`），在同为AOE或单体情况下`大招` >`DOT` > `Combo后` > `Combo前`。不过具体的设计则是根据职业的循环逻辑的，上述仅为一般情况。

## 效果展示

（此处缺一张GIF和总结）
