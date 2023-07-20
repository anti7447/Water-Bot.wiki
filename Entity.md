# Class Description

The `Entity` class allows you to move the character, it determines the main fields, by type of health, speed, etc.

**Attention:** on top of the Entity class, you need to write a controller that, referring to the class, will control the object.

# Fields

## IsGrounded `READ ONLY`

### Definition
Returns true if the entity is on ground, otherwise false

### Return
`Bool`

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

DamageForce, as the name suggests, is the force of impact. Returns the number by which the value of the opponent is lowered on impact

### Return
`Float`

## Speed

### Definition

Speed is the value of the horizontal movement speed of the entity

**Watning:** the value cannot be less than or equal to 0, and also cannot be greater than 50

### Return
`Float`

### Example

```cs
public class ExampleController : MonoBehaviour
{
    [SerializeField] private Entity _entity;

    /* ... */

    private void OnTriggerEnter2D(Collider2D collision) {
        if (collision.gameObject.tag == ("Water")) {
            // Attention: there is no "water" tag in the game!!!
            _entity.Speed -= 10;
        }
    }

    private void OnTriggerExit2D(Collider2D collision) {
        if (collision.gameObject.tag == ("Water")) {
            // Attention: there is no "Water" tag in the game!!!
            _entity.Speed += 10;
        }
    }
}
```