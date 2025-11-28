Here’s the updated **Wiliot Config Specification (v2)** — now in English, with **`SerializationFormat` defaulting to `json`**, integrated with your **Env / Broker / OwnerID** definitions and default fallback logic.

---

# 🧩 **Wiliot Config Specification (v2)**

## **Overview**

The **Wiliot Config** defines gateway operational parameters — including the environment (`Env`), communication broker (`Broker`), owner identity (`Owner_id`), and serialization format (`SerializationFormat`).  
The **Env** field determines the gateway’s MQTT connection target, assigned credentials, and operational purpose.  

If `Env` is not explicitly defined, the configuration defaults to the **production environment** (`prod`).  

---

## **Field Definitions**

| Field | Type | Required | Description |
|--------|------|-----------|-------------|
| **Env** | string | ✅ | Defines the current operating environment. Options: `prod`, `test`, `register`. |
| **Broker** | string | ❌ | MQTT broker URL. If left empty, a default is automatically chosen based on `Env`. |
| **Owner_id** | string | ❌ | Owner identity or platform ID. Defaults are assigned based on `Env`. |
| **SerializationFormat** | string | ❌ | The data serialization format. Options: `json`, `protobuf`. <br>**Default:** `json`. |
| **Latitude** | float | ❌ | Optional GPS latitude for device geolocation. |
| **Longitude** | float | ❌ | Optional GPS longitude for device geolocation. |

---

## **1️⃣ prod – Production Environment (Default)**

### **Purpose**
Used when the gateway is **registered, certified, and deployed** in live networks.  
In this mode, the gateway uploads **IoT Pixel data** to Wiliot’s production cloud via a secure MQTT channel.  

### **Default Configuration**
| Parameter | Default Value |
|------------|----------------|
| **Broker** | `mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883` |
| **Owner_id** | `Platform ID assigned to Cassia` |
| **Protocol** | `MQTTS` (TLS encrypted) |

### **Behavior**
- Securely connects to the production MQTT endpoint.  
- Publishes IoT Pixel packets containing tag IDs, sensor readings, and diagnostic metadata.  
- Fully authenticated and encrypted traffic, logged in Wiliot’s production infrastructure.  
- Represents the normal, stable operational state for live gateways.  

✅ **Use Case:** Gateways actively streaming IoT Pixel data to the production backend.

---

## **2️⃣ test – Gateway Certification Environment**

### **Purpose**
Used during the **Wiliot Gateway Certification** process.  
Allows manufacturers or integrators to verify MQTT connection integrity, authentication, and payload compliance before production.

### **Default Configuration**
| Parameter | Default Value |
|------------|----------------|
| **Broker** | `mqtts://broker.hivemq.com:8883` |
| **Owner_id** | `Platform ID assigned to Cassia` |
| **Protocol** | `MQTTS` |

### **Behavior**
- Connects to the public HiveMQ testing broker (`broker.hivemq.com`).  
- Validates:
  - MQTT connectivity and TLS handshake  
  - Client certificate authentication  
  - Topic and payload structure correctness  
- Does **not send real IoT Pixel data** — used only for compliance and debugging.  

✅ **Use Case:** Executing certification and security validation tests prior to deployment.

---

## **3️⃣ register – Gateway Registration Environment**

### **Purpose**
Used for **registration test** of gateways on the Wiliot Cloud.  
This step verifies gateway identity and ownership before it uploads any live data.

### **Default Configuration**
| Parameter | Default Value |
|------------|----------------|
| **Broker** | `mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883` |
| **Owner_id** | `gw-certification-account` |
| **Protocol** | `MQTTS` |

### **Behavior**
- Connects to the registration channel on the production MQTT broker.  
- Publishes identification metadata (MAC address, firmware version, certificates).  
- Upon successful verification, the gateway is approved for certification and production usage.  
- Does **not** send live IoT Pixel or telemetry data.  

✅ **Use Case:** Initial onboarding and registration of new gateways into Wiliot’s ecosystem.

---

## **Default Fallback Logic**

If the configuration is incomplete, the system automatically uses safe defaults:

| Parameter | Auto-filled Value | Description |
|------------|-------------------|-------------|
| **Env** | `prod` | Default environment if unspecified. |
| **Broker** | Default broker matching the active `Env`. |
| **Owner_id** | Default owner identity matching the active `Env`. |
| **SerializationFormat** | `json` | Default serialization format for data interchange. |

---

## **Summary Table**

| Env | Purpose | Broker | OwnerID | Protocol | Data Uploaded |
|------|----------|----------|-----------|-----------|----------------|
| **prod** | Production – upload IoT Pixel data (default) | `mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883` | `Platform ID assigned to Cassia` | `MQTTS` | IoT Pixel data |
| **test** | Certification testing | `mqtts://broker.hivemq.com:8883` | `Platform ID assigned to Cassia` | `MQTTS` | Test payloads only |
| **register** | Gateway registration | `mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883` | `gw-certification-account` | `MQTTS` | Identity metadata only |

---

## **Example Configurations**

### **Example 1 – Unspecified Env (defaults to prod)**
```json
{
  "SerializationFormat": "json",
  "Owner_id": "",
  "Broker": ""
}
```
Auto-resolved Configuration:
```
Env = prod
Broker = mqtts://mqtt.us-east-2.prod.wiliot.cloud:8883
Owner_id = Platform ID assigned to Cassia
SerializationFormat = json
```

---

### **Example 2 – Explicitly set test environment**
```json
{
  "Env": "test",
  "SerializationFormat": "protobuf",
  "Owner_id": "",
  "Broker": ""
}
```
Auto-resolved Configuration:
```
Broker = mqtts://broker.hivemq.com:8883
Owner_id = Platform ID assigned to Cassia
SerializationFormat = protobuf
```

---

### **Example 3 – Register environment with custom Broker**
```json
{
  "Env": "register",
  "SerializationFormat": "json",
  "Broker": "mqtts://custom-register-broker.local:1883"
}
```
Result:
```
Env = register
Broker = mqtts://custom-register-broker.local:1883
Owner_id = gw-certification-account
SerializationFormat = json
```

---