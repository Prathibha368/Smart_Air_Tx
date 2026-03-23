#  Smart Air Monitor (Smart_Air_Tx)

A real-time embedded system built using **STM32 + FreeRTOS** to monitor **temperature and humidity** using the DHT11 sensor.

This project focuses on designing a **non-blocking, task-based architecture** instead of a traditional loop-based approach.

---

## 🚀 Features

* Periodic temperature & humidity monitoring
* Real-time task scheduling using FreeRTOS
* Inter-task communication using Queue
* Synchronization using Semaphore & Mutex
* UART-based data output

---

## 🧠 System Design

The system is designed using RTOS concepts to ensure smooth and predictable execution.

### 🔁 Workflow

1. Software Timer triggers periodically
2. Task1 reads temperature & humidity from DHT11
3. Data is sent to Queue
4. Task2 receives data from Queue
5. Mutex ensures safe UART printing

---

## 🧩 RTOS Concepts Used

* **Tasks** – Separate execution units for reading and processing
* **Queue** – Data transfer between tasks
* **Semaphore** – Timer-based synchronization
* **Mutex** – Prevents UART data corruption
* **Software Timer** – Periodic triggering

---

## 🛠️ Hardware Used

* STM32 Microcontroller
* DHT11 Temperature & Humidity Sensor
* UART (for serial output)

---

## 💻 Software Used

* STM32CubeIDE
* FreeRTOS
* Embedded C

---

## 📌 Key Learning

* Designing non-blocking real-time systems
* Task synchronization and communication
* Importance of system-level thinking over linear coding
* Handling timing and concurrency in embedded systems

---

## ⚠️ Challenges Faced

* Maintaining timing accuracy
* Reliable sensor data reading
* Avoiding task interference
* Debugging RTOS-based execution

---

## 📂 Project Structure

```
Smart_Air_Tx/
│── Core/
│   ├── Src/
│   ├── Inc/
│── Drivers/
│── Middlewares/
│── README.md
```

---

## 🔗 GitHub Repository

👉 [https://github.com/Prathibha368/Smart_Air_Tx](https://github.com/Prathibha368/Smart_Air_Tx)

---

## 🙏 Acknowledgement

Special thanks to **Emertxe mentors** for guiding me in understanding real-time system design and RTOS concepts practically.

---

## 📈 Future Improvements

* Add LCD/OLED display
* Store data for logging
* Integrate IoT (WiFi/Bluetooth)
* Add threshold-based alerts

---


