# 循环基本设定

在AutoAttack中，每个类包含两个大的方法组用于**`覆写`**，对应为游戏中GCD和能力技。

AutoAttack会优先满足GCD不空转的情况下尽可能多插能力技。其中最后一个能力技会在最极限的位置插入，也就是在不卡GCD的情况下尽可能贴近下一个GCD的释放时间。

如果当前没有返回GCD那么就会使用能力技。

## GCD

AutoAttack将GCD根据功能进行拆分，开发者需要将不同功能的GCD技能放入对应的技能函数中。并调整好优先级。注意，并不是只有GCD技能才能放在以下方法中，只不过能力技放入以下方法会卡GCD。

共将GCD分为以下几部分，表格顺序为优先级顺序。

| 方法             | 描述                                                         |
| ---------------- | ------------------------------------------------------------ |
| CountDownAction  | 开场倒计时中在某些特定的时间点需要释放的技能。               |
| EmergercyGCD     | 紧急使用的GCD，优先级最高。                                  |
| MoveGCD          | 会导致一定的位移的技能，仅有在用户手动输入移动命令的时候才会使用。 |
| HealAreaGCD      | 范围治疗GCD                                                  |
| HealSingleGCD    | 单体治疗GCD                                                  |
| DefenseAreaGCD   | 范围防御GCD                                                  |
| DefenseSingleGCD | 单体防御GCD                                                  |
| GeneralGCD       | 通常的GCD一般的攻击或辅助技能放在这里。                      |



## 能力技

用于在GCD中间穿插的能力技。其中`abilityRemain`描述的是在该GCD中还剩余能插入多少个能力技。

| 方法                 | 描述                                                         |
| -------------------- | ------------------------------------------------------------ |
| EmergercyAbility     | 紧急使用的能力技，可以知道下一个GCD会放什么技能用于赶紧补充，覆写时一定要记得调用`base.EmergercyAbility` |
| MoveAbility          | 位移能力技，仅有在用户手动输入移动命令的时候才会使用。       |
| HealAreaAbility      | 范围治疗能力技                                               |
| HealSingleAbility    | 单体治疗能力技                                               |
| DefenceAreaAbility   | 范围防御能力技                                               |
| DefenceSingleAbility | 单体防御能力技                                               |
| GeneralAbility       | 常规能力技，不需要攻击范围内有可攻击的对象即可使用           |
| AttackAbility        | 攻击能力技，需要攻击范围内有可攻击的对象即可使用             |

