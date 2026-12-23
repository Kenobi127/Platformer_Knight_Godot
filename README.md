# Platformer Knight

A small 2D platformer prototype made in Godot. The player controls a knight that can
run, double jump and crouch.

<img src="assets/icon/icon.png" width="100" alt="The knight">

## How it works

- **Movement:** running and jumping use gravity, friction and a maximum speed.
- **Crouching:** the knight gets a smaller collision shape, and can't stand up while
  there is something above.
- **Animations:** an animation tree chooses the animation for each movement.
- **Background:** the clouds and mountains move at different speeds to give depth.

## Controls

| Action | Keyboard | Controller (Xbox) |
|--------|----------|-------------------|
| Move | `A` / `D` or arrow keys | Left stick |
| Jump / double jump | `Space`, `W` or up arrow | `A` |
| Crouch | `S` or down arrow | `B` |

## Running

1. Download [Godot 4.2](https://godotengine.org/download/archive/) and clone this
   repository.
2. In Godot, click **Import** and choose the `project.godot` file.
3. Press `F5` to play.
