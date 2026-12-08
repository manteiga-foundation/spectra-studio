# Spectra 6 E-Ink Business Card Concepts

Here are the two approaches for building a Qi-powered, ultra-thin Spectra 6 e-ink business card using a Micro Qi Wireless Charging Receiver Coil:

## Base Hardware Mod (The "Snip and Solder" method)
The standard Micro Qi receiver comes with a Micro-USB plug on a ribbon cable. To fit it inside a business card:
1. Snip the ribbon cable right before the USB plug.
2. Carefully scrape away the plastic coating on the ribbon to expose the two copper traces (5V Positive and Ground).
3. Solder two tiny wires to those traces. Whenever placed on a Qi charger, these wires will output 5V.

---

## Option 1: The "Desk-Updating" Card (Thinnest, No Battery)
**Goal:** Absolute minimum thickness. It's essentially a magical piece of paper.

* **Wiring:** Connect the two wires from the Qi Coil directly to the `5V` (VIN) and `GND` pins of your ESP32/microcontroller.
* **How it works:** 
  * The card has absolutely no battery inside. 
  * When handed out, the E-Ink screen displays your static information permanently.
  * To update the image, drop the card onto a wireless phone charging pad. The ESP32 instantly boots up from the wireless power, connects to Wi-Fi, downloads the new image, and refreshes the Spectra 6 display. 
  * Take it off the charger, the ESP32 turns off, and the new image stays there forever.

## Option 2: The "Fully Autonomous" Card (Slightly Thicker, Uses Battery)
**Goal:** Allow the card to change its screen on the go (e.g., pressing a flat membrane button to cycle through a portfolio).

* **Wiring:** 
  * Wire the Qi Coil's 5V/GND to a tiny **TP4056 Battery Charger Board**.
  * Hook up an ultra-thin 50mAh or 100mAh LiPo pouch battery to the TP4056.
  * Wire the TP4056 output to the ESP32.
* **How it works:**
  * The card acts as a standalone device. Dropping it on a wireless charger charges the hidden battery.
  * Because it has a battery, the ESP32 can wake up from deep sleep anywhere to change the screen based on user input (like a button press or a timer), without needing to be on a charger pad at that exact moment.