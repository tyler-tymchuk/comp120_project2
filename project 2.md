# comp120_project2
COMP 120 Project 2 – Arduino Simon Says Memory Game. 

partnered with Atilla and Saular

Our arduino Simon says memory game built with the arduino uno has players observing flashing lights then inputting the order that the lights flashed in correct order with the sequence of lights getting longer and longer each time. This is done using two LED's a randomly ordered on/off sequence and two button to repeat the sequence. A piezo speaker provides audio feedback for round success, failure, start, and end of the game. 



How to play

1 Begin withe piezo intro tune

2 Watch lights closely as they are only on for 250 miliseconds

3 Once lights are done repeat the buttons with corresponding lights before the game times out

4 Once the sequence has been successfully entered success sound will play 

5 Sequence will play again with an additional light

6 The game will continue doing this until you get the sequence wrong

7 When sequence is input incorrectly loss sound will play

8 Press either button to play again



Components

Arduino Uno 

breadboard

2 LEDs with 220 Ω resistors

2 push buttons with 1 kΩ pull-up resistors

1 piezo buzzer

About 15 umper wires



Circuit images
<img width="2160" height="2880" alt="IMG_1829" src="https://github.com/user-attachments/assets/5e16b91c-69f3-435e-97b7-479b7a8bea39" />
<img width="2160" height="2880" alt="IMG_1828" src="https://github.com/user-attachments/assets/5c1b1d1d-34b0-4692-b786-6f1c38d0a20b" />
<img width="2880" height="2160" alt="IMG_1830" src="https://github.com/user-attachments/assets/a4018195-e745-47ec-9699-078bb7ad4405" />



tinkercad circuit
<img width="1295" height="702" alt="image" src="https://github.com/user-attachments/assets/18f6265b-9b87-4f84-8836-f2c16f353f72" />


omponent

Arduino Pin

Left LED

11

Right LED

12

Left button

7

Right button

6

Piezo speaker

10



How to Run
Build the circuit using the pin table above.
Open comp120_project2.ino in the Arduino IDE and upload it to the Arduino Uno.
Open the Serial Monitor at 9600 baud to see the game output.

In Tinkercad, paste the code into the Text code editor and click Start Simulation.

Sample Serial Monitor Output
Level 2:
LED sequence: LR
You pressed: LR
Correct! Move to Level 3!

Level 3:
LED sequence: LRR
You pressed: LRL
Wrong! Game Over!

Code Design
Functions: The code is split into small functions that each do one job, such as showSequence(), checkPlayer(), waitForPress() and a separate function for each sound.
Array: The pattern is stored in the sequence array (1 = left, 0 = right). Each level adds one random step to the end.
Constants: Pins and timings are named constants, like LIGHT_ON_TIME and RESPONSE_TIME_LIMIT.
No global variables: The only globals are constants. Functions share data through parameters and return values.
static: sequence and level are static inside loop(), so they keep their values between levels.

code:
const int led1 = 11;

const int led2 = 12;

const int button1 = 7;

const int button2 = 6;

const int buzzer = 10;

const int RANDOM_SEED_PIN = A0;


const int LEFT = 1;

const int RIGHT = 0;


const int NO_PRESS = -1;

const int MAX_SEQUENCE_LENGTH = 50;

const unsigned long LIGHT_ON_TIME = 250;

const unsigned long GAP_BETWEEN_LIGHTS = 250;

const unsigned long RESPONSE_TIME_LIMIT = 3000;

const unsigned long DEBOUNCE_TIME = 50;

const unsigned long PAUSE_BETWEEN_LEVELS = 1000;



const int SEQUENCE_BEEP_FREQ = 1000;

const int BUTTON_BEEP_FREQ = 3000;

const int ERROR_FREQ = 250;

const int ERROR_DURATION = 1000;



int ledPinFor(int side) {

  if (side == LEFT) {
  
    return led1;
  }
  
  
  return led2;
}




char letterFor(int side) {

  if (side == LEFT) {
  
    return 'L';
  }
  
  
  return 'R';
}




void playIntroTune() {

  tone(buzzer, 500, 500);
  
  delay(550);
  
  tone(buzzer, 500, 500);
  
  delay(550);
  
  tone(buzzer, 1000, 250);
  
  delay(300);
  
  tone(buzzer, 2000, 250);
  
  delay(300);
}




void playSuccessSound() {

  tone(buzzer, 2000, 100);
  
  delay(150);
  
  tone(buzzer, 3000, 150);
  
  delay(200);
}




void playErrorSound() {

  tone(buzzer, ERROR_FREQ, ERROR_DURATION);
  
  delay(ERROR_DURATION);
}




void playGameOverTune() {

  tone(buzzer, 2000, 250);
  
  delay(300);
  
  tone(buzzer, 1000, 250);
  
  delay(300);
  
  tone(buzzer, 500, 250);
  
  delay(300);
  
  tone(buzzer, 250, 600);
  
  delay(650);
}




void flashLed(int side) {

  int ledPin = ledPinFor(side);
  
  digitalWrite(ledPin, HIGH);
  
  tone(buzzer, SEQUENCE_BEEP_FREQ, LIGHT_ON_TIME);
  
  delay(LIGHT_ON_TIME);
  
  digitalWrite(ledPin, LOW);
  
  delay(GAP_BETWEEN_LIGHTS);
}




void showSequence(const int sequence[], int length) {

  Serial.print("LED sequence: ");
  
  for (int i = 0; i < length; i++) {
  
    Serial.print(letterFor(sequence[i]));
    
    flashLed(sequence[i]);
  }
  
  
  Serial.print("\n");
}




bool isPressed(int buttonPin) {

  return digitalRead(buttonPin) == LOW;
}




void handlePress(int side, int buttonPin) {

  int ledPin = ledPinFor(side);
  
  digitalWrite(ledPin, HIGH);
  
  tone(buzzer, BUTTON_BEEP_FREQ);



  while (isPressed(buttonPin)) {
  
  }



  noTone(buzzer);
  
  digitalWrite(ledPin, LOW);
  
  delay(DEBOUNCE_TIME);
}




int waitForPress(unsigned long timeLimit) {

  unsigned long startTime = millis();



  while (millis() - startTime < timeLimit) {
  
    if (isPressed(button1)) {
    
      handlePress(LEFT, button1);
      
      return LEFT;
    }
    
    
    if (isPressed(button2)) {
    
      handlePress(RIGHT, button2);
      
      return RIGHT;
    }
    
  }
  
  
  return NO_PRESS;
}




bool checkPlayer(const int sequence[], int length) {

  Serial.print("You pressed: ");



  for (int pressIndex = 0; pressIndex < length; pressIndex++) {
  
    int pressed = waitForPress(RESPONSE_TIME_LIMIT);



    if (pressed == NO_PRESS) {
    
      Serial.print("\nToo slow! Game Over!\n");
      
      return false;
    }
    



    Serial.print(letterFor(pressed));



    if (pressed != sequence[pressIndex]) {
    
      Serial.print("\nWrong! Game Over!\n");
      
      playErrorSound();
      
      return false;
    }
    
  }
  



  Serial.print("\n");
  
  return true;
}




void setup() {

  Serial.begin(9600);
  
  pinMode(led1, OUTPUT);
  
  pinMode(led2, OUTPUT);
  
  pinMode(buzzer, OUTPUT);
  
  pinMode(button1, INPUT);
  
  pinMode(button2, INPUT);
  
  randomSeed(analogRead(RANDOM_SEED_PIN));
}




void loop() {

  static int sequence[MAX_SEQUENCE_LENGTH];
  
  static int level = 0;



  if (level == 0) {
  
    Serial.print("Game starting...\n\n");
    
    playIntroTune();
    
    delay(PAUSE_BETWEEN_LEVELS);
  }
  



  sequence[level] = random(2);
  
  level++;



  Serial.print("Level ");
  
  Serial.print(level);
  
  Serial.print(":\n");



  showSequence(sequence, level);



  bool loss = !checkPlayer(sequence, level);



  if (!loss && level < MAX_SEQUENCE_LENGTH) {
  
    Serial.print("Correct! Move to Level ");
    
    Serial.print(level + 1);
    
    Serial.print("!\n\n");
    
    playSuccessSound();
    
    delay(PAUSE_BETWEEN_LEVELS);
    
    return;
  }
  



  playGameOverTune();
  
  Serial.print("Press any button to play again.\n\n");
  
  while (waitForPress(RESPONSE_TIME_LIMIT) == NO_PRESS) {
  
  }
  
  level = 0;
}





