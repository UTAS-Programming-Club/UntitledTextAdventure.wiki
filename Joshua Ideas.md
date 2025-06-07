Ideas for armour assignment:

0.  Starting set

1.  Early game set

2.  Early-mid game set

3.  Random non set items, mixed early to mid game

4.  Joke set

5.  Mid-late game set

6.  End game set 1

7.  End game set 2

8.  Ultra rare unmentioned set

Idea for weapon assignment:  
Have 16(4 bits) items total instead of 2x9(18 items but 8 bits) with non double-handed items being assignable to either(or both?) hands.  

Near the beginning of the game, the player gets to choose between magic type 1 or 2.
Later on, the player gets an upgrade for the type they chose before.
Once they get type 3 they can go back and get the early game version of the other type which some enemies are weak too in order to make even a weaker magic weapon useful. Armour can impact weapon stats so unlikely to be that bad.

0.  Fist

1.  Initial sword

2.  Early game sword

3.  Mid game sword

4.  Mid-late game sword

5.  End game sword

6.  Early-mid double handed sword

7.  End game double handed sword

8.  Early magic type 1

9.  Early magic type 2

10. Early-mid game magic type 1

11. Early-mid game magic type 2

12. Mid game magic type 3

13. End game magic type 1

14. End game magic type 2

15. End game magic type 3

16. Ultra rare unmentioned sword

So rough ordering:

1.  Fist & initial sword \[Initial state: 0, 1\]

2.  Fist & initial sword & one of early game magic type 1/2 \[Gain 8/9: 0, 1, (8/9)\]

3.  Fist & early game sword & one of early game magic type 1/2 \[1 -\> 2: 0, 2, (8/9)\]

4.  Fist & early game sword & early-mid game double-handed sword & one of early game magic type 1/2 \[Gain 6: 0, 2, 6, (8/9)\]

5.  Fist & early game sword & early-mid game double-handed sword & one of early-mid game magic type 1/2 \[(8/9) -\> (10/11): 0, 2, 6, (10/11)\]

6.  Fist & mid game sword & early-mid game double-handed sword & one of early-mid game magic type 1/2 \[2 -\> 3: 0, 3, 6, (10/11)\]

7.  Fist & mid game sword & early-mid game double-handed sword & one of early-mid game magic type 1/2 & mid game magic type 3 \[Gain 12: 0, 3, 6, (10/11), 12\]

8.  Fist & mid game sword & early-mid game double-handed sword & one of early game magic type 2/1 & one of early-mid game magic type 1/2 & mid game magic type 3 \[Gain 9/8: 0, 3, 6, (9/8), (10/11), 12\]

9.  Fist & mid-late game sword & early-mid game double-handed sword & one of early game magic type 2/1 & one of early-mid game magic type 1/2 & mid game magic type 3 \[3 -\> 4: 0, 4, 6, (9/8), (10/11), 12\]

10. Fist & mid-late game sword & early-mid game double-handed sword & both of early-mid game magic type 1/2 & mid game magic type 3 \[(9/8) -\> (11/10), 0, 4, 6, 10, 11, 12\]

11. Fist & mid-late game sword & early-mid game double-handed sword & first of end game magic type 1/2/3, other two still at early-mid for 1/2 and mid for 3 \[(10/11/12) -\> (13/14/15): 0, 4, 6, 2x(10/11/12), 1x(13/14/15)\]

12. Fist & mid-late game sword & end game double-handed sword & first of end game magic type 1/2/3, other two still at early-mid for 1/2 and mid for 3 \[6 -\> 7: 0, 4, 7, 2x(10/11/12), 1x(13/14/15)\]

13. Fist & mid-late game sword & end game double-handed sword & first two of end game magic type 1/2/3, last still at early-mid for 1/2 and mid for 3 \[(10/11/12) -\> (13/14/15): 0, 4, 7, 1x(10/11/12), 2x(13/14/15)\]

14. Fist & end game sword & end game double-handed sword & first two of end game magic type 1/2/3, last still at early-mid for 1/2 and mid for 3 \[4 -\> 5: 0, 5, 7, 1x(10/11/12), 2x(13/14/15)\]

15. Fist & end game sword & end double handed sword & all three of end game magic type 1/2/3 \[(10/11/12) -\> (13/14/15): 0, 5, 7, 13, 14, 15\]

8, 10, 13: fire  
9, 11, 14: ice  
12, 15: electricity  
8/9: 1/2x against wrong type, 1x against neutral, 2x against right type  
10/11: 1x against wrong type, 2x against neutral, 4x against right type  
12: 3/2x against wrong type, 3x against neutral, 6x against right type  
13+: 2x against wrong type, 4x against neutral, 8x against right type
