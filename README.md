## 📌 ESP32 Multiple Cores Tasks

This project demonstrates how to run multiple tasks concurrently on different cores of the **ESP32** microcontroller using **FreeRTOS**. The ESP32 has a dual‑core processor, and by creating tasks pinned to specific cores you can run code in parallel on both cores for multitasking. ([Cytron Technologies][1])

### 🧠 What This Does

* Runs multiple independent tasks on the ESP32.
* Pins tasks to specific CPU cores using `xTaskCreatePinnedToCore()`.
* Helps you learn multicore programming and how FreeRTOS schedules tasks on the ESP32. ([Boardor][2])

---

## 🚀 Features

* Dual‑core task execution
* Example tasks running on **Core 0** and **Core 1**
* Serial output showing which core each task is running on
* Simple, modular structure

---

## 📦 Requirements

You’ll need:

* An **ESP32 development board**
* **ESP‑IDF** (Espressif IoT Development Framework) or **Arduino IDE** with ESP32 support enabled
* USB cable to upload and monitor output

---

## 🛠️ How It Works

* The ESP32 runs **FreeRTOS** by default, which lets you create and schedule multiple tasks.
* `xTaskCreatePinnedToCore()` creates a task and pins it to a chosen core (0 or 1).
* Tasks can run independently, printing output or toggling peripherals without blocking each other. ([Cytron Technologies][1])

---

## 📥 Getting Started

### 1. Clone the Project

```sh
git clone https://github.com/PragatiBasnet29/esp32_multiple_cores_tasks.git
cd esp32_multiple_cores_tasks
```

---

### 2. Open in ESP‑IDF or Arduino

#### With **ESP‑IDF**

```sh
idf.py set‑target esp32
idf.py menuconfig
idf.py build
idf.py flash
idf.py monitor
```

#### With **Arduino IDE**

1. Open `esp32_multiple_cores_tasks.ino` (if provided or convert code to Arduino).
2. Select the right ESP32 board.
3. Upload.
4. Open Serial Monitor at `115200` baud.

---

## 📡 Example Output

In the serial monitor, you should see messages like:

```
Task1 running on core 0
Task2 running on core 1
```

Each task reports which core it’s pinned to, showing true concurrent execution.

---

## 📌 Understanding the Code

Here’s the key function used for multicore task creation:

```c
xTaskCreatePinnedToCore(
    taskFunction,      // The function to run
    "TaskName",        // Task name
    stackSize,         // Stack size
    NULL,              // Parameters
    priority,          // Priority
    NULL,              // Task handle
    coreID             // 0 or 1 for core
);
```

This tells FreeRTOS to always run the task on the specified core. ([Boardor][2])

---

## 🧪 Tips

* Keep blocking operations minimal inside tasks.
* Use `vTaskDelay()` rather than `delay()` if using FreeRTOS directly.
* Consider using queues or mutexes for sharing data between tasks.

---

## 📄 License

This project is open source under the [LICENSE file](LICENSE).

---

## ❤️ Credits

Built by Pragati Basnet — exploring ESP32 multicore programming with FreeRTOS.

---

If you want me to tailor this with your actual example task descriptions or GPIO pin details from your code, just share the main `.c`/`.cpp` file here.

[1]: https://www.cytron.io/tutorial/getting-started-freertos-esp32-dual-core?utm_source=chatgpt.com "Dual-Core Programming with FreeRTOS on ESP32"
[2]: https://boardor.com/blog/esp32-microcontroller-tutorial-multi-core-task-programming?utm_source=chatgpt.com "ESP32 Microcontroller Tutorial - Multi-core Task Programming - Boardor"
