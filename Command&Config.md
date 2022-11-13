# 命令与配置文件

为满足连击的更多自定义需求，本插件允许通过一定程度的命令行或者配置文件来自定义某些循环的特征。

## 命令

命令即为在泛型类当中的泛型参数，此类为枚举，枚举的是所有的命令名称。用户可以通过完整的拼对命令名称来更换当前的命令状态。注意在同一个时刻，只能由一个被激活的命令。

与之相对应的有两个属性

| 属性               | 描述                                               |
| ------------------ | -------------------------------------------------- |
| LastCommand        | 上一个输入执行的命令。                             |
| LastCommandElapsed | 距离上一次输入命令过去多久了。                     |
| CommandDescription | 命令描述，必须要写，不写的话不会在窗口中显示提示。 |

案例代码

``` c#
using System.Collections.Generic;
using XIVAutoAttack.Actions;
using XIVAutoAttack.Combos.Basic;
using static XIVAutoAttack.Combos.Tank.WARCombos.WARCombo_Qiushui;

namespace XIVAutoAttack.Combos.Tank.WARCombos;

internal class WARCombo_Qiushui :WARCombo_Base<CommandType>
{
    public enum CommandType : byte
    {
        None,
        FirstCondition,
        SecondCondition,
    }

    protected override SortedList<CommandType, string> CommandDescription => new SortedList<CommandType, string>()
    {
        {CommandType.FirstCondition, "打算干事情1" },
        {CommandType.SecondCondition, "打算干事情2" }
    };

    private protected override bool GeneralGCD(out IAction act)
    {
        switch (LastCommand)
        {
            default:
            case CommandType.None:
                //没有行为
                break;

            case CommandType.FirstCondition:
                //第一种行为
                break;
                
            case CommandType.SecondCondition:
                //第二种行为
                break;
        }
		act = null;
        return false;
    }
}

```

## 配置文件

为了适配各种不同喜好或者不同情况的循环，本插件支持设定各种不一样的配置文件，需要覆写`CreateConfiguration`方法在其中添加自己需要的配置信息。

### 添加配置信息

添加配置信息有几个常用的参数：

| 参数  | 描述                                                         |
| ----- | ------------------------------------------------------------ |
| name  | 参数的名称，推荐全英文，这个为宏的关键名称，也为记录保存用的查找名称。 |
| des   | description 描述。用于描述该配置的具体意思与作用，尽量用中文。 |
| value | 为各自配置的默认值。                                         |

添加配置信息共有以下几个方法：

| 方法     | 描述                 |
| -------- | -------------------- |
| SetBool  | 设定布尔配置文件     |
| SetCombo | 设定下拉菜单配置文件 |
| SetFloat | 设定小数配置文件     |
| SetText  | 设定文本配置文件     |

### 获取配置信息

在每个类中，均有一个叫Config的属性，其包含几个和上述添加方法相对应的获得方法。一般用在`UpdateInfo`方法中更新静态属性，也可以直接用在其他方法中。

``` c#
using System.Collections.Generic;
using XIVAutoAttack.Actions;
using XIVAutoAttack.Combos.Basic;
using XIVAutoAttack.Configuration;
using static XIVAutoAttack.Combos.Tank.WARCombos.WARCombo_Qiushui;

namespace XIVAutoAttack.Combos.Tank.WARCombos;

internal class WARCombo_Qiushui :WARCombo_Base<CommandType>
{
    public enum CommandType : byte
    {
        None,
    }

    private protected override ActionConfiguration CreateConfiguration()
    {
        return base.CreateConfiguration()
            .SetBool("bool", true, "布尔")
            .SetCombo("combo", 0, "下拉菜单", "一号", "二号")
            .SetFloat("float", 0.5f, "小数")
            .SetText("text", "默认", "文本");
    }

    private protected override void UpdateInfo()
    {
        var @bool = Config.GetBoolByName("bool");
        var combo = Config.GetComboByName("combo");
        var @float = Config.GetFloatByName("float");
        var text = Config.GetTextByName("text");
    }
}

```

该配置文件用于调整循环的行为。