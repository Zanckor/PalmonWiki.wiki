# Guard

The Guard task is a non-premium task available by default to Steel, Rock, and Fighting-type Pokémon. This task uses a Shield as its item.

### How Guard Works

1. **Eligible Pokémon Types**: Steel, Rock, Fighting.
2. **Required Item**: Shield.

### Task Mechanism

- **Patrol Area**:
  - The Pokémon will patrol within a 20-block radius from where it was summoned or throughout the entire working area if defined.
- **Guarding and Attacking**:
  - The Pokémon will attack hostile entities within its patrol area.
  - Attacks are performed using one of the Pokémon's four available moves. The move used is chosen randomly.
  - Each attack will consume one PP from the selected move.
- **Damage Calculation**:
  - The damage inflicted depends on the move used and the Pokémon’s level:
    - At level 100, the damage is equivalent to the original power of the move.
  - If attacking a Pokémon, the damage is reduced by the target's defense stats.
  - If attacking a hostile entity (non-Pokémon), the damage is slightly reduced compared to Pokémon due to differences in stats.
- **Item Collection**:
  - Once an enemy is defeated, any items dropped will be collected and stored in the Pokémon's inventory.

### Summary

- **Task Type**: Non-premium.
- **Eligible Types**: Steel, Rock, Fighting.
- **Required Item**: Shield.
- **Behavior**: Patrolling a specified area, attacking hostile entities using one of its moves, and collecting items dropped by defeated enemies. Damage dealt depends on the Pokémon’s level and move used, with adjustments for the target’s defense.

For more detailed information on other tasks and their mechanisms, refer to the [Tasks](https://github.com/Zanckor/PalmonWiki/wiki) section.

https://github.com/user-attachments/assets/e20cc2c3-6b79-4cd2-a8e1-d4ed0b4e3847

