# Proxy Lab Admin Center Documentation

Welcome to the **Proxy Lab Admin Center Documentation**! This page provides detailed descriptions of all the administrative tools available in Proxy Lab. These tools are designed to help you manage and monitor your Proxy Lab server effectively.

---

## 1. HTTPS Configuration Tool

### Description
The HTTPS Configuration Tool allows you to enable HTTPS on the server by uploading a password-protected `.pfx` file (certificate) and its associated password. This ensures secure communication between clients and the server.

### How to Use
1. Navigate to the **HTTPS Configuration Tool** in the Admin Center.
2. Upload a `.pfx` file containing the certificate and private key:
   - Click the **Choose File** button and select your `.pfx` file.
3. Enter the password for the `.pfx` file in the password field.
4. Click the **Upload** button to submit the certificate.
5. Restart the server manually for the changes to take effect.

**Note:**  
- Ensure the `.pfx` file includes the full certificate chain (leaf, intermediate, root).
- This feature is not supported when deployed to Azure Container Instances. Use Azure KeyVault to supply the certificate in such cases.

---

## 2. Packet Capture Tool

### Description
The Packet Capture Tool allows you to capture network traffic on the server and save it as a `.pcap` file. This file can be downloaded and analyzed using tools like Wireshark, making it useful for debugging and network analysis.

### How to Use
1. Navigate to the **Packet Capture Tool** in the Admin Center.
2. Start capturing packets:
   - Click the **Start Capture** button to begin capturing network traffic.
3. Stop capturing packets:
   - Click the **Stop Capture** button to end the capture. (This button is enabled only after starting the capture.)
4. Download the `.pcap` file:
   - Once the capture is stopped, a **Download Capture** button will appear. Click it to download the file.

---

## 3. Live Logs Tool

### Description
The Live Logs Tool provides real-time monitoring of HTTP requests processed by the server. This tool uses WebSockets to stream logs directly to your browser, allowing you to observe server activity as it happens.

### How to Use
1. Navigate to the **Live Logs Tool** in the Admin Center.
2. View the logs in the log display area. Logs are displayed in the following format: