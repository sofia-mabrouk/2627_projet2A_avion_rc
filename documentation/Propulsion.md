# Propulsion and Power supply

Cette section est dédiée l'alimentation de l'avion ainsi qu'à la commande et au contrôle du système de propulsion de l'avion.

## Description

La propulsion se fera à l'aide d'un moteur brushless commandée par le microcontrôleur.

<!-- ou FPGA si cela abouti -->

## Matériel

Voici la liste du matériel utilisé :

- Moteur Brushless (BLDC) : A2820/6
- ESC : Bormatec ESC
- Batterie 2-6 LiPo

## Alimentation

L'alimentation de l'ESC avec la batterie à environ 15V. L'ESC pourra fournir une alimentation 5V via sa broche de PWM.

BLDC  
├── ESC <── Batterie (15V)  
└── PWM ──> 5V

## Contrôle et PWM

Pour pouvoir commander le BLDC on utilisera une PWM à une fréquence de 50Hz.

On mesure expérimentalement :

<!-- à vérifier pour le duty max avec le tachymètre-->

| Duty Cycle | Temps (ms) | Temps (%) | Courant consommé (A) | Tour/minute
| :---| :---: | :---: | :---: | :---: |
Min | 1,1438 | 5,719 | 0,185 | à déterminer
Max | 1.9 | 9,5 | ~2,5 | à déterminer

