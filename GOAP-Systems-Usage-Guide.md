## Overview

The Goal-Oriented Action Planning (GOAP) system provides intelligent, extensible AI behavior for your enemies. It works alongside your existing AI system, with GOAP as the primary system and legacy AI as fallback.

## Basic Integration

1. **Add GOAP module to core/mod.rs:**
```rust
pub mod goap;
pub use goap::*;
```

2. **Update main.rs systems:**
```rust
// GOAP AI Systems (primary)
goap::goap_ai_system,
ai::goap_sound_detection_system,
// Legacy AI Systems (fallback)
ai::legacy_enemy_ai_system,
ai::sound_detection_system,
```

3. **Spawn enemies with GOAP:**
```rust
commands.spawn((
    // ... existing components
    AIState::default(),      // Legacy AI
    GoapAgent::default(),    // GOAP AI
));
```

## Key Features

### 🎯 **Goal-Driven Behavior**
- Enemies automatically prioritize goals based on situation
- Dynamic replanning when conditions change
- Extensible goal system

### 🔧 **Modular Actions**
- Easy to add new behaviors
- Cost-based action selection
- Precondition/effect system ensures logical behavior

### 🧠 **Smart Planning**
- Backward chaining planner
- Handles complex multi-step plans
- Automatic fallback to simpler goals

## Current Behaviors

### Goals (Priority Order)
1. **Eliminate Threat** (10.0) - Attack visible agents
2. **Investigate Disturbance** (5.0) - Check out sounds/alerts
3. **Patrol Area** (1.0) - Default patrolling behavior

### Actions
- **Patrol** - Follow patrol points when calm
- **Attack** - Engage visible targets
- **Move to Target** - Chase targets out of range
- **Investigate** - Check disturbance locations
- **Reload** - Reload weapons when empty

## Adding New Behaviors

### 1. Add World States
```rust
pub enum WorldKey {
    // Add to existing enum
    HasGrenade,
    TargetGrouped,
    InCover,
}
```

### 2. Create New Actions
```rust
GoapAction {
    name: "throw_grenade",
    cost: 2.0,
    preconditions: hashmap![
        WorldKey::HasTarget => true,
        WorldKey::HasGrenade => true,
    ],
    effects: hashmap![
        WorldKey::HasTarget => false,
        WorldKey::HasGrenade => false,
    ],
    action_type: ActionType::ThrowGrenade,
}
```

### 3. Add Action Execution
```rust
ActionType::ThrowGrenade => {
    // Spawn grenade, play sound, etc.
    spawn_grenade(commands, enemy_transform.translation);
}
```

## Debug Features

### Toggle Debug Visualization
- **F4** - Toggle GOAP debug display
- Shows current goals and plan progress

### Runtime Tuning
- **+/-** - Adjust planning frequency
- All costs and priorities can be modified at runtime

## Performance Notes

- **Planning Frequency**: 2.0 seconds by default
- **Max Plan Depth**: 10 actions maximum
- **Fallback System**: Legacy AI runs for non-GOAP enemies
- **Memory Efficient**: Plans are stored as lightweight action queues

## Extension Examples

### Behavior Profiles
```rust
BehaviorProfile {
    aggression: 0.8,     // Aggressive enemy
    intelligence: 0.6,   // Moderately smart
    teamwork: 0.9,       // Team player
    fear_threshold: 0.2, // Fights until low health
}
```

### Squad Coordination
```rust
SquadMember {
    squad_id: 1,
    role: SquadRole::Leader,
}
```

## Best Practices

### ✅ Do:
- Keep actions atomic and focused
- Use meaningful cost values (1.0-5.0 range)
- Test with debug visualization enabled
- Add preconditions for safety

### ❌ Don't:
- Create circular dependencies in actions
- Use extremely high/low costs (breaks planning)
- Forget to handle action execution
- Make actions too complex

## Troubleshooting

### Enemies Not Planning
1. Check if `GoapAgent` component is attached
2. Verify world state is being updated
3. Enable debug mode (F4) to see planning status

### Poor Action Selection
1. Review action costs - lower is better
2. Check goal priorities match intended behavior
3. Verify preconditions are achievable

### Performance Issues
1. Increase planning interval
2. Reduce max plan depth
3. Simplify action preconditions

## Migration from Legacy AI

The system is designed for gradual migration:

1. **Phase 1**: Keep both systems running (current setup)
2. **Phase 2**: Add `use_goap: false` to specific enemies for testing
3. **Phase 3**: Remove legacy AI once GOAP covers all behaviors

Legacy AI automatically handles enemies without `GoapAgent` component.