---
created: 2026-10-02T14:48
updated: 2026-11-27T14:30
---


## Opdracht 1


| Frequentie | Periodetijd | Minimale Spanningsniveu | Maximale Spanningsniveau | Vpp  |
| ---------- | ----------- | ----------------------- | ------------------------ | ---- |
| 200 Hz     | 5 ms        | 50.8 V                  | 400mV                    | 50.4 | 

<div style="page-break-after: always;"></div>

## Opdracht 2

> [!question]  Vraag 1:
>  Er is een piek bij 200 Hz maar er is ook ruis bij het benaderen van 0 Hz
![[Tekening 1 Werkcollege SigDat]]
![[Tekening 2 Practicum SigDat]]

> [!question] Vraag 2:
> Rectangle

> [!question] Vraag 3
> ![[Tekening 4 Practicum SigDat]]
> ![[Tekening 3 Werkcollege SigDat]]

<div style="page-break-after: always;"></div>

## Opdracht 3

> [!question] Vraag 1
> 
| Draaggolf | Bronsignaal | Vpp  |
| --------- | ----------- | ---- |
| 2.4hz     | 150         | 50.8 | 

> [!question] Vraag 2
> AM

![[Tekening 5 Practicum SigDat]]

> [!question] Vraag 3
> Blackman

<div style="page-break-after: always;"></div>

## Opdracht 4


> [!question] Vraag 1
> | Maximale Frequentie | Minimale Frequentie | Minimale spanningsniveau | Maximale Spanningsniceau | Vpp  |
> | ------------------- | ------------------- | ------------------------ | ------------------------ | ---- |
> | 2.4kHz              | 400                 | -20                      | 20.4                     | 40.4 |

> [!question] Vraag 2
> FM

> [!question] Vraag 2
> ![[Tekening 6 Practicum SigDat]]

> [!question] Vraag 3
> Rectangle

<div style="page-break-after: always;"></div>

## Opdracht 5

![[Pasted image 20261127134426.png]]

> [!question] Vraag 1 Plot een sinus met een frequentie van 4 Hz en een amplitude van 0,5 (1 piek-piek)
>  | Waarde van $a$ | Waarde van $f$ | Expressie          |
>  | -------------- | -------------- | ------------------ |
>  | 0.5            | 4              | $0.5 \sin(8\pi x)$ |

> [!question] Vraag 2: Herhaling
>  $\sum\limits_{n=1}^{c}\sin(x)$
>  Wanneer c = 4
>  Dan is dit hetzelfde als $\sin(x) + \sin(x) + \sin(x) + \sin(x)$ 

> [!question] Vraag 3: Signaalvorm
> Als de variabele c op 3 staat, welke expressie wordt er dan geplot en wat is het resultaat?
> 
> Voor c = 3 volgt
> $\frac{1}{2 \cdot 1 - 1} \sin((2 \cdot 1 - 1)x) +  \frac{1}{2 \cdot 2 - 1} \sin((2 \cdot 2 - 1)x) + \frac{1}{2 \cdot 3 - 1} \sin((2 \cdot 3 - 1)x) = \sin(x) + \frac{1}{3}\sin(3x) + \frac{1}{5}\sin(5x)$
> 
> Schets van de uitkomst:
> ![[Schets Vraag 3]]

> [!question] Vraag 4: Zaagtand
> Schrijf nu zelf een expressie om een zaagtand te plotten met een variabel aantal optellingen van
> sinussen
> $\sum\limits_{n=1}^{c} \frac{1}{n} \sin(nx)$
![[Pasted image 20261127141451.png]]