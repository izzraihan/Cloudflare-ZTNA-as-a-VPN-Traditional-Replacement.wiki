# Welcome to the Cloudflare-ZTNA-as-a-VPN-Traditional-Replacement wiki!

> This section describes the system configuration stages carried out during the implementation of the Zero Trust Network Access (ZTNA) architecture using Cloudflare One and the Authentik & GitHub Identity Provider (IdP). The configuration process was conducted incrementally, starting from user identity provisioning and component integration to the establishment of identity-based access control policies. Detailed explanations of each configuration stage are presented in the subsequent sections.

## 1. Installing Cloudflared Tunnel & Authentik Configuration
The first stage in building the Zero Trust Network Access (ZTNA) system is the installation and configuration of Authentik as the primary Identity Provider (IdP). Authentik functions as the central authentication and authorization service, providing Single Sign-On (SSO) capabilities and integration with other platforms such as Cloudflare Access and internal applications, including Frappe ERP, GLPI, and Actual Budget.
The entire installation process was carried out in an Ubuntu Server 24.04 LTS (64-bit) environment using Docker version 28.4.0 to ensure service isolation, consistency, and ease of deployment. The following steps outline the procedure for installing Authentik using Docker containers.
1. Accessing CLI on a Ubuntu Server 24.04 LTS
> <img width="233" height="137" alt="image" src="https://github.com/user-attachments/assets/00c9317b-f238-4dc6-a120-198260f0b378" />

2. Downloading docker-compose.yml file for activate installation process
> <img width="495" height="127" alt="image" src="https://github.com/user-attachments/assets/f853f364-be6a-45ed-8b55-d5ca30381c89" />

3. Create password and secret key, then write to .env files

> `root@wherchive-ubnt:~/authentik# echo "PG_PASS=$(openssl rand -base64 36 | tr -d '\n')" >> .env`

> `root@wherchive-ubnt:~/authentik# echo "AUTHENTIK_SECRET_KEY=$(openssl rand -base64 60 | tr -d '\n')" >> .env`

> `root@wherchive-ubnt:~/authentik# echo "AUTHENTIK_ERROR_REPORTING__ENABLED=true" >> .env`

> `root@wherchive-ubnt:~/authentik# cat .env `

> `PG_PASS=kSr5dvJnDaPGMBs+jPd4O+kfSNp2gYuY4HSe+rYeHSjdmz4g`

> `AUTHENTIK_SECRET_KEY=nxj1/NfucbRzy032/coZOAWg8NnJlPyo9UnE2qfljmVw/gu9zMHduoFCiNzLVhCWKMxwj58y4jnijRuZ`

> `AUTHENTIK_ERROR_REPORTING__ENABLED=true`

4. Run the Authentik Application

> `root@wherchive-ubnt:~/authentik# docker compose pull`

> `root@wherchive-ubnt:~/authentik# docker compose up -d`

5. Checking the status installation of Authentik using container services

> `root@wherchive-ubnt:~/authentik# docker ps | grep authentik`

> `450f908d9387   ghcr.io/goauthentik/server:2025.8.4   "dumb-init -- ak wor…"   2 weeks ago    Up 4 hours (healthy) authentik-worker-1`

> `48cfe9823d5d   ghcr.io/goauthentik/server:2025.8.4   "dumb-init -- ak ser…"   2 weeks ago    Up 4 hours (healthy) 0.0.0.0:9000->9000/tcp, [::]:9000->9000/tcp, 0.0.0.0:9443->9443/tcp, [::]:9443->9443/tcp`                                                                                                                         

> `81fb4ff4ff2a   f91cd91a5383   "docker-entrypoint.s…"   2 weeks ago    Up 4 hours (healthy) 5432/tcp authentik-postgresql-1`

> `a642edd3ae5f   6f5542508b8b   "docker-entrypoint.s…"   2 weeks ago    Up 4 hours (healthy) 6379/tcp authentik-redis-1`                                                                                                                                                                                                                                             


6. Published Authentik Application using Cloudflare Tunnel

Access the dashboard using the URL https://dash.cloudflare.com, then log in using your registered account. Select the domain name that will be used as the publication for access to the IdP Authentik platform.

> <img width="797" height="269" alt="image" src="https://github.com/user-attachments/assets/d051ff31-fff9-43f9-8186-d02abd0bb410" />

Choose Access Menu, and choose the Launch Zero Trust option

> <img width="669" height="343" alt="image" src="https://github.com/user-attachments/assets/b50eec2c-e1bb-4e7a-8a98-2aea4ef430f4" />

Choose Networks menu, and choose Manage Tunnel option, then choose Create new cloudflared tunnel

> <img width="805" height="437" alt="image" src="https://github.com/user-attachments/assets/11f2f6ec-4e1e-4a1b-9014-8a77199230b1" />

Enter the name of the tunnel to be created, then select the docker environment to install the cloudflared tunnel on the origin server. Copy and save the docker command to perform the installation in the next step.

> <img width="614" height="424" alt="image" src="https://github.com/user-attachments/assets/47ec7311-2a08-49ee-9dfc-f0ba9d02f3ed" />

Select the Published application routes option to create a target domain to be published and map it to a docker container for authentic applications.

> <img width="689" height="198" alt="image" src="https://github.com/user-attachments/assets/cf68627f-a9db-4fec-99e3-1fe8cab6f3e5" />

In the Published application routes menu, fill in the specified subdomain, domain, type, and URL. Then select the Save option to save the configuration results.

> <img width="745" height="268" alt="image" src="https://github.com/user-attachments/assets/b4089d5e-77d1-465e-9b5b-178be86aa7ec" />

Before accessing the authentic application domain, configure the Cloudflare tunnel on the origin server located in the cloud hosting. To perform the installation process, use the copied docker command and then make a few modifications to create the name of the container to be run and so that it can run in the background system. This system will create two Cloudflare tunnel connectors to meet availability requirements.

> `docker run -d --name cloudflared-tunnel-primary cloudflare/cloudflared:latest tunnel run –token`

> `eyJhIjoiYjhjODA3OThkM2Q5ZGNmMzNiYzZjYjNkMzIwNmVmOWQiLCJ0IjoiZDVhZTI5Y2YtMzQ2Ni00ZGYwLTg3Y2UtYjU2MDY5MWU2N2NiIiwicyI6Ik5EbGlNRE5pWkdFdFltRmtaQzAwWlRneUxXSTNOamd0WlRjMk5UUXhZbU14WXpJMCJ9`

> `docker run -d --name cloudflared-tunnel-secondary cloudflare/cloudflared:latest tunnel run –token`

> `eyJhIjoiYjhjODA3OThkM2Q5ZGNmMzNiYzZjYjNkMzIwNmVmOWQiLCJ0IjoiZDVhZTI5Y2YtMzQ2Ni00ZGYwLTg3Y2UtYjU2MDY5MWU2N2NiIiwicyI6Ik5EbGlNRE5pWkdFdFltRmtaQzAwWlRneUxXSTNOamd0WlRjMk5UUXhZbU14WXpJMCJ9`

Ensure that the cloudflared tunnel connector is running properly using the command below:

> `root@wherchive-ubnt:~# docker ps | grep cloudflare`

> `aadc0d336199   cloudflare/cloudflared:latest "cloudflared --no-au…"   3 hours ago    Up 3 hours  cloudflared-tunnel-secondary`                                                                                                                                        

> `84176eb70995   cloudflare/cloudflared:latest  "cloudflared --no-au…"   3 hours ago   Up 3 hours  cloudflared-tunnel-primary`           

Then connect both cloudflared tunnels to the internal docker network on the authentic application. Use the command below:

> `root@wherchive-ubnt:~# docker network connect authentik_default cloudflared-tunnel-primary`

> `root@wherchive-ubnt:~# docker network connect authentik_default cloudflared-tunnel-secondary`

7. Authenticated access using the configured public domain auth.wherchive.my.id.

> <img width="811" height="457" alt="image" src="https://github.com/user-attachments/assets/883f90ee-35fa-4ae9-bacb-9e25cf60b6ab" />
                                                                                                                                 
## 2. Integrasi Cloudflare Zero Trust dengan Authentik

This section explains the integration process between Cloudflare Zero Trust and Authentik as a primary step in building an identity-based authentication system within the Zero Trust Network Access (ZTNA) architecture. The purpose of this integration is to ensure that every user accessing internal applications through Cloudflare must first pass identity verification via Authentik, so that all access is centrally controlled based on credentials, context, and predefined security policies.

Below are the detailed steps carried out to integrate the Cloudflare One platform with Authentik using an OAuth-based protocol.

### Configuration at Authentik