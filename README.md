# Dual Clock FIFO

This project implements a **Dual Clock FIFO (First-In First-Out)** in Verilog. The FIFO uses separate write and read clocks, making it suitable for transferring data safely between different clock domains.

The design was verified using a dedicated testbench that exercises write and read operations while monitoring FIFO status signals such as full and empty flags.

---

## 📌 Overview

A Dual Clock FIFO is commonly used in digital systems where data must be transferred between modules operating at different clock frequencies. This implementation supports an **8-bit data width** and a **depth of 64 entries**.

---

## 🚀 Features

- 64-entry FIFO buffer
- 8-bit data width
- Independent read and write clock domains
- Read and write enable controls
- Full and empty status flags
- FIFO occupancy counter
- Active-high reset

---

## 🧪 Testbench

The testbench verifies the functionality of the FIFO by:

1. Generating independent write and read clocks
2. Applying a reset sequence
3. Writing multiple data values into the FIFO
4. Reading the stored values back
5. Monitoring FIFO status signals and data integrity

### Signals Monitored

- `buf_in`
- `buf_out`
- `fifo_counter`
- `buf_full`
- `buf_empty`

### Sample Simulation Output

```text
Time=36 | wr_en=1 rd_en=0 | buf_in=14 buf_out=00 | fifo_counter=3 | full=0 empty=0
Time=84 | wr_en=0 rd_en=1 | buf_in=14 buf_out=10 | fifo_counter=2 | full=0 empty=0
```

---

## 📊 Simulation Result

![Dual Clock FIFO Waveform](https://github.com/user-attachments/assets/d51c65bc-e7bb-4f34-9e21-260d00dae68f)

---

## 📚 What I Learned

Through this project, I gained practical experience with:

- FIFO architecture and operation
- Clock Domain Crossing (CDC) concepts
- Verilog RTL design
- Writing effective testbenches
- Simulation and waveform analysis
- Verification of asynchronous data transfer systems

---

## 🛠️ Tools Used

- Verilog HDL
- ModelSim / QuestaSim
- Digital Design Verification

---

## 👩‍💻 Author

**Riya Singhal**

GitHub: https://github.com/riyasinghal007

Email: singhalriya007@gmail.com