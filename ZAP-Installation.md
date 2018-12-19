
### Prerequisites:
The Windows and Linux versions require **Java 8 or higher** to run.

### Setting Up ZAP
1. Download and Install ZAP - [ZAP Downloads](https://github.com/zaproxy/zaproxy/wiki/Downloads)
1. Generate SSL Certificate in ZAP
   * **Open ZAP > Tools > Options > Dynamic SSL Certificates > Generate > Import**
1. Add ZAP root certificate to your browser
Open Firefox Browser:
To pen privacy Settings, Navigate to : about:preferences#privacy
![Browser_Privacy_Security_Settings](https://github.com/rajendrapenumalli/SecurityTestingNotes/blob/master/Browser_Preferences_Privacy_Security.png)
1. Click on View Certificates
![CertificateManager](https://github.com/rajendrapenumalli/SecurityTestingNotes/blob/master/CertificateManager.png)
1. Import generated SSL certificate 

 

* **Note**: Above certificate adding to browser steps are required only if we want to perform passive scanning

