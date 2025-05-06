
![ezgif-53f8e998d8166](https://github.com/user-attachments/assets/b7b8a7ce-67c6-4481-bbc1-bebad982f42b)


The lights and colors of Move's pads are controlled via midi messages on either the Live or User port.

Sending these midi notes on Channel 1 will light the appropriate pads:

``` 
"g#5 a5 a#5 b5 c6 c#6 d6 d#6"   # Row 1
"c5 c#5 d5 d#5 e5 f5 f#5 g5"    # Row 2
"e4 f4 f#4 g4 g#4 a4 a#4 b4"    # Row 3
"g#3 a3 a#3 b3 c4 c#4 d4 d#4"   # Row 4
```

> TODO: Colors and brightness are controlled by velocity, we need to make a map of what velocities correspond to what values.

Here is an example script addressing the pads:

```
#!/bin/bash

# MIDI device name
DEVICE="Ableton Move Live Port"

# MIDI channel
CHANNEL=1

# Define the 7x4 grid of notes (row-major order, with an added 8th column)
GRID_NOTES=(
    "g#5 a5 a#5 b5 c6 c#6 d6 d#6"   # Row 1
    "c5 c#5 d5 d#5 e5 f5 f#5 g5"    # Row 2
    "e4 f4 f#4 g4 g#4 a4 a#4 b4"    # Row 3
    "g#3 a3 a#3 b3 c4 c#4 d4 d#4"   # Row 4
)

# Function to send multiple MIDI Note On messages
send_notes_on() {
    local notes=("$@")
    for note in "${notes[@]}"; do
        sendmidi dev "$DEVICE" ch "$CHANNEL" note-on "$note" 127
    done
}

# Function to send multiple MIDI Note Off messages
send_notes_off() {
    local notes=("$@")
    for note in "${notes[@]}"; do
        sendmidi dev "$DEVICE" ch "$CHANNEL" note-off "$note" 0
    done
}

# Function to clear the grid
clear_grid() {
    for row in "${GRID_NOTES[@]}"; do
        for note in $row; do
            send_notes_off "$note"
        done
    done
}

# Function to get the notes for a frame of the scrolling text
get_frame_notes() {
    local frame=("$@")
    local notes=()
    for coord in "${frame[@]}"; do
        row=$(echo "$coord" | cut -d',' -f1)
        col=$(echo "$coord" | cut -d',' -f2)
        note=$(echo "${GRID_NOTES[$((row - 1))]}" | awk "{print \$${col}}")
        notes+=("$note")
    done
    echo "${notes[@]}"
}

# Define the frames for the word "MOVE"
FRAMES=(
    "1,1 2,1 3,1 2,2 3,3 2,4 3,4 1,5 2,5 3,5 1,6 3,6 1,7 2,7 3,7 1,8 2,7 3,6 1,2 2,2 3,2 1,3 2,3 3,3 1,4"
    "1,2 2,2 3,2 2,3 3,4 2,5 3,5 1,6 2,6 3,6 1,7 3,7 1,8 2,8 3,8 1,3 2,3 3,3 1,4 2,4 3,4 1,5"
    "1,3 2,3 3,3 2,4 3,5 2,6 3,6 1,7 2,7 3,7 1,8 3,8 1,9 2,9 3,9 1,4 2,4 3,4 1,5 2,5 3,5 1,6"
    "1,4 2,4 3,4 2,5 3,6 2,7 3,7 1,8 2,8 3,8 1,9 3,9 1,10 2,10 3,10 1,5 2,5 3,5 1,6 2,6 3,6 1,7"
)

# Main script logic
clear_grid
echo "Scrolling 'MOVE'"

for frame in "${FRAMES[@]}"; do
    # Get the notes for the current frame
    frame_notes=$(get_frame_notes $frame)

    # Turn on the notes for the current frame
    send_notes_on $frame_notes

    # Wait before moving to the next frame
    sleep 0.5

    # Turn off the notes for the current frame
    send_notes_off $frame_notes
done

clear_grid
echo "Done!"
```


Here is a list of all elements and their corresponding Notes or CC values for addressing. Notes and knobs use velocity to set color, UI elements use it for brightness. 

```
Notes: 
Sequencer 16 - 31
Grid 68-99 (Bottom left to top right)
Sequencer steps: 16-31
Track selectors 40-43

CCs:
UI items below sequencer steps: 16-31
Shift 49
Menu 50
Capture 52
Down 54
Up 55
Undo 56
Loop 58
Copy 60
Left 62
Right 63
Knob Indicators 71-78
Play 85
Rec 86
Mute 88
Record (audio) 118
Delete 119```