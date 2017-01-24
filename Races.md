Elv:
Elv:
  config:
    tag: '[Elv]'
    healthbonus:
      '<5': 8
      '5-10': 12
      '11-15': 16
      '16-20': 20
      '21-25': 24
      '26-30': 28
      '31-35': 32
      '36-40': 36
      '41-45': 40
      '46-50': 44
      '>50': 50
    guislot: -1
    armor: leather,gold,chain,iron,diamond
  traits:
    FallResistanceTrait:
      operation: '-'
      value: 2
    SprintTrait:
      duration: 10
      value: 3
      cooldown: 60
    ArrowDamageIncreaseTrait:
      operation: '*'
      value: 2.5
    ExplosiveArrowTrait:
      radius: 5
      damage: 5
      explode: true
    MultishotArrowTrait:
      amount: 3
      useArrow: false

Orc:
Orc:
  config:
    tag: '[Orc]'
    healthbonus:
      '<5': 20
      '6-10': 26
      '11-15': 32
      '16-20': 38
      '21-25': 44
      '26-30': 50
      '31-35': 56
      '36-40': 62
      '41-45': 68
      '46-50': 74
      '>50': 85
    guislot: -1
    armor: iron,diamond,chain,gold,leather
  traits:
    DamageReduceTrait:
      operation: '*'
      value: 0.7
    BerserkerRageTrait:
      operation: '*'
      value: 1.5
      cooldown: 1
    RegenerationTrait:
      operation: +
      value: 0.9