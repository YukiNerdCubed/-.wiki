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
      - 'level:10-20:1.3:damage'
      - 'level:21-35:2.2:damage'
      - 'level:36-55:3.1:damage'
      - 'level:56-90:4.3:damage'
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