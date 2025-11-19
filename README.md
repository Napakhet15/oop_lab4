# Creature Simulation (Python OOP)

## Learning Objectives

### Python / OOP
- Understand and implement **classes**
- Use **inheritance** to extend behaviors
- Override and extend methods (e.g., `attack()`)
- Practice writing simple test code in `main`

### Git / Version Control
- Create and switch branches
- Merge branches into `main`
- Resolve merge conflicts
- View commit history (`git log --graph --all`)


## Project Overview

This project implements a small creature battle simulation using Object-Oriented Programming.
The base class `Creature` defines shared attributes and behaviors, while derived classes extend special abilities:

* **FlyingCreature** — altitude + aerial attack
* **SwimmingCreature** — diving + underwater attack
* **FireCreature** — fire charging + fire attack damage

Each subclass overrides the `attack()` method to add unique flavor.

---

## Class Summary

### 1. Creature (Base Class)

**Attributes:**

* `name`
* `hp`
* `attack_power`

**Methods:**

* `attack(target)`
* `is_alive()`
* `__str__()`

### 2. FlyingCreature

**Extra attributes:**

* `altitude`

**Extra methods:**

* `fly_to(new_altitude)`
* Overridden `attack()` with aerial attack behavior

### 3. SwimmingCreature

**Extra attributes:**

* `depth`

**Extra methods:**

* `dive_to(new_depth)`
* Overridden `attack()` with underwater attack behavior

### 4. FireCreature

**Extra attributes:**

* `fire_power`
* `temperature`

**Extra methods:**

* `charge_fire(amount)`
* `heat(amount)`
* Overridden `attack()` uses `attack_power + fire_power`

---

## Project Structure

```
oop_creature_simulation/
│
├── creature_simulation.py   # Base class + subclasses
└── README.md                # This file
```

---

## How to Run the Program

1. Ensure you have Python installed (3.x)
2. Open your terminal inside the project directory
3. Run:

```bash
python creature_simulation.py
```

This will execute all built-in test cases found under the
`if __name__ == "__main__":` section.
