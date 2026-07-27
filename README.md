[README.md](https://github.com/user-attachments/files/30396037/README.md)
# Michael's Music Box

This is an embedded music box project based on **Mbed** and the **ST NUCLEO-L432KC** development board.

## Platform And Board

- Development platform: Mbed / Mbed OS C++
- Target board: ST NUCLEO-L432KC
- Microcontroller family: STM32L432KC
- Main code file: `main.cpp`

## Hardware Used

- ST NUCLEO-L432KC board
- 1.3 inch 128x64 I2C OLED display
- Passive buzzer
- 3 push buttons
- 1 potentiometer
- 4 LEDs, optional
- Breadboard and jumper wires

## Main Functions

- Song selection menu on OLED
- Left/right buttons to select songs
- Middle button to play or pause
- Passive buzzer music output using PWM
- Real-time speed control using potentiometer
- OLED progress bar and current-note display
- Bad Apple mode with embedded black-and-white OLED animation

## How To Use

1. Open or create an Mbed project for `NUCLEO_L432KC`.
2. Replace the project `main.cpp` with the `main.cpp` in this repository.
3. Compile the project and generate a `.bin` file.
4. Connect the NUCLEO-L432KC board to the computer.
5. Drag only the `.bin` file to the `NODE_L432KC` drive.

## Notes

The `main.cpp` file is large because the Bad Apple animation frame data is embedded directly in the code. This makes the project easier to submit as one single source file.

If the board storage drive says there is not enough space, make sure you are dragging the compiled `.bin` file, not the whole build folder.

## Wiring

See the `wiring/` folder for the full connection table.
