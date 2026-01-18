import tkinter as tk
import random

# Game settings
GRID_SIZE = 15
TILE_SIZE = 40
NUM_OBSTACLES = 25

# Window setup
root = tk.Tk()
root.title("Treasure Hunt Island Game")

canvas = tk.Canvas(root, width=GRID_SIZE*TILE_SIZE, height=GRID_SIZE*TILE_SIZE)
canvas.pack()

status_label = tk.Label(root, text="Find the treasure!", font=("Arial", 12))
status_label.pack()

# Player position
player_x = 1
player_y = 1

# Generate obstacles
obstacles = set()
while len(obstacles) < NUM_OBSTACLES:
    x = random.randint(1, GRID_SIZE-2)
    y = random.randint(1, GRID_SIZE-2)
    if (x, y) != (player_x, player_y):
        obstacles.add((x, y))

# Generate treasure position
while True:
    treasure_x = random.randint(1, GRID_SIZE-2)
    treasure_y = random.randint(1, GRID_SIZE-2)
    if (treasure_x, treasure_y) not in obstacles:
        break

# Draw map
def draw_map():
    canvas.delete("all")

    for i in range(GRID_SIZE):
        for j in range(GRID_SIZE):
            x1 = i * TILE_SIZE
            y1 = j * TILE_SIZE
            x2 = x1 + TILE_SIZE
            y2 = y1 + TILE_SIZE

            if i == 0 or j == 0 or i == GRID_SIZE-1 or j == GRID_SIZE-1:
                canvas.create_rectangle(x1, y1, x2, y2, fill="blue")  # Water
            else:
                canvas.create_rectangle(x1, y1, x2, y2, fill="khaki")  # Sand

    for (x, y) in obstacles:
        canvas.create_text(x*TILE_SIZE+20, y*TILE_SIZE+20, text="🌴", font=("Arial", 18))

    canvas.create_text(player_x*TILE_SIZE+20, player_y*TILE_SIZE+20, text="🙂", font=("Arial", 18))

    if player_x == treasure_x and player_y == treasure_y:
        canvas.create_text(treasure_x*TILE_SIZE+20, treasure_y*TILE_SIZE+20, text="💰", font=("Arial", 18))

# Hint system
def give_hint():
    hint = ""
    if player_y < treasure_y:
        hint += "South "
    elif player_y > treasure_y:
        hint += "North "

    if player_x < treasure_x:
        hint += "East"
    elif player_x > treasure_x:
        hint += "West"

    status_label.config(text="Hint: Treasure is " + hint)

# Movement logic
def move(dx, dy):
    global player_x, player_y

    new_x = player_x + dx
    new_y = player_y + dy

    if new_x == 0 or new_y == 0 or new_x == GRID_SIZE-1 or new_y == GRID_SIZE-1:
        status_label.config(text="You hit water! 🌊")
        return

    if (new_x, new_y) in obstacles:
        status_label.config(text="You hit a tree! 🌴")
        return

    player_x = new_x
    player_y = new_y

    if player_x == treasure_x and player_y == treasure_y:
        status_label.config(text="🎉 You found the treasure! 🎉")
    else:
        give_hint()

    draw_map()

# Key bindings
root.bind("<Up>", lambda e: move(0, -1))
root.bind("<Down>", lambda e: move(0, 1))
root.bind("<Left>", lambda e: move(-1, 0))
root.bind("<Right>", lambda e: move(1, 0))

draw_map()
root.mainloop()
