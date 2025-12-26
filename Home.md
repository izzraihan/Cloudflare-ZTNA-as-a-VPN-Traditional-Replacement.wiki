# Welcome to the Cloudflare-ZTNA-as-a-VPN-Traditional-Replacement wiki!

> This section describes the system configuration stages carried out during the implementation of the Zero Trust Network Access (ZTNA) architecture using Cloudflare One and the Authentik & GitHub Identity Provider (IdP). The configuration process was conducted incrementally, starting from user identity provisioning and component integration to the establishment of identity-based access control policies. Detailed explanations of each configuration stage are presented in the subsequent sections.

## 1. Installing Cloudflared Tunnel & Authentik Configuration
The first stage in building the Zero Trust Network Access (ZTNA) system is the installation and configuration of Authentik as the primary Identity Provider (IdP). Authentik functions as the central authentication and authorization service, providing Single Sign-On (SSO) capabilities and integration with other platforms such as Cloudflare Access and internal applications, including Frappe ERP, GLPI, and Actual Budget.
The entire installation process was carried out in an Ubuntu Server 24.04 LTS (64-bit) environment using Docker version 28.4.0 to ensure service isolation, consistency, and ease of deployment. The following steps outline the procedure for installing Authentik using Docker containers.
1. Accessing CLI on a Ubuntu Server 24.04 LTS
> <img width="233" height="137" alt="image" src="https://github.com/user-attachments/assets/00c9317b-f238-4dc6-a120-198260f0b378" />

2. Downloading docker-compose.yml file for activate installation process
> <img width="495" height="127" alt="image" src="https://github.com/user-attachments/assets/f853f364-be6a-45ed-8b55-d5ca30381c89" />








