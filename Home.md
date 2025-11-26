# **Env Configuration – Wiliot App (Broker, OwnerID, and Operating Purpose)**  

The **Env** parameter in the **Wiliot App** defines which environment the gateway communicates with and determines the purpose of the MQTT connection.  
Each environment automatically applies a **broker URL**, **ownerID**, and specific operational behavior.  

If no `Env` is specified, the app defaults to **`prod`**, connecting to Wiliot’s production MQTT service.  

---

## **1. prod (Production Environment – Default)**  

### **Purpose:**  
The **Production** environment is used when the gateway is **fully registered and certified**.  
In this mode, the gateway uploads **IoT Pixel data** to Wiliot’s production cloud.  
This is the standard operating state for gateways deployed in real networks.  

### **Default Configuration:**  
- **Broker:**  
  ```
  mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883
  ```
- **OwnerID:**  
  ```
  Platform ID assigned to Cassia
  ```
- **Protocol:**  
  `MQTTS` (MQTT over TLS for secure communication)  

### **Behavior:**  
- Connects securely to Wiliot’s **production MQTT endpoint**.  
- Transmits **IoT Pixel packets**—containing identification, sensor payloads, and tag metrics.  
- All communication is **authenticated, encrypted**, and recorded within Wiliot’s production infrastructure.  
- Designed for **stable field operations** once a gateway passes registration and certification.  

✅ **Use Case:**  
Deployed gateways uploading Wiliot **IoT Pixel data** to the live production backend.  

---

## **2. test (Gateway Certification Environment)**  

### **Purpose:**  
The **Test** environment is intended for performing **Wiliot Gateway Certification**.  
It allows gateway manufacturers and integrators to verify connection, security, and message structure before production activation.  

### **Default Configuration:**  
- **Broker:**  
  ```
  mqtts://broker.hivemq.com:8883
  ```
- **OwnerID:**  
  ```
  Platform ID assigned to Cassia
  ```
- **Protocol:**  
  `MQTTS`  

### **Behavior:**  
- Connects to a **public MQTT testing broker** (HiveMQ).  
- Used to validate:  
  - TLS/MQTTS connectivity  
  - Certificate-based authentication  
  - MQTT topic structure and payload format  
  - Proper execution of **Wiliot Gateway Certification tests**  
- No live data or IoT Pixel uploads occur here; this environment is strictly for **gateway compliance testing**.  

✅ **Use Case:**  
Execute the **Wiliot Gateway Certification** process to ensure the gateway meets functional and security standards before deployment.  

---

## **3. register (Registering Gateway on Wiliot Cloud)**  

### **Purpose:**  
The **Register** environment is for **registering gateways on the Wiliot Cloud**.  
This initial step validates gateway identity and ownership before it begins uploading IoT Pixel data or performing certification.  

### **Default Configuration:**  
- **Broker:**  
  ```
  mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883
  ```
- **OwnerID:**  
  ```
  gw-certification-account
  ```
- **Protocol:**  
  `MQTTS`  

### **Behavior:**  
- Connects to Wiliot’s **registration channel** on the production MQTT broker.  
- Publishes gateway identity details such as MAC address, firmware version, and certificates for verification.  
- After successful registration, the gateway becomes authorized for further certification and production use.  
- No continuous telemetry or IoT Pixel data is sent during this phase.  

✅ **Use Case:**  
Initial **gateway provisioning**—registering and validating device ownership in the Wiliot ecosystem.  

---

## **Summary Table**

| **Env** | **Purpose**                            | **Broker** | **OwnerID** | **Protocol** | **Data Uploaded** | |
|----------|----------------------------------------|-------------|--------------|---------------|-------------------|-----------------|
| **prod** | Production – upload IoT Pixel data (default) | `mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883` | `platform id` | `MQTTS` | IoT Pixel packets (secured) |
| **test** | Gateway Certification environment | `mqtts://broker.hivemq.com:8883` | `Platform ID assigned to Cassia` | `MQTTS` | Certification test payloads only |
| **register** | Registering Gateway on Wiliot Cloud | `mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883` | `gw-certification-account` | `MQTTS` | Registration metadata (identity only) |

---


---

### **Default Fallback**
If **Env** is left undefined:  
- **Env:** `prod`  
- **Broker:** `mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883`  
- **OwnerID:** `Platform ID assigned to Cassia`  

This ensures gateways default safely to **Wiliot’s production IoT Pixel upload environment**.