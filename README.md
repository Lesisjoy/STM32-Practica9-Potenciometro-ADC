# Practica9_Potenciometro — Lectura de Potenciómetro con ADC

Proyecto STM32CubeIDE para STM32F0 Discovery. Lee la posición de un potenciómetro mediante ADC y reporta voltaje y ángulo por UART.

## Funcionamiento

1. Lee `lecturaADC` (0–4095) del canal ADC conectado al potenciómetro.
2. Calcula `voltaje` (0–3.3 V) y `angulo` (0–300°) equivalente.
3. Envía los valores por USART1.

## Hardware

| Componente | Pin |
|------------|-----|
| Potenciómetro (wiper) | Pin ADC (ver CubeMX) |

## Herramientas

- STM32CubeIDE
- HAL Library (STM32F0xx) — ADC, USART
- Microcontrolador: STM32F051 (Discovery board)
