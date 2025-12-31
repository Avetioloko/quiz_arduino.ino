#include <Wire.h>
#include <LiquidCrystal_I2C.h>

#define BUTTON_PIN 2

LiquidCrystal_I2C lcd(0x27,16,2);

struct Question{
  const char* text;
  const char* options[4]; // A,B,V,G
  char correct;
};

// 5 voprosov dlya 4 klassa
Question questions[5]={
  {"7+5=?", {"A-12","B-10","V-13","G-11"}, 'A'},
  {"9-4=?", {"A-6","B-5","V-4","G-7"}, 'B'},
  {"3*3=?", {"A-6","B-7","V-9","G-8"}, 'V'},
  {"8/2=?", {"A-2","B-4","V-6","G-3"}, 'B'},
  {"5+6=?", {"A-10","B-11","V-12","G-9"}, 'B'}
};

int score=0;

// Schetaem nazhatiya odnoi knopki
char getAnswer(Question q){
  int count=0;
  unsigned long startTime=millis();

  lcd.setCursor(0,1);
  lcd.print("                "); // ochistit ryad
  lcd.setCursor(0,1);
  lcd.print(q.options[0]);
  lcd.print(" ");
  lcd.print(q.options[1]);
  lcd.print(" ");
  lcd.print(q.options[2]);
  lcd.print(" ");
  lcd.print(q.options[3]);

  while(millis()-startTime<10000){ // 10 sec
    if(digitalRead(BUTTON_PIN)==LOW){
      count++;
      while(digitalRead(BUTTON_PIN)==LOW);
      delay(200); // debounce
    }
  }

  if(count==1) return 'A';
  else if(count==2) return 'B';
  else if(count==3) return 'V';
  else if(count>=4) return 'G';
  else return 'A'; // po umolchaniyu
}

void setup(){
  pinMode(BUTTON_PIN,INPUT_PULLUP);
  lcd.init();
  lcd.backlight();

  lcd.clear();
  lcd.setCursor(0,0);
  lcd.print("VICTORINA");
  lcd.setCursor(0,1);
  lcd.print("by AVET");
  delay(2000);

  lcd.clear();
  lcd.setCursor(0,0);
  lcd.print("Press to Start");
  while(digitalRead(BUTTON_PIN)==HIGH){}
  delay(200);
  lcd.clear();
}

void loop(){
  for(int i=0;i<5;i++){
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print(questions[i].text);

    char ans=getAnswer(questions[i]);
    if(ans==questions[i].correct) score++;
    delay(500);
  }

  lcd.clear();
  if(score==5){
    lcd.setCursor(0,0);
    lcd.print("YOU WIN!");
  } else{
    lcd.setCursor(0,0);
    lcd.print("Score:");
    lcd.print(score);
    lcd.print("/5");
  }

  while(1);
}
