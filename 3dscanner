# Unit 2: Building a 3D Scanner


## Overview
For Unit 2, I built a simple 2D scanner. (not 3d scanner because my group had a late start). It uses a stepper motor and an IR distance sensor. The motor sweeps the sensor across the object, and the sensor measures how far away things are at each spot. The Python program on my laptop turns the points into a data plot, which shows a 3D dot picture of the object's shape.


## How the scanner works


### Distance sensor
We used a Sharp IR distance sensor. It sends out infrared light and measures how far away something is. It only works well from about 10 to 80 cm, so the Python code throws out any readings outside that range. The sensor's signal wire goes to pin A1 on the Arduino. To make the readings more accurate, the Arduino takes 5 readings at each spot and averages them.


### Stepper motor
The motor is controlled by an A4988 driver board, because the Arduino can't power a motor by itself. The Arduino uses two pins: STEP (pin 2) moves the motor one step, and DIR (pin 3) picks the direction. 200 steps is one full turn. During a scan, the motor sweeps the sensor 120 degrees, from -60 to +60, then goes back to where it started.


### Arduino code
The Arduino waits until the Python program sends it the letter "S." Then it starts the scan. At each step, it reads the distance and sends a line to the laptop with the angle and the distance. When the sweep is done, it sends "DONE" and turns the motor back.


### Python code
The Python program opens a window with five buttons:
- **X AXIS / Y AXIS:** picks which direction you're scanning
- **SCAN:** tells the Arduino to start
- **SAVE:** saves all the points to a file (scanner_data.csv)
- **CLEAR:** erases the scans


First you do an X scan. Then you turn the scanner 90 degrees and do a Y scan. Each reading becomes a dot using the angle and the distance (plus 5 cm for the arm the sensor sits on). The X scan shows up in blue and the Y scan in orange, so you can see two outlines of the object.


## What was difficult
The hardest part was getting the code to work, it failed multiple times and we didn't know how to fix it. We used claude and ChatGPT to help and eventually we fixed it. I also got stuck on building the actual motors, since it smoked and burned a lot. 


## Final build
<img width="3024" height="4032" alt="IMG_9103" src="https://github.com/user-attachments/assets/fe86d604-f97f-43c2-ad7d-18610da6ef39" />


<details>
<summary>Arduino code (written by AI)</summary>


```cpp
#include <math.h>


const int STEP_PIN = 2;
const int DIR_PIN = 3;
const int SENSOR_PIN = A1;
const int STEPS_PER_REV = 200;
const int SCAN_DEGREES = 120;


const int SCAN_STEPS =
  round(STEPS_PER_REV * SCAN_DEGREES / 360.0);


const int STEP_DELAY = 5;
const int SAMPLES = 5;


void stepMotor(bool direction) {
  digitalWrite(DIR_PIN, direction ? HIGH : LOW);
  digitalWrite(STEP_PIN, HIGH);
  delay(STEP_DELAY);
  digitalWrite(STEP_PIN, LOW);
  delay(STEP_DELAY);
}


float readDistance() {
  long total = 0;


  for (int i = 0; i < SAMPLES; i++) {
    total += analogRead(SENSOR_PIN);
    delay(5);
  }


  float raw = total / (float)SAMPLES;
  float voltage = raw * (5.0 / 1023.0);


  if (voltage <= 0) return -1;


  return 29.988 * pow(voltage, -1.173);
}


void setup() {
  pinMode(STEP_PIN, OUTPUT);
  pinMode(DIR_PIN, OUTPUT);
  Serial.begin(115200);
  Serial.println("READY");
}


void loop() {
  if (Serial.available()) {
    char command = Serial.read();


    if (command == 'S') {
      Serial.println("START");


      for (int i = 0; i <= SCAN_STEPS; i++) {
        float angle = -60.0 +
          (120.0 * i / SCAN_STEPS);


        float distance = readDistance();


        Serial.print("DATA,");
        Serial.print(angle, 2);
        Serial.print(",");
        Serial.println(distance, 2);


        if (i < SCAN_STEPS) {
          stepMotor(true);
        }
      }


      for (int i = 0; i < SCAN_STEPS; i++) {
        stepMotor(false);
      }


      Serial.println("DONE");
    }
  }
}
```
</details>


<details>
<summary>Python code (written by AI)</summary>


```python
import serial
import time
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.widgets import Button


PORT = "/dev/cu.usbmodem1101"
BAUD = 115200




SENSOR_ARM_CM = 5.0  
MIN_DISTANCE = 10
MAX_DISTANCE = 80




print("Connecting to Arduino...")


arduino = serial.Serial(PORT, BAUD, timeout=3)
time.sleep(2)


print("Arduino connected!")


x_scan = []
y_scan = []


selected_axis = "X"




plt.ion()


fig = plt.figure(figsize=(12, 9))


ax = fig.add_axes(
    [0.08, 0.23, 0.84, 0.70],
    projection="3d"
)


fig.suptitle("3D OBJECT SCANNER", fontsize=18)


status = fig.text(
    0.5, 0.16,
    "Select an axis to begin scanning.",
    ha="center",
    fontsize=11
)


def update_graph():


    ax.clear()


    if len(x_scan) > 0:


        points = np.array(x_scan)


        ax.scatter(
            points[:, 0],
            points[:, 1],
            points[:, 2],
            color="dodgerblue",
            s=13,
            label="X Scan"
        )


        ax.plot(
            points[:, 0],
            points[:, 1],
            points[:, 2],
            color="dodgerblue",
            alpha=0.6
        )


    if len(y_scan) > 0:


        points = np.array(y_scan)


        ax.scatter(
            points[:, 0],
            points[:, 1],
            points[:, 2],
            color="orange",
            s=13,
            label="Y Scan"
        )


        ax.plot(
            points[:, 0],
            points[:, 1],
            points[:, 2],
            color="orange",
            alpha=0.6
        )


    ax.set_title("Measured Object Cross-Sections")


    ax.set_xlabel("X (cm)")
    ax.set_ylabel("Y (cm)")
    ax.set_zlabel("Z (cm)")


    ax.legend()


    ax.set_box_aspect((1, 1, 1))


    plt.draw()
    plt.pause(0.01)




def select_x(event):


    global selected_axis


    selected_axis = "X"


    status.set_text(
        "X SCAN selected. Position motor and press SCAN."
    )


    fig.canvas.draw_idle()




def select_y(event):


    global selected_axis


    selected_axis = "Y"


    status.set_text(
        "Y SCAN selected. Rotate motor 90 degrees and press SCAN."
    )


    fig.canvas.draw_idle()






def scan(event):


    global x_scan, y_scan


    status.set_text("Scanning...")


    fig.canvas.draw_idle()


    arduino.reset_input_buffer()
    arduino.write(b'S')


    measurements = []


    while True:


        line = arduino.readline().decode(
            "utf-8", errors="ignore"
        ).strip()


        if line == "DONE":
            break


        if not line.startswith("DATA,"):
            continue


        try:


            _, angle, distance = line.split(",")


            angle = float(angle)
            distance = float(distance)


            if not MIN_DISTANCE <= distance <= MAX_DISTANCE:
                continue


            radius = SENSOR_ARM_CM + distance


            theta = np.radians(angle)




            if selected_axis == "X":


                x = radius * np.sin(theta)
                y = 0
                z = radius * np.cos(theta)


            else:


                x = 0
                y = radius * np.sin(theta)
                z = radius * np.cos(theta)


            measurements.append(
                (x, y, z)
            )


        except ValueError:
            continue




    if selected_axis == "X":


        x_scan = measurements


    else:


        y_scan = measurements


    update_graph()


    status.set_text(
        f"{selected_axis} scan complete! "
        f"{len(measurements)} measurements collected."
    )


    fig.canvas.draw_idle()


    print(
        selected_axis,
        "scan complete:",
        len(measurements),
        "points"
    )






def clear_data(event):


    x_scan.clear()
    y_scan.clear()


    update_graph()


    status.set_text("All scan data cleared.")


    fig.canvas.draw_idle()






def save_data(event):


    rows = []


    for point in x_scan:
        rows.append(("X", *point))


    for point in y_scan:
        rows.append(("Y", *point))


    if not rows:
        status.set_text("No measurements to save!")
        fig.canvas.draw_idle()
        return


    with open("scanner_data.csv", "w") as file:


        file.write("Axis,X,Y,Z\n")


        for row in rows:
            file.write(
                f"{row[0]},{row[1]},{row[2]},{row[3]}\n"
            )


    status.set_text("Saved scanner_data.csv")


    fig.canvas.draw_idle()


    print("Measurements saved!")






ax_x = fig.add_axes([0.08, 0.06, 0.16, 0.07])
ax_y = fig.add_axes([0.27, 0.06, 0.16, 0.07])
ax_scan = fig.add_axes([0.46, 0.06, 0.16, 0.07])
ax_save = fig.add_axes([0.65, 0.06, 0.13, 0.07])
ax_clear = fig.add_axes([0.81, 0.06, 0.13, 0.07])


btn_x = Button(ax_x, "X AXIS")
btn_y = Button(ax_y, "Y AXIS")
btn_scan = Button(ax_scan, "SCAN")
btn_save = Button(ax_save, "SAVE")
btn_clear = Button(ax_clear, "CLEAR")


btn_x.on_clicked(select_x)
btn_y.on_clicked(select_y)
btn_scan.on_clicked(scan)
btn_save.on_clicked(save_data)
btn_clear.on_clicked(clear_data)




update_graph()


print("3D Scanner ready!")


plt.show(block=True)
```
</details>


Additional photos: 

<img width="3024" height="4032" alt="IMG_8851" src="https://github.com/user-attachments/assets/a0a75fff-23df-4665-a84c-c64527c8d867" />

<img width="3024" height="4032" alt="IMG_8855" src="https://github.com/user-attachments/assets/26425fd5-e074-4a13-9266-4a1744a25c61" />

<img width="3024" height="4032" alt="IMG_8907" src="https://github.com/user-attachments/assets/c1b401ca-315e-43b3-8870-3fbe7810acf4" />

<img width="3024" height="4032" alt="IMG_8908" src="https://github.com/user-attachments/assets/55610d45-b373-4315-9a00-b9b8454b1124" />

<img width="3024" height="4032" alt="IMG_9102" src="https://github.com/user-attachments/assets/c01a5a1e-f21f-488f-965e-2256b56dd32b" />


## Resources + AI use
- [Pololu A4988 driver page](https://www.pololu.com/product/1182)
- [Adafruit IR distance sensor (product 164)](https://www.adafruit.com/products/164)
- AI: Claude (made by Anthropic)


I used AI just for the wiring and the code. AI wrote this version of the code.


## Groupwork discussion
Olivia and I were partners. I used ChatGPT to help me when I got stuck trying to build the motor and the breadboard. Olivia used some AI to help her write the code. 


## Classroom community
No one outside my group helped me, and I didn't help anyone outside my group.
