# Interrupts

## Basic Concept

- An interrupt is an event that **breaks or pauses the current task** being executed by the processor.
- Each I/O peripheral can generate an interrupt request to the processor.  
  Examples:
  - Timer  
  - UART  
  - Other peripherals  

---

# Peripheral Interrupt Flag (PIF)

- Each peripheral has a **PIF (Peripheral Interrupt Flag)**.
- The PIF is **hardware-generated**.
- It is set when the interrupt event occurs.
- The event itself cannot be prevented at the hardware level once it happens.

---

# Programmable Interrupt Controller (PIC)

- The **PIC (Programmable Interrupt Controller)** is a chip responsible for managing interrupt requests.
- It has:
  - Multiple input pins connected to peripherals
  - One output pin connected to the processor
- It acts like a **manager or security guard** for the processor:
  - Collects all interrupt requests
  - Organizes and prioritizes them
  - Forwards them to the processor

---

# Peripheral Interrupt Enable (PIE)

- The processor can choose whether to accept an interrupt using **PIE (Peripheral Interrupt Enable)**.
- PIE is **software-controlled** (controlled via code).
- It is common across peripherals.

### Relationship Between PIF, PIE, and PIC

- The **PIF** indicates that an interrupt event occurred.
- The **PIE** determines whether the processor should be notified.
- If `PIE = false`, the interrupt request does **not** pass to the PIC.
- If `PIE = true`, the interrupt request can reach the PIC.

### Important Distinction

There is a difference between:

- An interrupt **event occurring**
- The processor being **notified**

The **PIE controls notification**, not the event itself.

---

# Special Interrupts (No PIE)

Some interrupts must always be handled and cannot be disabled.

Example:
- **Reset button**

This type:
- Has a **PIF**
- Does **not** have a PIE
- Cannot be masked or ignored

---

# Types of Interrupts

There are two main types of interrupts:

1. **Maskable Interrupts**
   - Can be disabled
   - Controlled via enable bits (like PIE or global enable)

2. **Non-Maskable Interrupts (NMI)**
   - Cannot be disabled
   - Must always be handled

---

# Interrupt Execution Flow Example

```c
void main(void)
{
    /** there is some code 
     *  there is some code 
     *  there is some code 
     *  there is some code 
     *  there is some code 
     *
     *  In this line, an interrupt happens
     *  → The processor jumps to the ISR
     *  → Executes the ISR code
     *  → Returns back to the same location
     *
     *  there is some code 
     *  there is some code 
     *  there is some code 
     *  there is some code 
     */

    ISR{

    }
}
```
# Interrupt Service Routine (ISR)

## What is an ISR?

An **Interrupt Service Routine (ISR)** is a predefined function that executes automatically when an interrupt occurs.

When an interrupt happens:

1. The processor **pauses the current execution**.
2. It **jumps to the ISR**.
3. The ISR executes completely.
4. The processor **returns to the exact point** where it was interrupted.

The ISR temporarily diverts execution to handle urgent or time-critical events.

---

# Critical Section

A **critical section** is a portion of code that must not be interrupted during execution.

To protect this section, the processor temporarily disables interrupts to ensure:

- Data consistency  
- Atomic execution  
- No unexpected context switching  

---

# Global Interrupt Enable (GIE)

## Does the processor disable each peripheral one by one?

No.

There is a dedicated control bit called:

> **GIE (Global Interrupt Enable)**

This signal is connected to all interrupt sources.

## Behavior of GIE

- **GIE = 0 → All maskable interrupts are disabled**
- **GIE = 1 → All maskable interrupts are enabled**

This is handled in hardware, so the processor does not loop over peripherals to disable them individually.

---

# Effect of GIE on Non-Maskable Interrupts (NMI)

## Does GIE disable non-maskable interrupts?

No.

GIE only affects **maskable interrupts**.

**Non-maskable interrupts (NMI)** cannot be disabled by software and will still be serviced even if:


---

# Does GIE Disable the Event or the Interrupt Flag?

## Does clearing GIE stop the event itself?

No.

Important distinction:

- The **event still occurs**
- The **interrupt flag is still set**
- Only the **processor notification is blocked**

So:

> GIE controls whether the CPU responds to the interrupt — not whether the event happens.

---

# What Happens If Multiple Interrupts Occur at the Same Time?

If multiple peripherals generate interrupts simultaneously:

1. Each peripheral sets its own **interrupt flag**
2. The processor checks interrupt priorities
3. The highest-priority interrupt is serviced first
4. After finishing, the processor checks for pending interrupts
5. The next interrupt is serviced

## Additional Notes

- Some systems support **nested interrupts**
- Some systems use **fixed priority**
- Others use **programmable priority**

Interrupt handling depends on the processor architecture.

# Interrupt Handling Techniques

There are two main interrupt handling techniques:

1. **Vector Table–Based System**
2. **Flexible Priority System**

---

# 1) Vector Table–Based System

## Concept

- Each peripheral has a **different ISR**.
  - Example:
    - `TimerISR`
    - `ADCISR`
    - etc.
- There is a **vector table** stored in memory (Flash or RAM).
- The vector table is divided into fixed locations.
- The number of locations equals the number of controller peripherals.
- Each peripheral has:
  - A fixed location in the vector table
  - That location stores the **address of its ISR function**

The location for each peripheral in the vector table is fixed.

---

## Interrupt Flow (Step-by-Step)

1. The peripheral generates an interrupt signal to the **PIC**.
2. The PIC writes the **interrupt index** into a PIC register.
3. The PIC generates an interrupt signal to the processor.
4. The processor reads the PIC register.
5. The processor jumps to the vector table using the interrupt index and retrieves the corresponding ISR address.
6. The processor jumps to the ISR address and starts ISR execution.

---

## Why Is the Vector Table Fixed?

Because it is connected through hardware.

The interrupt handling steps are hardware-driven, so the vector table locations must be fixed and predefined.

---

## Why Doesn’t the ISR Itself Have a Fixed Location in Flash?

Because the code size of an ISR is not fixed.

Different ISRs may have different sizes, so only their **addresses** are stored in the vector table.

---

## Who Places the ISR Address in the Vector Table?

This will be discussed later.

For now, we refer to it as:

> "The Ghost"

(It is responsible for finding each peripheral ISR location and writing it into the vector table.)

---

## PIC Latch Memory

- The PIC contains **latch memory**.
- Each time an interrupt occurs:
  - The PIC records its number.
  - Whether one interrupt happens or multiple.
- The PIC manages interrupts based on **priority**.
- The highest-priority interrupt is executed first.
- Priority is typically arranged starting from:
  - 0 (highest priority)
  - Or based on how they are ordered inside the PIC
- The first executed interrupt is the one with the highest priority stored in the latch memory.

---

# 2) Flexible Priority System

## Concept

- There is **no interrupt index register**.
- There is **no latch memory** like in the vector table system.
- The processor always jumps to a **fixed interrupt vector location**.
- That fixed location contains the ISR address.
- There is a **single ISR function** for all peripherals.

In this system:

- The developer must check which peripheral generated the interrupt.
- This is done by checking the **PIF** in software.

---

## Example

```c
ISR()
{
    if (TIMER_PIF == HIGH)
    {
        // execute some code
    }
}
```
# Flexible Priority Interrupt Handling Flow

1. The peripheral generates an interrupt signal to the **PIC**.  
   - The PIC passes the signal to the processor.
2. The processor jumps to the **interrupt vector**, reads the ISR address, and jumps to it.
3. Using `if` conditions in the ISR, the processor identifies which peripheral caused the interrupt.

### Notes on Flexible Priority

- Priority depends on the **arrangement of `if` conditions**.  
  - Advantage of vector table: **speed** and hardware-managed priority.
- Use **multiple separate `if` statements**, not `if…else if…` chaining, for checking multiple peripherals.

### Question: Best Choice Between Vector Table and Flexible ISR?

- Flexible: partially true for flexibility.
- Vector table: better for **speed** and low latency.

---

# Terminology: Interrupt Latency

```text
Time
   Event occurs      Processor receives interrupt       Processor executes ISR
|---------------|-----------------------------|-------------------------------|
```
# Interrupt Handling Overview

---

## Vector Table vs Flexible System

- **Vector Table**
  - Low response time
  - Hardware-based
  - Fixed locations
  - Example: AVR ATMEGA32

- **Flexible System**
  - Higher response time
  - Software-based
  - Flexible ISR handling
  - Example: PIC MICROCHIP

---

# Interrupt Nesting

Occurs when an interrupt happens while another ISR is executing.

### Question

Should the current interrupt be interrupted?

```c
void main()
{
  HPI(); // High Priority Interrupt
  MPI(); // Medium Priority Interrupt
  LPI(); // Low Priority Interrupt
}
```
# Interrupt Execution Scenarios

## No Nesting

- Medium-priority interrupt (MPI) executes **after** low-priority interrupt (LPI) finishes.
- ISR execution follows **highest priority first**, then lower priorities.
- Nesting is **not used**; execution is sequential.

## Nesting Enabled

- A higher-priority interrupt occurring during a lower-priority ISR **interrupts the current ISR**.
- After the high-priority ISR finishes, the processor resumes the interrupted medium or low-priority ISR.
- Behavior is **processor-dependent**.
- Nesting has drawbacks similar to recursion and is generally **not preferred**.
- The PIC can track nesting if supported.

---

# ISR vs Function

| ISR                           | Function                          |
|-------------------------------|----------------------------------|
| Non-callable                  | Callable                         |
| Called by hardware when events occur | Called by software              |
| No return, no arguments       | May have arguments and return value |

---

# Flag Clearance Methods

Interrupt flags can be cleared in the following ways:

1. Automatically after ISR execution  
2. By writing zero via software  
3. By writing one  
4. By reading the flag  

---

# Interrupt Types

## 1. External Interrupt

- Generated by peripherals (ADC, Timer, UART, EXTI)  
- Comes from **outside the processor**

## 2. Internal Interrupt

- Generated by **internal processor events**

### Internal Interrupt Subtypes

1. **Trap Interrupt**
   - Indicates runtime errors, e.g.:
     - Division by zero
     - Jump to undefined address

2. **Software Interrupt (SWI)**
   - Generated via an assembly instruction
   - Allows software to intentionally trigger an interrupt

### Advantage of Software Interrupt over Regular Function Call

- Provides **hardware-level handling**
- Enables **uniform interrupt processing**
- Integrates with the interrupt system rather than executing code sequentially
