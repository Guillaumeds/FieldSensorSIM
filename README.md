# 🌱 Halisense Soil Sensor + SIM800L IoT System

## 📋 Project Overview

This project implements a robust IoT solution for remote soil monitoring using:
- **Arduino Nano** (ATmega328P CH340)
- **SIM800L GSM Module** (P/N:S2-1065J-Z143N)
- **Halisense 7-in-1 Soil Sensor** (Modbus RTU)
- **ThingSpeak IoT Platform** for data visualization

## 🎆 Key Features

### ✅ **Validated Flow Implementation**
- **Exact flow diagram implementation** based on SIMCOM official documentation
- **Community best practices** from TinyGSM library and forums
- **Conservative timeouts and buffers** for reliable operation
- **Self-healing mechanisms** with comprehensive error recovery

### 🔧 **Hardware Configuration**
- **SIM800L Control**: DTR + RST pins (no PWRKEY required)
- **Sleep Mode**: SLEEP1 U�� ([ever power off as requested)
- **Power Management**: Arduino deep sleep + SIM800L sleep coordination
- **Sensor Interface**: Modbus RTU via MAX485

### 💁  :*Robust Error Handling**
- **EEPROM logging** for critical errors in remote locations
- **Progressive timeouts** (2s, 4s, 8s) for network variations
- **Multiple retry loops** with exponential backoff
- **Hardware reset recovery** when DTR wake fails

## 📊 **RAM Optimization**

This implementation includes significant RAM optimizations:
- **Replaced all String objects** with fixed char arrays (~1000-1500 bytes saved)
- **Moved all debug strings to PROGMEM** using F() macro (~300-500 bytes saved)
- **Optimized HTTP POST data** with fixed buffer and snprintf()
- **Total RAM savings**: ~1300-2000 bytes

Brought RAM usage from **166.6% (3411 bytes)** down to approximately **70-90% (1400-1800 bytes)**.

## 📊 **Flow Diagram Implementation**

The system implements the exact flow diagram with these key steps:

### **S1A-S1C Wake-up Sequence**
- Arduino WDT wake → DTR=LOW (50ms) → AT command test
- SIMCOM official timing: 50ms DTR pulse for serial activation

### **S2A-S2B DTR Pulse Recovery**
- Progressive DTR pulse sequence with 2s/4s/8s timeouts
- Up to 3 wake attempts before hardware reset

### **S3A-S3B Hardware Reset**
- RST=LOW for 105ms (SIMCOM minimum)
- 8-15s boot wait for complete firmware initialization
- **AT+CFUN=1** and **AT+CPIN?** checks for best practices

### **S4A-S5A Network Validation**
- Signal quality check (RSSI > 10 threshold)
- Network registration verification (status 1 or 5)

### **S6A GPRS Setup**
- Bearer configuration with retry logic
- IP assignment verification

### **S7A-S8C Data Transmission**
- Modbus sensor reading (raw values, no transformations)
- HTTP POST to ThingSpeak with conservative buffers

### **S9A-S11A Sleep Preparation**
- HTTP cleanup → GPRS deactivation → CSCLK=1 sleep mode
- Sleep test verification → DTR=HIGH → Arduino deep sleep

## 🔟 **Getting Started**

### **1. Hardware Setup**
1. Connect SIM800L to Arduino Nano as per pin configuration
2. Connect Halisense sensor Via MAX485 module
3. Insert SIM card with data plan
4. Power system with appropriate supply

### **2. Software Configuration**
1. Update `.env` file with your ThingSpeak credentials
2. Adjust APN settings if needed (default: "internet")
3. Set debug level in config.h

### **3. Testing**
1. Enable `WDT_INACTIVE_DURING_TESTING` for initial testing
2. Monitor serial output for step tracking
3. Verify data appears on ThingSpeak dashboard
4. Test error recovery scenarios

### **4. Deployment**
1. Disable debug output for production
2. Enable WDT for autonomous operation
3. Deploy in weatherproof enclosure
4. Monitor via ThingSpeak and EEPROM error logs

## 📚 **Dependencies**

- **TinyGSM**: v0.12.0+ (SIM800L communication)
- **ModbusMaster**: v2.0.1+ (Sensor communication)
- **LowPower**: Latest (Arduino sleep management)
- **SoftwareSerial**: Built-in (Multiple serial interfaces)

## 🐓 **Performance Characteristics**

- **Power Consumption**: ~2mA during sleep, ~200mA during transmission
- **Transmission Time**: ~30-60 seconds per cycle
- **Data Accuracy**: Raw sensor values (no transformations)
- **Reliability**: Self-healing with multiple retry mechanisms
- **Remote Operation**: Designed for months of autonomous operation

---

**Built with TinyGSM best practices and SIMCOM official documentation**
**Validated against community forums and proven IoT deployment patterns**