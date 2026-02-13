
# BUILT MY FIRST IOT PROTOTYPE: MOTION DETECTION ALARM!

Your Motion Detection Alarm prototype uses an HC-SR501 PIR sensor connected to an Arduino UNO to trigger an LED and buzzer upon detecting movement, providing real-time alerts via digital I/O. This setup leverages passive infrared detection for reliable embedded IoT security, aligning with your skills in Arduino prototyping and Tinker cad simulation.

----
## WORKING PRINCIPLE:

The HC-SR501 PIR sensor employs a pyroelectric element (typically RE200B) behind a Fresnel lens that divides its field of view (up to 110° cone, 3-7m range) into detection zones. When a warm object like a human move across zones, it causes rapid infrared (IR) radiation shifts; one sensing slot detects more IR than the other, generating a differential voltage that the onboard BISS0001 IC amplifies and compares to output a HIGH signal (3.3V) on the OUT pin. The Arduino continuously polls this pin in its loop; on HIGH, it activates the LED and buzzer briefly (1s pulse to prevent constant noise), logs the event via Serial, and tracks state changes with a flag to announce motion start/end only once per event—resetting on LOW after a short loop delay.

Key timings include a 30-60s initialization (avoid motion), adjustable sensitivity (potentiometer: 3-7m), delay (3-300s for output hold), and jumper modes: L (single trigger, ignores motion during delay) or H (repeating, retriggers on continued motion). A 2.5s blocking time follows each LOW transition, ignoring inputs.

----
### CIRCUIT DIAGRAM:

Connect the HC-SR501 as follows to Arduino UNO: VCC to 5V, GND to GND, OUT to digital pin 4; LED (with 220Ω resistor) from pin 10 to GND; buzzer from pin 9 to GND (use active buzzer for direct drive). 
In Tinker cad or Fritzing, place PIR facing the detection area, ensuring breadboard rails share common GND/5V; add resistors to protect LED/buzzer from overcurrent.
This matches standard wiring: PIR draws low quiescent current (~50μA), powered safely by Arduino's 5V rail (4.5-20V tolerance).

<img width="774" height="551" alt="image" src="https://github.com/user-attachments/assets/3cbfbf58-51da-4204-99c2-cbb994a4a053" />

----
#### ARDUINO CODE:

Here's your provided code, corrected for pin signs (assuming LED pin 10, buzzer pin 9):

- int pirPin = 4;
- int ledPin = 10;
- int buzzerPin = 9;
- int pirState = LOW;

- void setup() {
  - pinMode(pirPin, INPUT);
  - pinMode(ledPin, OUTPUT);
  - pinMode(buzzerPin, OUTPUT);
  - Serial.begin(9600);
- }

- void loop() {
  - int motion = digitalRead(pirPin);
  - if (motion == HIGH) {
    - digitalWrite(ledPin, HIGH);
    - digitalWrite(buzzerPin, HIGH);
    - delay(1000);
    - digitalWrite(buzzerPin, LOW);
    - if (pirState == LOW) {
      - Serial.println("Motion detected!");
      - pirState = HIGH;
    - }
  - } else {
    - digitalWrite(ledPin, LOW);
    - digitalWrite(buzzerPin, LOW);
    - if (pirState == HIGH) {
      - Serial.println("Motion ended!");
      - pirState = LOW;
    - }
  - }
  - delay(100);
- } 

----
#### EXPLANATION:

- Setup() configures pins and Serial at 9600 baud. 
- Loop() reads pirPin continuously; HIGH triggers LED steady-on and 1s buzzer pulse (via delay(1000)), printing "Motion detected!" once via pirState flag to avoid spam.
- LOW turns off outputs, prints "Motion ended!" once, with 100ms loop delay for responsiveness without overload. 
- Flag prevents duplicate logs during sustained motion.
- Upload via Arduino IDE; monitor Serial for logs. 
- Enhance with tone(buzzerPin, 1000) for beeps.

----
#### REAL-WORLD APPLICATIONS:

- Home Security: Mount at doors/windows to trigger sirens, lights, or WiFi notifications (add ESP8266); integrates with cameras for evidence capture.
- Automatic Doors/Lighting: Energy-efficient activation in hallways/garages; pairs with relays for motors or HVAC occupancy sensing.
- Wildlife Cameras: Remote trail monitoring; timestamps motion for battery-powered setups in forests.
- Industrial Intrusion: Factories/warehouses detect unauthorized access, linking to central alarms or robots.
- Smart Home IoT: Expand with your DHT11 experience for temp-aware alerts (e.g., ignore heat sources) or ML edge detection.



