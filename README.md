# Interfacing Analog Output with Development Board and Servo Motor

## Aim

To interface a **servo motor** with a development board using **Tinkercad Circuits** and control the angular position of the servo motor using an analog input such as a **potentiometer**.

## Procedure

1. Open **Tinkercad Circuits** and create a new circuit.
2. Place an **Arduino Uno**, **servo motor**, and **potentiometer** in the workspace.
3. Connect the potentiometer's first terminal to **5V** of the Arduino.
4. Connect the potentiometer's second terminal to **GND**.
5. Connect the potentiometer's middle terminal to an **analog input pin**, such as **A0**.
6. Connect the servo motor's **VCC** pin to **5V**.
7. Connect the servo motor's **GND** pin to **GND**.
8. Connect the servo motor's **signal** pin to a suitable digital PWM pin of the Arduino.
9. Write the Arduino program to read the analog value from the potentiometer.
10. Map the potentiometer's analog value to a servo angle between **0° and 180°**.
11. Send the calculated angle to the servo motor.
12. Start the simulation in Tinkercad.
13. Rotate the potentiometer and observe the corresponding movement of the servo motor.
14. Verify that the servo position changes according to the analog input.

## Algorithm

1. **Start**
2. Initialize the servo motor and potentiometer pins.
3. Attach the servo motor to the selected digital pin.
4. Read the analog value from the potentiometer.
5. Convert the analog value into a servo angle between **0° and 180°**.
6. Send the calculated angle to the servo motor.
7. Rotate the servo motor to the corresponding position.
8. Repeat the process continuously.
9. **Stop**

## Result


<img width="1017" height="643" alt="image" src="https://github.com/user-attachments/assets/9a643561-a1c3-4dc7-a4a0-0135c6c9520c" />
<img width="1042" height="556" alt="image" src="https://github.com/user-attachments/assets/36ad2401-aafe-4ea7-a846-b64f80c11d4f" />

The **servo motor was successfully interfaced with the Arduino Uno** using Tinkercad Circuits. The analog value from the potentiometer was successfully read and mapped to an angle between **0° and 180°**. The servo motor rotated according to the potentiometer position, demonstrating successful analog input-based servo control.

