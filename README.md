# MPMC-Skill Assessment II
## AIM
To Write an assembly language program in 8051 to generate a 5 ms delay using Timer 1 in Mode 1 and toggle an LED connected to Port 1.7 continuously.


## APPARATUS REQUIRED

* Personal Computer with KEIL Software

---
## ALGORITHM
Initialize Timer 1 in Mode 1

Set TMOD register to 10H (Timer 1, 16-bit mode).

Start an infinite loop

Load Timer 1:

Set TH1 = 0xEC (high byte of timer count for 5 ms delay)

Set TL1 = 0x78 (low byte of timer count)

Start Timer 1: SETB TR1

Wait for timer overflow:

Loop until TF1 (Timer 1 overflow flag) becomes 1

Stop Timer 1 and clear flag:

CLR TR1

CLR TF1

Toggle the LED on P1.7: CPL P1.7
Repeat loop to generate continuous LED toggling every 5 ms
## Program

```
ORG 0000H
MOV TMOD, #10H
HERE:
MOV TH1, #0ECH
MOV TL1, #78H
SETB TR1
WAIT:
JNB TF1, WAIT
CLR TR1
CLR TF1
CPL P1.7
SJMP HERE
END
```
---

## OUTPUT IMAGE FROM KEIL SOFTWARE
<img width="1466" height="810" alt="image" src="https://github.com/user-attachments/assets/e646666d-7641-4149-a72c-a73dd6b332d9" />
<img width="1145" height="448" alt="image" src="https://github.com/user-attachments/assets/62178003-a99b-41f9-be40-d9ed52f93486" />


---
## RESULT:
An assembly language program in 8051 to generate a 5 ms delay using Timer 1 in Mode 1 and toggle an LED connected to Port 1.7 continuously is written.
