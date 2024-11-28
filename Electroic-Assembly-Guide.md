## Electronic Assembly

### 1. Power Setup
- **Battery Pack**:
  - Use a **3P pack** with **3x 18650 batteries (2.5Ah per cell)**.
  - Attach a **PCB charger/step-up module** directly to the GPIO of the Raspberry Pi.

- **Wiring**:
  - Wire the batteries in parallel and solder their ends to the charging module.
  - Solder the charging pads of the PCB to the USB-C pinout board.
  - Insert a switch between the ground cable from the charging board and the GPIO of the Raspberry Pi.

- **Setup and Testing**:
  - Fully charge the batteries.
  - Use a multimeter to verify the output voltage of the charging/step-up module.
  - Adjust the module output to **5V**, if needed.
  - Connect the power cables to the Raspberry Pi GPIO.

<div style="display: flex; justify-content: space-between;">
  <img src="https://github.com/user-attachments/assets/1a2c9635-4133-4f92-92a6-94ac32256493" alt="Battery connection schematics" width="49%" />
  <img src="https://github.com/user-attachments/assets/ecca205e-8333-4b60-87d1-250fc5c94ca0" alt="The circuit in real life (much less understandable)" width="49%" />
</div>

---

### 2. Page Buttons Setup
- **PCB Preparation**:
  - Use a small CNC (e.g., 3018) to create the PCB using the provided tool path.
  - If you lack a CNC, upload the provided file to an online PCB service and order it.

- **Assembly**:
  - Solder the 4 buttons and jumper cables to the PCB.
  - Insert the 3D-printed buttons into the `left_case` part.
  - Slide the button assembly into place.


<div style="display: flex; justify-content: space-between;">
  <img src="https://github.com/user-attachments/assets/a5f596c2-4199-4f37-857e-8bcfb7e65ef0" alt="buttons pcb" width="33%" />
  <img src="https://github.com/user-attachments/assets/2a355317-e71d-4f28-83bf-36872bf3767b" alt="sliding" width="33%" />
  <img src="https://github.com/user-attachments/assets/da57a163-b2ba-4e56-bdda-903a9f9fb66d" alt="fully slided inside" width="33%" />
</div>