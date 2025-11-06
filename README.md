# 🔆 Flashing LED Circuit using NE555 Timer (KiCad Project)

This project is a **Flashing LED** circuit designed in **KiCad**, using the **NE555 timer IC** in **Astable Mode**.

---

## 🧠 Circuit Description

The NE555 timer is configured to generate a continuous square wave output.  
The output at pin 3 alternates between **HIGH** and **LOW**, causing the LED to turn ON and OFF repeatedly.

### ⚙️ How It Works

1. When power is applied, the capacitor (C1) begins to charge through resistors R1 and R2.
2. Once the capacitor reaches a threshold voltage, the NE555 discharges it and toggles the output state.
3. This charge–discharge cycle repeats continuously, creating a blinking LED effect.

The blinking speed depends on the resistor and capacitor values connected to the NE555.

---

## 🖼️ Circuit Schematic

![Circuit Schematic](schematic.png)

---

## 👤 Author

**Name:** Duy HCMUTE  
**Email:** dophucduy3@gmail.com
