# Class Description
The `Entity` class allows you to move the character, it determines the main fields, by type of health, speed, etc.

**Attention:** on top of the Entity class, you need to write a controller that, referring to the class, will control the object.

# Fields

## IsGrounded `READ ONLY`

### Definition
Returns true if the entity is on ground, otherwise false

### Example
```cs
[SerializeField] private Entity _entity;

/* ... */

if (_entity.IsGrounded)
    _entity.JumpEntity();
```
What is [`JumpEntity()`](#fields)

## DamageForce `READ ONLY`

### Definition