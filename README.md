# ECE3810 · Microprocessor System Design

Lab reports and the final project for **ECE3810 Microprocessor System Design** at CUHK-Shenzhen (Fall 2025).
All work runs **bare-metal on an STM32F103 (ARM Cortex-M3)** development board. The labs go from library calls down to direct register programming, and I verified signals with an oscilloscope and a logic analyzer.

<p align="center">
  <img src="assets/demo.gif" width="320" alt="Two-player bouncing ball game running on the STM32 board"><br>
  <sub>Final project running on the board: countdown, then live gameplay controlled by on-board keys and a JOYPAD</sub>
</p>

## Final Project: Two-Player Bouncing Ball Game

A complete two-player Pong-style game on the STM32 board's TFT-LCD. It combines every peripheral covered in Labs 1–5.

| Gameplay | Extreme mode | USART baud-rate measurement |
|:---:|:---:|:---:|
| <img src="assets/gameplay.jpg" height="230"> | <img src="assets/extreme_mode.jpg" height="230"> | <img src="assets/usart_scope.jpg" height="230"> |

**Highlights**
- **Interrupt-driven architecture.** `main()` runs the high-level state machine (welcome → difficulty selection → USART sync → countdown → play → game over → reset). Hardware timers and external interrupts drive the time-critical game logic.
- **Two input devices, state-dependent controls.** Player A uses the on-board keys and Player B uses a JOYPAD. The same key does different things depending on the game state.
- **Reverse-engineered serial link.** The PC sends a random start direction (0–7) over USART at an unknown baud rate. I measured the bit period on an oscilloscope (≈920 µs) and configured USART1 at ≈10,870 baud.
- **Flicker-free rendering without a frame buffer.** Each tick erases the old ball, updates physics and collisions, then redraws, all directly on the LCD.
- **Extreme mode: visual masking and hidden obstacles.** A ball-colored square drawn on the top layer makes the ball vanish, and a hidden wall inside it still reflects the ball. Separating rendering order from collision logic adds difficulty at almost no compute cost.

📄 [Project report](final-project/report.pdf) · 🎬 [Demo video](final-project/demo.mp4)

## Labs

| Lab | Topic | What I built |
|---|---|---|
| [Lab 1](labs/Lab1_GPIO.pdf) | **GPIO** | LED and key control, first with the standard peripheral library and then with direct register access (`RCC`, `CRL`, `BSRR/BRR`). Signals verified on a logic analyzer; packaged as a reusable board library. |
| [Lab 2](labs/Lab2_USART.pdf) | **USART** | Clock-tree setup (8 MHz HSE → PLL → 72 MHz), USART1/USART2 at 9600 8N1, TXE-polled string transmission, and CLOCK/USART driver libraries. |
| [Lab 3](labs/Lab3_FSMC_LCD.pdf) | **FSMC + TFT-LCD** | Memory-mapped LCD driver: pixels, lines, rectangles, a seven-segment countdown, and text rendering. |
| [Lab 4](labs/Lab4_Interrupts.pdf) | **Interrupts** | EXTI on key inputs (falling and rising edges), NVIC priority grouping and nesting tests, and interrupt-driven USART reception shown on the LCD. |
| [Lab 5](labs/Lab5_Timers.pdf) | **Timers** | TIM3/TIM4 periodic interrupts, a 10 ms SysTick scheduler, PWM LED dimming, and JOYPAD reading driven by a timer. |

**Tools:** C · Keil µVision · STM32F10x standard peripheral library and register-level programming · oscilloscope and logic analyzer

> Source code is not included, following the course's academic-integrity policy. Each report contains the key design decisions and code excerpts.
