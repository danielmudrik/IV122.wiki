Náhody/nenáhody, pravdepodobnosť.

Výstup CV9.java:
                       //10000 iterácií Monty Hall problému
Wins by staying: 3281, 32.81%
Wins by switching: 6719, 67.19%
Wins by random choice: 5020, 50.2%
                       //podozrivo rovnaký počet všetkých čísel, málokedy ide to isté číslo po sebe
random1.txt
1: 833, [23, 152, 156, 167, 166, 169]
2: 834, [149, 21, 173, 186, 145, 160]
3: 833, [164, 164, 17, 136, 171, 181]
4: 833, [178, 157, 156, 15, 175, 152]
5: 833, [160, 175, 173, 165, 17, 143]
6: 833, [159, 165, 158, 164, 159, 28]
                       //kocka zaťažená na číslo 5, na úkor čisla 2 (2 je na opačnej strane ako 5)
random2.txt
1: 855, [149, 56, 131, 141, 233, 145]
2: 428, [63, 39, 72, 73, 115, 66]
3: 829, [149, 67, 144, 133, 201, 135]
4: 845, [156, 85, 127, 163, 182, 132]
5: 1244, [216, 109, 222, 200, 309, 188]
6: 798, [123, 72, 133, 135, 204, 131]
                       //asi náhodné, ale lepší test môže odhaliť nenáhodnosť (existuje veľmi veľa testov)
random3.txt
1: 819, [136, 161, 130, 135, 123, 134]
2: 836, [144, 138, 149, 141, 134, 130]
3: 850, [146, 144, 141, 140, 123, 156]
4: 823, [135, 128, 139, 135, 146, 140]
5: 821, [134, 143, 133, 124, 146, 141]
6: 850, [124, 122, 158, 149, 149, 148]
                       //párne číslo vždy nasleduje nepárne, a naopak
random4.txt
1: 852, [0, 291, 0, 271, 0, 290]
2: 827, [276, 0, 265, 0, 286, 0]
3: 828, [0, 265, 0, 301, 0, 262]
4: 850, [279, 0, 290, 0, 281, 0]
5: 819, [0, 271, 0, 277, 0, 271]
6: 823, [297, 0, 274, 0, 252, 0]
                       //páry 1-6, 2-5, 3-4, 4-1, 5-3, 6-2 -> 1 6 2 5 3 4, zrejme sa často opakuje táto postupnosť
random5.txt
1: 807, [35, 41, 36, 40, 102, 553]
2: 836, [108, 102, 93, 118, 299, 116]
3: 812, [28, 43, 36, 551, 102, 52]
4: 843, [560, 49, 45, 43, 106, 40]
5: 842, [44, 44, 551, 49, 115, 39]
6: 859, [33, 557, 51, 41, 118, 59]
                       //5 a 6 sa vyskytujú menej často, a taktiež páry 1-1,3-5,4-4,5-3,5-5,6-2
                       //možno sa opakuje postupnosť 5-2-1-4
random6.txt
1: 849, [94, 142, 142, 188, 141, 142]
2: 850, [189, 142, 141, 141, 142, 95]
3: 849, [142, 141, 189, 141, 95, 141]
4: 846, [141, 141, 141, 94, 188, 141]
5: 803, [142, 189, 94, 141, 95, 142]
6: 802, [141, 96, 142, 141, 141, 141]
                       //opäť vyzerá náhodne
random7.txt
1: 838, [143, 142, 137, 138, 138, 140]
2: 842, [136, 148, 135, 142, 141, 140]
3: 823, [139, 135, 140, 138, 136, 135]
4: 834, [137, 140, 136, 142, 140, 139]
5: 832, [142, 141, 139, 135, 140, 135]
6: 830, [141, 135, 136, 139, 138, 141]

                       //distribúcia pre kocku kA má strednú hodnotu v 4.3
                       //pri náhodnom výbere v každom hode je stredná hodnota 3.5, čo je rovnaké ako férová kocka
                       //pri náhodnom výbere na všetky hody kolíše distribúcia, stredné hodnoty 2.7 a 4.3
-- 10 trials --
Weighted die #1: [4.215, 4.376, 4.311, 4.331, 4.255, 4.347, 4.363, 4.29, 4.271, 4.332], avg: 4.3091
Random die per throw: [3.577, 3.455, 3.473, 3.476, 3.562, 3.473, 3.527, 3.515, 3.534, 3.441], avg: 3.5033000000000003
Random die per trial: [4.336, 2.752, 2.688, 2.791, 4.334, 2.686, 4.315, 2.618, 2.635, 4.262], avg: 3.3417000000000003
                       //bayesova veta, a simulácie (simulovalo sa až kým nepadlo na 300 normálnych kockách X-krát 6)
--10 dice, 5 sixes in a row--
Real die: 
Simulated chance: 0.11474469305794607 %
Calculated chance: 0.11560693641618491 %

--100 dice, 3 sixes in a row--
Real die: 
Simulated chance: 30.581039755351682 %
Calculated chance: 31.428571428571423 %

--1000 dice, 5 sixes in a row--
Real die: 
Simulated chance: 11.881188118811881 %
Calculated chance: 11.384615384615381 %