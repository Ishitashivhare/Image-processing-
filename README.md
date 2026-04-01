# Image-processing-
Verilog-based image processing system implementing  inversion, brightness, and threshold operations, with MATLAB used for preprocessing and validation.
# 🖼️ Image Processing on FPGA using Verilog HDL

## 📌 Overview

This project demonstrates an image processing system implemented using **Verilog HDL** on FPGA. It reads an input bitmap image, processes it using various image operations, and writes the processed output back to a bitmap file.

The design focuses on **hardware-level image processing**, showcasing concepts of **RTL design, parallel processing, and real-time performance**.

---

## 🚀 Features

* Image Inversion
* Brightness Adjustment
* Thresholding Operation
* Pixel-by-pixel processing using Verilog
* Output image generation for verification

---

## 🧠 Project Workflow

1. Input image (.bmp) is provided
2. Image is converted into a format readable by Verilog (hex/binary)
3. Verilog modules read pixel data sequentially
4. Selected image processing operation is applied
5. Processed image is written back to an output `.bmp` file

---

## ⚙️ How It Works

* Verilog cannot directly read image files, so the image is first converted into **hex/binary format**.
* The design simulates an **image sensor**, reading pixel values sequentially.
* Each pixel is processed based on the selected operation.
* The output is reconstructed into a bitmap image for visualization. 

---

## 🛠️ Tech Stack

* Verilog HDL
* FPGA / RTL Design
* MATLAB (for preprocessing & validation)

---

##  How to Run

1. Convert input image to hex/binary (using MATLAB or scripts)
2. Load the data into Verilog memory
3. Select operation in `parameter.v`
4. Run simulation (ModelSim / Vivado / Quartus)
5. View generated output image

---

## Applications

* Real-time image processing systems
* FPGA-based vision systems
* Embedded hardware acceleration
* Digital image filtering

---

## Learning Outcomes

* Understanding of **image representation in hardware**
* Experience with **Verilog-based data processing**
* Knowledge of **FPGA simulation and verification**
* Exposure to **parallel processing in hardware systems**

---

## 🙌 Acknowledgement

This project is inspired by FPGA-based image processing implementations and tutorials, particularly from FPGA4Student.



##  Author

**Ishita Shivhare**





