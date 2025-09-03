# Mastering RTOS (STM32F4 / FreeRTOS) — Practice Projects

Short, self‑contained STM32CubeIDE projects built while following the Udemy course *“Mastering RTOS: Hands‑on FreeRTOS & STM32Fx with Debugging.”*  
Board: **STM32F407G‑DISC1** · Toolchain: **STM32CubeIDE (GCC/ARM)** · RTOS: **FreeRTOS**

## Projects
- **001Tasks** — minimal FreeRTOS project with multiple tasks.
- **002LED_Tasks** — basic LED blinky with separate task(s).
- **003LED_Block_Tasks** — using `vTaskDelay` / blocking delays.
- **004LED_Periodic_Tasks** — precise periodic tasking with `vTaskDelayUntil`.
- **005LED_Task_Notify** — task notifications for lightweight signaling.
- **006_LED_btn_isr** — button interrupt → `xTaskNotifyFromISR` to a task.
- **007Task_priority** — priority/Preemption demo.
- **008Queues_n_timers** — message queues and software timers.
- **common/** — small helpers/shared headers used by more than one demo.

> Each top‑level folder is an **independent** STM32CubeIDE project.

## Open & Build
1. **STM32CubeIDE → File → Import… → Existing Projects into Workspace** (or *Open Projects from File System*).  
2. Select this repository root; pick the projects you want.  
3. Build & Debug (ST‑LINK).

## Notes
- The repository is set up as a **workspace**; the root `.gitignore` ignores `Debug/`, `Release/`, `.metadata/`, and other generated files.  

---
Educational use only.
