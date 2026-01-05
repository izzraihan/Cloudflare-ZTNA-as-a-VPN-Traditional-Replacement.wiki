# Welcome to the Cloudflare-ZTNA-as-a-VPN-Traditional-Replacement wiki!

This section describes the system configuration stages carried out during the implementation of the Zero Trust Network Access (ZTNA) architecture using Cloudflare One and the Authentik & GitHub Identity Provider (IdP). The configuration process was conducted incrementally, starting from user identity provisioning and component integration to the establishment of identity-based access control policies. Detailed explanations of each configuration stage are presented in the subsequent sections.

## A. Installing Cloudflared Tunnel & Authentik Configuration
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
                                                                                                                                 
## B. Integration Cloudflare Zero Trust with Authentik

This section explains the integration process between Cloudflare Zero Trust and Authentik as a primary step in building an identity-based authentication system within the Zero Trust Network Access (ZTNA) architecture. The purpose of this integration is to ensure that every user accessing internal applications through Cloudflare must first pass identity verification via Authentik, so that all access is centrally controlled based on credentials, context, and predefined security policies.

Below are the detailed steps carried out to integrate the Cloudflare One platform with Authentik using an OAuth-based protocol.

1. Accessing Authentik Dashboard
Access the Authentik dashboard and use the akadmin user account to perform the configuration.
> <img width="807" height="455" alt="image" src="https://github.com/user-attachments/assets/feae7beb-95b9-4409-bf1b-1f0a801c0d76" />

2. In Application Menu, choose provider option
> <img width="597" height="275" alt="image" src="https://github.com/user-attachments/assets/6023a75f-71ad-434c-8778-102f1222c339" />

3. Choose OAuth2/OpenID Provider protocol
> <img width="480" height="355" alt="image" src="https://github.com/user-attachments/assets/a4af2fb9-0d09-4f77-a616-389089ea222f" />

4. Fill in the required information for the Provider according to the needed details.
> <img width="568" height="437" alt="image" src="https://github.com/user-attachments/assets/259ab66c-b7e0-4a11-a6b4-e4d07233db22" />

> <img width="554" height="405" alt="image" src="https://github.com/user-attachments/assets/9d1c752d-ac5f-4964-9a31-429475f0c01e" />

> <img width="516" height="378" alt="image" src="https://github.com/user-attachments/assets/6c993a62-df7a-4e4b-9b3f-5f8837d4e806" />

5. In Application Menu, Choose Create Option
> <img width="702" height="199" alt="image" src="https://github.com/user-attachments/assets/fc58e49f-1f28-4be5-8e53-d678b832e162" />

6. Fill in the required information for the Application according to the needed details.
> <img width="515" height="405" alt="image" src="https://github.com/user-attachments/assets/09d0e3e2-76fe-4aea-904f-0fbede95c49f" />

7. For the next step is perform to configuration in the Cloudflare Platform. So, first one you must access to Cloudflare dashboard.
Access the dashboard using the URL https://dash.cloudflare.com, then log in using the account that has been registered.
> <img width="809" height="326" alt="image" src="https://github.com/user-attachments/assets/2f3ca5d3-fa79-4634-8aad-f58d693c0599" />

8. Select the domain that will be used for the Cloudflare Zero Trust platform.
> <img width="812" height="321" alt="image" src="https://github.com/user-attachments/assets/03253095-9722-4a7e-94ed-783a3247f010" />

9. Choose Access Menu
> <img width="804" height="433" alt="image" src="https://github.com/user-attachments/assets/84efb902-0cb5-4c35-9687-72169add5a2a" />

10. Launch Zero Trust platform on the Cloudflare dashboard
> <img width="804" height="434" alt="image" src="https://github.com/user-attachments/assets/26c62bc8-6151-4c3e-8a42-5892a9f0bda6" />

11. Choose Account that your use in the Cloudflare Zero Trust Platform
> <img width="496" height="271" alt="image" src="https://github.com/user-attachments/assets/e92b07ca-01e4-4fa2-876a-d83cf664475f" />

12. Choose Settings menu and Authentication option
> <img width="701" height="436" alt="image" src="https://github.com/user-attachments/assets/956e0082-2792-426b-acbb-fe6151c13abb" />

13. Choose New option
> <img width="573" height="406" alt="image" src="https://github.com/user-attachments/assets/1aae9063-7455-486f-bd87-12584c041383" />

14. Fill in the fields using the Provider data according to the Authentik IdP platform.
> <img width="811" height="436" alt="image" src="https://github.com/user-attachments/assets/45f9709b-2280-45c2-941b-90775d949f53" />

15. Select the Test option to validate authentication and authorization with the Authentik IdP platform.
> <img width="565" height="412" alt="image" src="https://github.com/user-attachments/assets/96e263a8-b464-48e0-941f-f47c864ff6d5" />

> <img width="810" height="421" alt="image" src="https://github.com/user-attachments/assets/adb9749e-c565-4171-85cf-8d9634def30e" />

> <img width="810" height="429" alt="image" src="https://github.com/user-attachments/assets/37fda769-2de5-4028-94fd-029530c5b0c3" />

> <img width="430" height="469" alt="image" src="https://github.com/user-attachments/assets/3dd3afd2-3666-4739-b81e-83b5901a8ed5" />

## C. Integration Cloudflare Zero Trust with GitHub OAuth
This section explains the integration process between Cloudflare One and GitHub as a backup Identity Provider (IdP) when the primary IdP is experiencing an outage. This integration allows users with verified GitHub accounts to log in to internal applications through the Open Authorization (OAuth 2.0) mechanism, ensuring authentication is secure, standardized, and directly linked to Cloudflare access policies. Below are the detailed steps performed to integrate the Cloudflare One platform with GitHub using an OAuth-based protocol:

1. In the Configuration GitHub Section, firstly you must access the GitHub platform.
> <img width="764" height="431" alt="image" src="https://github.com/user-attachments/assets/d7791e53-6972-4137-bb78-bd0435c79f08" />

2. Choose the Organizations menu
> <img width="754" height="392" alt="image" src="https://github.com/user-attachments/assets/4d61ec61-c735-4f71-b424-e8c823d8acf2" />

> <img width="655" height="286" alt="image" src="https://github.com/user-attachments/assets/644f8721-cc10-4b1f-9d33-5e53399cdebd" />

> <img width="647" height="162" alt="image" src="https://github.com/user-attachments/assets/5bfaac3b-fce8-4d71-b286-bd8623cd17bf" />

3. Choose the OAuth Apps, then select New OAuth Apps.
> <img width="645" height="226" alt="image" src="https://github.com/user-attachments/assets/7e8dee12-78ab-4879-9bd9-2bd23b396a94" />

4. Fill in the Homepage URL and Authorization Callback URL according to the values provided in Cloudflare.
> <img width="412" height="351" alt="image" src="https://github.com/user-attachments/assets/dbf6d3d6-05e5-485e-9d89-b3425bcf1d4d" />

> <img width="608" height="211" alt="image" src="https://github.com/user-attachments/assets/9185f5bb-0471-4c38-9586-714345f1c391" />

5. Next, we must open the Cloudflare platform to perform connecting OAuth Apps with Cloudflare Zero Trust. In settings menu, select Authentication option.
> <img width="762" height="412" alt="image" src="https://github.com/user-attachments/assets/4432e108-a938-4bf9-8eab-fcfc9d8656fe" />

6. Select Add New option.
> <img width="520" height="376" alt="image" src="https://github.com/user-attachments/assets/6ec01d3b-3940-429f-8267-ec88a7ffa93c" />

7. Fill in the fields according to the Provider data that has been configured on the GitHub IdP platform.
> <img width="760" height="408" alt="image" src="https://github.com/user-attachments/assets/eb2bd2d8-457d-4e24-b149-b978b8efe65b" />

8. Select Test option.
> <img width="547" height="395" alt="image" src="https://github.com/user-attachments/assets/022d3847-d6f2-4bd2-b805-88386f01ebd6" />

> <img width="297" height="460" alt="image" src="https://github.com/user-attachments/assets/22bf69cf-4b88-4fe2-aa7f-d1f515c41083" />

> <img width="287" height="257" alt="image" src="https://github.com/user-attachments/assets/b98c6fb9-8427-405d-ac64-6d9d11da131f" />

> <img width="407" height="367" alt="image" src="https://github.com/user-attachments/assets/dd385f96-c1e1-47a7-b690-f91af1d3b2e2" />

## D. Published Internal Application through Cloudflared Tunnel & DNS Proxied.
This section discusses the stages of publishing internal applications using Cloudflared Tunnel and DNS Proxied so they can be securely accessed through the Cloudflare network without exposing any public ports on the server. This configuration aims to hide the server’s real IP address while ensuring all user traffic is routed through an encrypted and verified path in line with Zero Trust principles. 

So, Below are the detailed steps carried out to configure Cloudflared Tunnel and DNS Proxied:

1. Choose Tunnel menu in the network section
> <img width="781" height="428" alt="image" src="https://github.com/user-attachments/assets/acde36d6-b695-457f-9e77-e3e21dcdce8c" />

2. In the Tunnels menu, select the Cloud Hosting - SG tunnel that was configured in the previous section.
> <img width="794" height="189" alt="image" src="https://github.com/user-attachments/assets/13e7a995-723c-4a57-8ebe-66b913c29b94" />

3. Select the Add a Published Application Route option.
> <img width="793" height="308" alt="image" src="https://github.com/user-attachments/assets/d1c614a9-7454-465b-a167-5f3dc1ad8a3c" />

4. In the Hostname & Service section, enter the details for each application that needs to be publicly accessible through the Zero Trust Network Access system. During this process, the system will automatically create a DNS Proxied configuration for the DNS record of each published application.
> <img width="790" height="352" alt="image" src="https://github.com/user-attachments/assets/58c29303-93a3-4661-b94f-fb82d35e369e" />

> <img width="793" height="348" alt="image" src="https://github.com/user-attachments/assets/c53dc513-a698-40fc-aea4-026cecb9602a" />

> <img width="796" height="357" alt="image" src="https://github.com/user-attachments/assets/0462052c-b9f9-4bca-a182-50ed3017dc60" />

5. DNS Proxied Record Verification
In the DNS menu, select Records option
> <img width="708" height="267" alt="image" src="https://github.com/user-attachments/assets/241fd4db-1b15-4965-ba18-480354e4c5d7" />

From the figure, it can be concluded that all three applications were successfully published through the DNS Proxied feature available on Cloudflare.

## E. Creating Cloudflare Access Policy
This section explains the process of creating access policies in Cloudflare One, which serve as the primary control layer in a Zero Trust system. Through these policies, every request to access internal applications is verified based on user identity, group membership, and other security attributes, ensuring that only legitimate and authorized users can access specific resources.

Next, user access to applications is classified based on Zero Trust principles. As a note, users whose email addresses are not explicitly granted authorization will not be able to access other applications. For more details, refer to the table below.

| Application    | Domain Name            | Login Method   | Allowed Email               |
|----------------|------------------------|----------------|-----------------------------|
| ERP Next       | erp.wherchive.my.id     | Authentik IdP  | binus.izaz@wherchive.my.id  |
| ERP Next       | erp.wherchive.my.id     | GitHub IdP     | izzraihan19@gmail.com       |
| GLPI           | itsm.wherchive.my.id    | Authentik IdP  | binus.richard@wherchive.my.id |
| GLPI           | itsm.wherchive.my.id    | GitHub IdP     | izzraihan19@gmail.com       |
| Actual Budget  | budget.wherchive.my.id  | Authentik IdP  | binus.john@wherchive.my.id  |
| Actual Budget  | budget.wherchive.my.id  | GitHub IdP     | izzraihan19@gmail.com       |

Below are the steps required to configure an Access Policy in Cloudflare: 

1. In Access menu, select Rule Groups, then Add Group.
> <img width="737" height="258" alt="image" src="https://github.com/user-attachments/assets/1b16ac4d-0e05-4d76-b5dd-1f1a18a58bb5" />

2. Fill in the required information to create a Rule Group.
The figure below shows the Rule Group for the user izzraihan19@gmail.com, which is used to authenticate via GitHub using the OAuth 2.0 protocol. The details that must be filled in are as follows:

> <img width="680" height="406" alt="image" src="https://github.com/user-attachments/assets/d55ce40e-f134-424d-885b-c875844a7694" />

Then, the figure below shows the Rule Group used to grant access to the user binus.izaz@wherchive.my.id, who authenticates via Authentik using the OAuth 2.0 protocol. The details that must be filled in are as follows:

> <img width="684" height="381" alt="image" src="https://github.com/user-attachments/assets/75de45f9-538b-43c2-8cc7-946b5275c682" />

The figure below shows the Rule Group used to grant access to the user binus.john@wherchive.my.id, who authenticates via Authentik using the OAuth 2.0 protocol. The details that must be filled in are as follows:

> <img width="675" height="373" alt="image" src="https://github.com/user-attachments/assets/90dc5258-8cb7-40c5-878b-cb91691843bf" />

The figure below shows the Rule Group used to grant access to the user binus.richard@wherchive.my.id, who authenticates via Authentik using the OAuth 2.0 protocol. The details that must be filled in are as follows:

> <img width="677" height="373" alt="image" src="https://github.com/user-attachments/assets/6d3eadb4-1e57-4156-b686-f3451efd8db6" />

3. Create Policies, to perform controlling the Rule Group
Access the Policies menu, then select Add a policy. Next, fill in the required information to create the access policy.
> <img width="790" height="239" alt="image" src="https://github.com/user-attachments/assets/9bf680e8-8f4d-4b3a-b738-e5b6c532d2b3" />

4. The figure below shows the policies designed to define access rules for the published applications. In this case, the policy will be created to control access to the Finance application via the Authentik IdP. The details that must be filled in are as follows:

| Field             | Value                          |
|------------------|--------------------------------|
| Policy name       | Finance – Allow Authentik IdP   |
| Action            | Allow                          |
| Session duration  | 12 hours                       |
| Rule Group        | Authentik IdP (John -Allowed)  |

> <img width="677" height="414" alt="image" src="https://github.com/user-attachments/assets/7ed02c4c-cdde-4167-9dd6-b0d3e3d4743a" />

The figure below shows the policies designed to define access rules for the published applications. In this case, a policy will be created to control access to the ITSM application via the Authentik IdP. The details that must be filled in are as follows:

| Field             | Value                           |
|------------------|---------------------------------|
| Policy name       | ITSM – Allow Authentik IdP       |
| Action            | Allow                           |
| Session duration  | 12 hours                        |
| Rule group        | Authentik IdP (Richard -Allowed)|

> <img width="678" height="413" alt="image" src="https://github.com/user-attachments/assets/914591f1-cf3c-41d7-a0c0-f82c46ad9dfe" />

The figure below shows the policies designed to define access rules for the published applications. In this case, a policy will be created to control access to the ERP application via the Authentik IdP. The details that must be filled in are as follows:

| Field             | Value                        |
|------------------|------------------------------|
| Policy name       | ERP – Allow Authentik IdP    |
| Action            | Allow                        |
| Session duration  | 12 hours                     |
| Rule group        | Authentik IdP (Izaz -Allowed)|

> <img width="735" height="480" alt="image" src="https://github.com/user-attachments/assets/f0db0a55-176d-4144-8ab7-e5dc7b26cb51" />

The figure below shows the policies designed to define access rules for the published applications. In this case, a policy will be created to control application access via the GitHub IdP. The details that must be filled in are as follows:

| Field             | Value                        |
|------------------|------------------------------|
| Policy name       | Allow GitHub IdP             |
| Action            | Allow                        |
| Session duration  | 24 hours                     |
| Rule group        | GitHub IdP                   |

> <img width="734" height="456" alt="image" src="https://github.com/user-attachments/assets/444f28b5-94d0-4c2d-b555-7bb7767b4922" />

4. Next, create Access Rules for the applications that have already been published.
In the Applications menu, select Add an application. This is done to apply the access policies that were created earlier to the domain name of the company’s internal application.

> <img width="783" height="233" alt="image" src="https://github.com/user-attachments/assets/036ea7e4-68d8-4a20-b77f-c4f4f46782e7" />

The figure below shows the configuration used to define the designed access policy for the itsm.wherchive.my.id application. The details that must be filled in are as follows:

| Field            | Value              |
|-----------------|--------------------|
| Application name | ITSM Application   |
| Session Duration | 12 hours           |
| Input method     | Default            |
| Subdomain        | itsm               |
| Domain           | wherchive.my.id    |

> <img width="748" height="388" alt="image" src="https://github.com/user-attachments/assets/05d52718-c53c-4030-89d7-86e1fd86a1af" />

Select Select existing policies, then use the policies that were created in the previous section. For the ITSM Application, two policies will be applied, namely:
-ITSM – Allow Authentik IdP 
-Allow GitHub IdP

> <img width="676" height="382" alt="image" src="https://github.com/user-attachments/assets/f4e25db4-bd9b-478c-be49-4151e2951843" />

Next, in the figure below, select the login method used to authenticate through the Identity Provider. The ITSM Application uses OpenID Connect – Authentik and the GitHub Hyperlink. Then select Save to store the latest configuration.

> <img width="506" height="302" alt="image" src="https://github.com/user-attachments/assets/bdd14740-7720-4f9e-ab04-b8679dd69849" />

The figure below shows the configuration used to define the designed access policy for the budget.wherchive.my.id application. The details that must be filled in are as follows:

| Field            | Value               |
|-----------------|---------------------|
| Application name | Finance Application |
| Session Duration | 12 hours            |
| Input method     | Default             |
| Subdomain        | budget              |
| Domain           | wherchive.my.id     |

> <img width="745" height="391" alt="image" src="https://github.com/user-attachments/assets/b0cd169e-a649-4419-8bc4-c0c7a328d089" />

Select Select existing policies, then use the policies that were created in the previous section. For the Finance Application, two policies will be applied, namely:

- Allow GitHub IdP
- Finance – Allow Authentik IdP

> <img width="674" height="380" alt="image" src="https://github.com/user-attachments/assets/8d8be6a1-9979-4360-aac1-fff076094626" />

Next, in the figure below, select the login method used to authenticate through the Identity Provider. The Finance Application uses OpenID Connect – Authentik and the GitHub Hyperlink. Then select Save to store the latest configuration.

> <img width="493" height="289" alt="image" src="https://github.com/user-attachments/assets/1e85c8ce-7e89-4481-9d28-b0ba9611d9f6" />

The figure below shows the configuration used to define the designed access policy for the erp.wherchive.my.id application. The details that must be filled in are as follows:

| Field            | Value            |
|-----------------|------------------|
| Application name | ERP Application  |
| Session Duration | 12 hours         |
| Input method     | Default          |
| Subdomain        | erp              |
| Domain           | wherchive.my.id  |

> <img width="742" height="391" alt="image" src="https://github.com/user-attachments/assets/f0cace90-7758-4c46-889f-ff25a0601b5e" />

Select Select existing policies, then use the policies that were created in the previous section. For the ERP Application, two policies will be applied, namely:

- Allow GitHub IdP
- ERP – Allow Authentik IdP

> <img width="677" height="382" alt="image" src="https://github.com/user-attachments/assets/9546242c-6aa4-41de-92a0-5c072fe0436a" />

Next, in Figure below, shows select the login method used to authenticate through the Identity Provider. The ERP Application uses OpenID Connect – Authentik and the GitHub Hyperlink. Then select Save to store the latest configuration.

> <img width="496" height="277" alt="image" src="https://github.com/user-attachments/assets/d62a57a6-cdc9-4721-bdf9-2089e2376613" />

## F. Enable Security Feature
This section outlines the steps to enable the security features available in Cloudflare, including protection against cyberattacks such as DDoS, bots, and web-based application exploits. Enabling these features aims to strengthen the system’s defense layers, ensure connection stability, and maintain service availability against various external network threats.

> <img width="536" height="408" alt="image" src="https://github.com/user-attachments/assets/f147e1e8-808a-4ba3-9087-8277832e6730" />

## G. Enable Full Strict Encryption Mode
This section explains the process of enabling Full (Strict) Encryption Mode in Cloudflare, which ensures that all communication between users, the Cloudflare network, and internal servers uses a valid SSL/TLS certificate. This configuration aims to maintain the confidentiality and integrity of data during transmission, preventing it from being intercepted or modified by third parties.

> <img width="626" height="314" alt="image" src="https://github.com/user-attachments/assets/ecfc5269-0aaf-44e4-8c91-078ed1b6f23f" />

## H. Enable Always Use HTTPS and SSL/TLS Minimum Version
This section discusses configuring the minimum SSL/TLS version used by the system to ensure that only modern and secure protocols are permitted for data communication. By restricting connections to TLS 1.3, this configuration helps prevent exposure to legacy cryptographic attacks and ensures compliance with current security standards.

It also explains the steps to enable the Always Use HTTPS feature in Cloudflare, which automatically redirects all HTTP requests to HTTPS. This feature is implemented to ensure every user connection is established over an encrypted channel and to reduce the risk of data theft or malicious content injection through insecure connections.

> <img width="623" height="519" alt="image" src="https://github.com/user-attachments/assets/d2a9559b-2361-492d-914a-6c8471fb73a1" />

> <img width="622" height="146" alt="image" src="https://github.com/user-attachments/assets/21a14a9d-b580-4219-bb14-c27d956f1eb7" />

> <img width="624" height="111" alt="image" src="https://github.com/user-attachments/assets/aba7f03c-249e-4823-8f9f-04a4d9485348" />

> <img width="624" height="170" alt="image" src="https://github.com/user-attachments/assets/5a9764de-a5d9-4cb5-a0ae-968f575425a6" />

> <img width="621" height="512" alt="image" src="https://github.com/user-attachments/assets/3a38c519-2816-4a10-9429-be6b81b3162b" />
