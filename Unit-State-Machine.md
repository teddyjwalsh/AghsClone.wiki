## Unit State Machine

Possible states:

Animation States
- Idle/Walking
  - EC: IsStunned -> Stunned
  - EC: AttackTime > 0 -> AttackPoint
  - EC: CastTime > 0 -> Casting
  - EC: IsChanneling -> Channeling
- AttackPoint
  - EC: CurrentCommand != Attack -> Idle
  - EC: AttackTime > AttackPoint -> AttackBackswing
- AttackBackswing
  - EC: !(AttackTime > AttackPointTime && AttackTime < AttackPointTime + AttackBackswingTime) -> Idle
  - EC: CurrentCommand.AttackTarget != AttackedTarget -> Idle
- Casting
  - EC: CurrentCommand != Ability -> Idle
  - EC: CastTime > CastPoint -> CastBackswing
- CastBackswing
  - EC: !(CastTime > CastPointTime && CastTime < CastPointTime + CastBackswingTime) -> Idle
  - EC: CastAbility != CurrentCommand.Ability -> Idle
- Channeling
- Stunned

Movement States
- Default
  - EC: IsStunned -> Stunned
  - EC: IsRooted -> Rooted
  - EC: IsTethered -> Tethered
- Stunned
  - EC: StunEnded, IsRooted -> Rooted
  - EC: StunEnded, IsTethered -> Tethered
  - EC: StunEnded -> Default
- Rooted
  - EC: IsStunned -> Stunned
  - EC: RootEnded, IsTethered -> Tethered
  - EC: RootEnded -> Default
- Tethered (Dream Coil, Leash, prevents certain movement abilities)
  - EC: IsStunned -> Stunned
  - EC: IsRooted -> Rooted
  - EC: TetherEnded -> Default
(- Slowed?)

Ability States (includes items)
- Default
- Silenced
- Muted
- Broken
(- Tethered?)
(- Rooted?)
- Stunned

Attack States
- Default
- Disarmed
- Stunned

Command States
- No Command
- Ability
- Move
- Attack
