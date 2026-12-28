# You Are the Processor

A game to learn low-level programming on the STM32, for beginners. You are the processor. At first you do every small job yourself: switch on a lamp, look at a button, send each letter. Then other parts of the chip take these jobs away from you, one by one, and you see why each part exists.

There are six HTML files: the game, and five “chain” pages, one for each big chapter. They work offline, with nothing to install.

![Interrupt lesson: the button is pressed, and the signal goes through EXTI and the NVIC to the processor](screenshots/run.png)

## Play

Download a file and open it in your browser. It is best on a computer.

| File | What it is |
|---|---|
| `index.html` | The game, with all the chapters |
| `gpio-chain.html` | GPIO: from the button to the LED |
| `uart-chain.html` | UART: from a letter in memory to the PC screen |
| `interrupt-chain.html` | Interrupts: from the finger to the LED |
| `dma-chain.html` | DMA: 8 letters go into memory without the processor |
| `app-design-chain.html` | App Design: a traffic light, from the table to the lights |

## How a lesson works

1. **The idea:** one sentence, then a short explanation in simple words.
2. **The picture:** you go step by step and see which part of the chip works. When there is code, the line that runs is marked.
3. **Your turn:** short exercises. Choose bits, complete code, or build a timeline.
4. **Exam:** the definition to learn, and exam questions.

Every exercise has a hint and a solution.

## Screenshots

**The lessons are divided by chapter, and the chip grows with you:**

![Start page: the chip with its missing parts, and the lessons with their page numbers](screenshots/courses.png)

**Interrupts on a timeline:** who runs, who waits, and how many cycles it takes.

![Exercise 5: PUSH, ISR, POP and tail chaining on a timeline in cycles](screenshots/timeline.png)

## The Interrupt Chain

`interrupt-chain.html` is for you if you know the words (flag, pending, NVIC, handler, callback) but not how they link together. An interrupt is one chain of 14 numbered links, from the finger to the LED. The board and the code use the same numbers.

![The board with the 14 links, the code beside it, and the timeline: HAL clears the flag](screenshots/interrupt-chain.png)

- **Follow one press**, step by step: the signal, the bits, and the line of code that made each link.
- **Cut a line of code** and see where the chain breaks.
- **Change things:** press again, change the priorities, block the interrupts, share one line between two buttons.
- **The same chain, other names:** UART, DMA, SysTick, PendSV and SVC.
- **Find the fault** from the values of the registers, then rebuild the code from memory.

## The other chain pages

GPIO, UART, DMA and App Design work in the same way: numbered links, the code beside the drawing, lines to cut, and settings to change. Each page ends with “Find the fault” and “From memory”.

A good order: GPIO, UART, interrupts, DMA, App Design.

**GPIO, 12 links:** you press a button and the LED turns on. Clocks, the 4 bits of a pin, masks, pull-up and pull-down, push-pull and open-drain.

![The GPIO board: the button, the registers and the LED, with the code beside them](screenshots/gpio-chain.png)

**UART, 10 links:** the letter “H” leaves the memory and arrives on the PC. TXE, the frame, the speed, receiving, and three ways to wait.

![The UART board: a letter goes through DR and the shift register to the PC](screenshots/uart-chain.png)

**DMA, 12 links:** 8 letters go into memory while `main` does other work. Addresses, half and complete transfer, priorities.

![The DMA board: the letters are copied from DR into the buffer](screenshots/dma-chain.png)

**App Design, 12 links:** the traffic light of the course. The table of states, short handlers, `volatile`, lost milliseconds, and how an RTOS changes the task.

![The App Design board: the crossroads, the two handlers and main](screenshots/app-design-chain.png)

The slide mistakes for each chapter are listed behind the “links” button, at the top right of these pages.

## Chapters

| Chapter | Lessons |
|---|---|
| Help | Bits, hex and `<<` |
| Chap 2: registers and pins | Addresses, clocks, masks, pin modes, blink a lamp, read a button |
| Exercise 1 | Keypad and display: the secret code |
| Chap 3: the HAL library | Names instead of numbers, ready-made functions, inside `HAL_GPIO_Init` |
| Chap 4: UART | One letter on a wire, send "Hello" |
| Chap 5: interrupts, in three parts | Polling or interrupt, priorities, NVIC, masks, stacks, SysTick, EXTI, UART with interrupts |
| Exercises 5 and 6 | Build the PUSH / ISR / POP timeline, with new exercises each time |
| Chap 6: the DMA | Channels, registers, half and complete transfer, DMA with HAL |
| App Design | State machines, traffic lights, top and bottom half, data races, RTOS |

There is also a mock exam on all the chapters, different each time.

The explanations are in simple English. The definitions to learn for the exam are in French.

## Good to know

- The page numbers in the game point to the PDF files of the course. Those files are not in this repo.
- When a slide has a mistake, a yellow box explains it.
- Exercise 6 had no official correction. Its answers follow the rules of the course.
- The chip is simplified. The game checks your answers, but it does not run real C code.
- Your progress is saved in your browser only.
