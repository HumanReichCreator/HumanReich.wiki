看到了重要的才记一下，以后写了就记
# 变量
## 鹰鸽派系统
### sgs_hawk_infl
- 鹰派影响力
- 初始于 SE：SGS_init_hawk_dove_value
### sgs_dove_infl
- 鸽派影响力
- 初始于 SE：SGS_init_hawk_dove_value
## global.manpower_escape_from_SGS
- 记录从SGS逃出的人员数量，会加给其他国家
- 定义于：sgs.3031
## 装备问题-黑市商人的相关变量
### sgs_current_black_marketer/sgs_find_black_marketer
-  黑市商人类别
- 数值对应：0:无；1：河童；2：妖精；3：人类
### sgs_black_marketer_origin_repo_xxx(装备名)
- 黑市商人的武器基本保有总量
### sgs_black_marketer_repo_xxx(装备名)
- 黑市商人的武器保有总量
# country Flag
## SGS_civil_war_start
- 标记内战开始
- event：sgs.6
## sgs_peaceful_transit_flag
- 标记和平过渡
- event：sgs.9
## 装备问题解决方案相关flag
- SGS_force_demand_equip和SGS_black_market_equip和SGS_on_own_way_equip
- event： sgs.3035
## SGS_find_marketer_successfully/SGS_find_marketer_failed_but_fariy
- 成功找到黑市商人
- event： sgs.3037


# scripted effect
## SGS_init_hawk_dove_value
- 初始化鹰派和鸽派的数值
- event：sgs.6
- event：sgs.9


# 备忘
## 人员逃跑事件发生之后给其他国家搞一个人力补充的效果，特别是红魔馆
- 相关事件：sgs.3031
## 先军体制国策里鹰鸽派的内容填充 **done**
- 相关事件：sgs.3030
