# 详细设计

Str 力量 增加物理伤害

Int 智力 增加魔法伤害

Res 韧性 增加护甲和护甲穿透

Vig 活力 增加生命值

Armor 护甲 受韧性Res影响 减少收到的伤害   1点Res = 2点Armor

Armor Pentration 护甲穿透 受韧性Res影响，会让伤害忽略一定比例的护甲，并增加了致命一击的几率  1点Res = 2点ArmorPentration

Block Chance 格挡几率 受护甲Armor影响 会让收到的伤害减半  1点Armor = 1点BlockChance

Critical Hit Chance 致命一击 受护甲穿透Armor Pentration影响 几率使伤害和暴击加成加倍  1点ArmorPentration = 1点 Critical Hit Chance

Critical Hit Damage 重击伤害 受护甲穿透Armor Pentration影响 当出现致命一击时的额外伤害  1点ArmorPentration = 1点 Critical Hit Damage

Critical Hit Resistance 暴击抗性 受护甲Armor影响 降低敌人致命一击的几率  1点Armor = 1点Critical Hit Resistance

Health Regeneration 生命恢复 受活力Viger影响 提高每秒生命值恢复量  1点Vig = 5点Health Regeneration

Mana Regeneration 法力恢复 受影响智力Int 提高每秒法力值恢复量  1点Int = 5点Mana Regeneration

Max Health 最大生命值 受活力Vig影响 提高最大生命值  1点Vig = 150点Max Health

Max Manan 最大法力值 受智力Int影响 提高最大法力值   1点Int = 150点Max Manan