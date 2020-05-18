# QLIK SENSE ENTERPRISE ON WINDOWS

Qlik Sense is Qlik’s platform for different analytics use cases. Visualizations are responsive and therefore consumable via browser, no applications other installations needed. It is an ecosystem of Analytics (from interactive visualization to static reporting). It runs on the Qlik Associative Engine, which allows users explore information without the limitations of query-based tools. (QS = Qlik Sense afterwards).

QS Enterprise on Windows provides visualization that is scalable, secure, and governable. 

It can be deployed on-premise or in a customer-or partner-managed cloud. To ensure platform security, it leverages internal and external resources to manage access, authentication, authorization, and data governance on four levels.

### Network Security

* 	All communication between Qlik Sense services and web clients use web protocols using Transport Layer Security (TLS). TLS uses digital certificates to encrypt information exchanged between services, servers, and clients.
### Server Security

* 	OS security controls certificates, storage, memory, and CPU resources.

### Process Security 

* 	Testing against know security issues

### Application Security

* 	Attribute Based Access Control (ABAC)
* 	Data reduction (Section Access)

## From Confidentiality, Integrity and Availability (CIA) point of view:

### Confidentiality

* encrypting network connections with Transport Layer Security (TLS)
* leveraging the operating system file system and server access controls to protect content on QS nodes
* protecting memory using operating system controls
* securing application access at the resource level
* encrypting sensitive information (e.g. passwords and data connection strings)
* protecting application data using data reduction

### Integrity

* OS controls like the file system are leveraged to provide integrity by protecting data at rest, encrypting sensitive information, and preventing data write back to the source system.

### Availability

* QS deployed in a (cloud/multi-cloud) multi node environment is designed for resiliency and reliability.

## Authentication

All authentication is managed by the Proxy Service (QPS).
It requires an external identity provider to verify an individual user’s identity.

Upon verification it transfers the user its destination,
encrypting traffic using TLS and certificates with the following
methods:

* **SAML** integration with QS acts as a service provider
integrating with an identity provider.
* **Windows Integrated Authentication** allows for NTLM or
Kerberos based authentication.
* **JSON Web Tokens (JWT)** enable secure transmission between
two parties as a JavaScript Object Notation (JSON) object.
* **Ticket/Session APIs** transfer the user and user’s attributes
using a one-time ticket allowing for integration with websites and portals.
* **HTTP Headers** in solutions with trusted systems that transfer user information using this method.
* **Anonymous** users can be configured to access QS. 
and Virtual proxies allows to support multiple authentication schemes.

![image](https://user-images.githubusercontent.com/63200649/82206670-4f2c0480-9911-11ea-9ecc-0d2f69e7739e.png)

## Authorization

When user is authenticated and gained access to QS, authorization through an attribute-based
access control (ABAC) model grants application visibility.

**Attribute Based Access Control (ABAC) **

ABAC is defined as an access control method where user requests to perform actions on
resources are granted based on assigned attributes of the user, assigned attributes of the resource, environment conditions, and a set of security rules that are specified in terms of those attributes and conditions. Attributes from Active Directory, LDAP (The Lightweight Directory Access Protocol is an open, vendor-neutral, industry standard application protocol for accessing and maintaining distributed directory information services over an Internet Protocol (IP) network), and databases are loaded into QS. Attributes can be defined and managed also in the QS.
Attribute-based access control (ABAC), also known as policy-based access control, defines an access control paradigm whereby access rights are granted to users through the use of policies which combine attributes together. 
Unlike role-based access control (RBAC), which employs pre-defined roles that carry a specific set of privileges associated with them and to which subjects are assigned, the key difference with ABAC is the concept of policies that express a complex Boolean rule set that can evaluate many different attributes. Attribute values can be set-valued or atomic-valued. Set-valued attributes contain more than one atomic value. Examples are role and project. 

**Security Rules**

![image](https://user-images.githubusercontent.com/63200649/82206766-80a4d000-9911-11ea-8fef-3e137df215ab.png)

Security rules define user capabilities on resources provided a condition. By default, the access is denied. Security rules control access to applications.

![image](https://user-images.githubusercontent.com/63200649/82206832-99ad8100-9911-11ea-8ff4-fa3c5ee9a176.png)

To easy the governance there are auditing, monitoring tools. 
Audit function gives an overview of user rights. Who’s the right to Read, Update, Delete or Publish.

![image](https://user-images.githubusercontent.com/63200649/82206903-b3e75f00-9911-11ea-9bb6-81678f4c3d23.png)

In monitoring and logging tools you will see all the information from CPU usage, User metrics (who has used and when) etc.

![image](https://user-images.githubusercontent.com/63200649/82206978-cfeb0080-9911-11ea-9d9a-ebe719b9daac.png)

## Data Reduction 

Data reduction determines what data users and groups are allowed to see when they enter an application. Data reduction is known as section access. It performs row and column level security. With section access, a single application may hold data for multiple users or groups. Through the authentication and authorization process, user information is sent into the application to dynamically reduce the data so that users access only the data they are allowed to view. 

Overview of data reduction:

![image](https://user-images.githubusercontent.com/63200649/82207021-dda08600-9911-11ea-8e0f-e1b62c0ed397.png)

Data reduction more detailed:

![image](https://user-images.githubusercontent.com/63200649/82207065-ea24de80-9911-11ea-8690-c825a0c73518.png)

User Access workflow from security point of view:

![image](https://user-images.githubusercontent.com/63200649/82207104-f872fa80-9911-11ea-8fe1-8f17b3961073.png)

1. A user makes a request for Qlik Sense content.
2. The Qlik Sense proxy service authenticates the user and creates a session cookie in the browser.**
3. The session cookie identifies the user to Qlik Sense and synchronizes with a user directory to import attributes. At 
     the same time, the rules engine authorizes the user to access Qlik Sense content using the attribute-based access 
     control model.**
4. The session state for the user is created in the engine. The engine performs dynamic data**
**reduction using section access.**
**5. The engine sends content through a web socket connection to the client to render Qlik**
**Sense content.**

## And what the Security whitepaper does not tell you…

Data flow structure, so called ETL:

![image](https://user-images.githubusercontent.com/63200649/82207129-03c62600-9912-11ea-833b-5313db029e48.png)

How the data flows and transforms - "best practice". 

![image](https://user-images.githubusercontent.com/63200649/82207155-0f195180-9912-11ea-9b29-5ce67a928004.png)

**The capability to encrypt both applications (.QVFs) and/or data (.QVDs) at rest was first introduced in Qlik Sense Enterprise on Windows September 2019.** 

Why encrypt, my data is safe with section access. Right? 

*** QVD Vulnerability**
*** Breaking into the. QVF (Application)**

### **Encryption is needed in the case where data is highly sensitive.**

* QS Engine can encrypt data by using a data encryption key (DEK), which is generated from a certificate based key encryption key (KEK). The DEK is unique to each encrypted file and is stored alongside the encrypted data (inside the QVF and QVD files) in an encrypted format using RSA. 
* The industry standard AES-256 GCM is used as the data encryption algorithm. 
* Decryption requires access to the same certificate as used during encryption, which mean that the KEK certificate thumbprint in certificate store must match the thumbprint used for the DEK generation.

for detailed steps of encryption: https://support.qlik.com/articles/000088491

### QVF encryption, Encrypts the Qlik Sense apps (QVF) 

### QVD encryption, encrypts new QS data files (QVD) that are created with the STORE command in the data load script.

Data encryption in the management console:
![image](https://user-images.githubusercontent.com/63200649/82207188-1c364080-9912-11ea-9b47-ab211e1c1ba6.png)

## File Comparison

The application (.qvf) file is a binary file, which makes it harder to visually confirm has it encrypted or not. Encrypted application files have multiple references to ciphertext, which in turn refers to secrets used for the encryption. Application without encryption has no such references. 

![image](https://user-images.githubusercontent.com/63200649/82207218-26f0d580-9912-11ea-856f-f89c6fbe7c2c.png)

Encrypted data (.qvd) files has encryption Info defined, which includes the data encryption (DEK) references. Data is significantly different, even though both versions have exactly the same static data content. 

![image](https://user-images.githubusercontent.com/63200649/82207266-35d78800-9912-11ea-94f4-beca748dd9ea.png)

### Encryption Scope
* Encryption only applies at rest, meaning when stored on disk.  
* Data in memory is not encrypted (so, memory dumb?)
* Exported app (QVF) file is not encrypted
* Encrypted file (from apps storage folder) cannot be imported in another Qlik Sense instance. The import fails as the importing server is unable to parse the encrypted file. 

## Certificates

A data file that contains keys that are used to encrypt communication between a client and a server in a domain. 
Certificates also confirm that the domain is known by the organization that issued the certificate. A certificate includes information about the keys, information about the identity of the owner, and the digital signature of an organization that has verified that the content of the certificate is correct. The pair of keys (public and private keys) are used to encrypt communication.
Certificates are used when products communicate with each other. They also use certificates within products, for communication between components that are installed on different computers. These are standard TLS certificates. The organization that issues the certificate, the certificate authority, is said to “sign” the certificate. 
* You can arrange to get certificates from a certificate authority, to show your domain is known. 
* You can also issue and sign your own (“self-signed certificates”).

### Encryption and keys

The kind of encryption used in certificates in Qlik products requires a pair of keys (asymmetric encryption). The public key is shared. The private key is used only by the owner. Source: https://help.qlik.com/en-US/sense/June2019/Subsystems/PlanningQlikSenseDeployments/Content/Sense_Deployment/Certificates.htm

## QAP (Qlik Analytics Platform)

With Qlik’s analytic platform the data can be made available to your own organization, for example through an intranet, or the necessary information can be shared embedded with customers and partners.

In security, a demilitarized area (including a demilitarized zone, DMZ) requires a physical or logical subnet that connects an organization to a more insecure area owned by the Internet. The purpose of the demilitarized area as one of the additional security level organization's local area network.  - Wikipedia


![image](https://user-images.githubusercontent.com/63200649/82209615-37a34a80-9916-11ea-8ba5-430ff789db33.png)


OWASP Top 10 Web Application Security Risks. Example QAP- site: https://avointieto.ruokavirasto.fi/


