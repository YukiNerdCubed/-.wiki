

## アーチャー

### スキルトリー(Skilltree)
* １．ダメージ増加
* 最大レベル：１５
* 必要なスキルポイント(Skillpoint)：N+1 (N = 今のスキルレベル)
* 効果：( (N * 2) + ( (N / ( 2 / N ) ) * 1.3) ) + 2 倍のダメージを弓で与えられるようになる。
* レベル１の場合、4.65倍
* 2の場合、8.6倍
* 3の場合、13.85倍
* 15の場合、178.25倍


archer:
  config:
    tag: '&f[&2Archer&f] '
    healthbonus:
      '<5': 2
      '5-10': 4
      '11-15': 6
      '16-20': 8
      '21-25': 10
      '26-30': 12
      '31-35': 14
      '36-40': 16
      '41-45': 18
      '46-50': 20
      '>50': 23
    guislot: -1
  traits:
    ArrowDamageIncreaseTrait:
      operation: '*'
      value: 3
      modifiers:
      - 'eval:( (%SKILLLEVEL% * 2) + ( (%SKILLLEVEL% / ( 2 / %SKILLLEVEL% ) ) * 1.3) )2:0:value'
      displayName: 'ダメージ増加'
      permanentTrait: false
      skillTreeSlot: 0
      skillTreeMaterial: ARROW
      skillTreeDamage: 0
      skillTreeMaxLevel: 15
      skillLevelsPre:
      - 'level:1#points:1'
      - 'level:2#points:2'
      - 'level:3#points:3'
      - 'level:4#points:4'
      - 'level:5#points:5'
      - 'level:6#points:6'
      - 'level:7#points:7'
      - 'level:8#points:8'
      - 'level:9#points:9'
      - 'level:10#points:10'
      - 'level:11#points:11'
      - 'level:12#points:12'
      - 'level:13#points:13'
      - 'level:14#points:14'
      - 'level:15#points:15'
      
    PoisonArrowTrait:
      duration: 10
      totalDamage: 10
      cooldown: 5
    FireArrowTrait:
      duration: 10
      totalDamage: 10
      cooldown: 5
    TeleportArrowTrait:
      cooldown: 15
    ExplosiveArrowTrait:
      radius: 9
      damage: 7
      explode: true
      modifiers:
      - 'level:10-20:1.3:damage'
      - 'level:21-35:2.2:damage'
      - 'level:36-55:3.1:damage'
      - 'level:56-90:4.3:damage'
    LongArrowTrait:
      speed: 1.2
    MightyArrowTrait:
      damage: 8
      modifiers:
      - 'level:10-20:1.5:damage'
      - 'level:21-35:2.6:damage'
      - 'level:36-55:3.7:damage'
      - 'level:56-90:5.1:damage'


warrior:
  config:
    tag: '&f[&1Warr&bior&f] '
    healthbonus:
      '<5': 5
    guislot: -1
  traits:
    SwordDamageIncreaseTrait:
      operation: '*'
      value: 2.2
      modifiers:
      - 'level:10-20:1.5:damage'
      - 'level:21-35:2.5:damage'
      - 'level:36-55:3.5:damage'
      - 'level:56-90:4.6:damage'
    AxeDamageIncreaseTrait:
      operation: '*'
      value: 2.2
      modifiers:
      - 'level:10-20:1.5:damage'
      - 'level:21-35:2.5:damage'
      - 'level:36-55:3.5:damage'
      - 'level:56-90:4.6:damage'
    DamageIncreaseTrait:
      operation: '*'
      value: 1.5
      modifiers:
      - 'level:10-20:1.5:damage'
      - 'level:21-35:2.5:damage'
      - 'level:36-55:3.5:damage'
      - 'level:56-90:4.6:damage'

