# Active Directory Lab

## Description
This project provides a step-by-step guide to building an Active Directory home lab with Oracle VM VirtualBox.

## Environments Used
* [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Microsoft Server 2019](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2019)
* [Windows 10](https://www.microsoft.com/en-us/software-download/windows10)

<sup>Make sure to download the files above ahead of time. Open "Media Creation Tool" to create the Win10 ISO file.<sup>

## Utilities Used
* Active Directory
* PowerShell
* CMD
# Network Diagram
<img width="1536" height="1024" alt="new diagram" src="https://github.com/user-attachments/assets/03457510-7575-4311-90a1-c83db0a4122d" />

## Create Domain Controller!
1. Open Oracle VirtualBox, click "new" and choose a name for your VM. "DC" was chosen for convenience. Select the location of the ISO-image along with the edition.
<img width="786" height="559" alt="Screenshot 2026-02-02 145657" src="https://github.com/user-attachments/assets/2536af15-820e-44b0-9c6b-3772828f28a5" />

2. Allocate enough hardware resources to your VM.
 <img width="786" height="559" alt="Screenshot 2026-02-02 150001" src="https://github.com/user-attachments/assets/3e8eb561-d9e3-4dfc-9cbf-4c3c4dfd04d9" />
<img width="786" height="559" alt="Screenshot 2026-02-02 150113" src="https://github.com/user-attachments/assets/39f461f1-123c-4200-92b2-3979455b2005" />

3. Continue the rest of the installation.
4. It’s helpful to enable copy/paste and drag/drop between your computer and the VM. You can do this by going to Settings and then the Advanced tab.
<img width="781" height="518" alt="Screenshot 2026-02-02 150152" src="https://github.com/user-attachments/assets/d1720586-16b3-4170-95e6-ffa0e941cc3c" />

5. Configure this DC with two network adapters: one for Internet access and one for the internal network. Additional network adapters can be added in the Network settings.
<img width="781" height="518" alt="Screenshot 2026-02-02 150219" src="https://github.com/user-attachments/assets/fb2bf65a-8dc7-4502-af45-d90348acfd40" />
<img width="781" height="518" alt="Screenshot 2026-02-02 150229" src="https://github.com/user-attachments/assets/8b335516-a5b1-4150-a473-688cd79ccd92" />

## Install Windows Server 2019!
1. Choose your language and time.
<img width="1025" height="853" alt="Screenshot 2026-02-02 150608" src="https://github.com/user-attachments/assets/77d568d2-9ff0-429c-8263-89a5f750548c" />

2. Choose "Windows Server 2019 Evaluation with Desktop Experience".
<img width="1025" height="853" alt="Screenshot 2026-02-02 150628" src="https://github.com/user-attachments/assets/a8ebe641-69fa-4b4a-94dc-cf6adf22fbb2" />

3. Continue, then choose "Custom" installation.
<img width="1025" height="853" alt="Screenshot 2026-02-02 150648" src="https://github.com/user-attachments/assets/d426fc9e-4fe4-4aa2-902f-a15bec68fff8" />

4. Choose storage for the installation.
<img width="1025" height="853" alt="Screenshot 2026-02-02 150652" src="https://github.com/user-attachments/assets/f92e8894-547f-4f87-8d71-3a01befde70e" />

5. Continue the installation process. It may take a while & restart during the process. Be patient and let it finish.

6.  Once it's done, setup a password for the Admin account.
<img width="683" height="272" alt="Screenshot 2026-02-02 150653" src="https://github.com/user-attachments/assets/fb13454f-505e-47ac-be2e-ae89fb8d4f0a" />

7. Logging in requires pressing Ctrl + Alt + Delete. Since this can be difficult in a virtual machine, use the top toolbar: Input → Keyboard → Insert Ctrl + Alt + Delete.

8. To enhance the overall user experience, including improved mouse behavior and display resizing, install the Guest Additions CD via the Devices menu in the upper-left corner of the VM window.

9. Using File Explorer, navigate to This PC and double-click VirtualBox Guest Additions.
<img width="960" height="1032" alt="Screenshot 2026-02-02 160545" src="https://github.com/user-attachments/assets/e3c83e31-c07d-490c-ad58-f56887fcf810" />

10. Launch Windows-Additions-amd64 and proceed through the installation wizard, selecting Next for each step. Once done, manually reboot the VM and restart it in VirtualBox.

## IP Addressing Setup!
1. Right click the Start icon, then choose System from the menu.

2. Rename this VM to DC so it's easier to identify.
<img width="757" height="643" alt="Screenshot 2026-02-02 161429" src="https://github.com/user-attachments/assets/08d957e9-5645-4d64-96c0-7f1e837d59b0" />

3. Go to Control Panel → Network and Internet → Network Connections. You should see two NICs (e.g., Ethernet 1, Ethernet 2). Let’s figure out which is for Internet and which is for the internal network.

4. Open Ethernet 1, click Details, and note the IPv4 DNS Server, which displays the router’s IP address. The presence of an IPv4 address and a standard subnet mask (255.255.255.0) indicates that this NIC is used for Internet connectivity.
<img width="1789" height="958" alt="Screenshot 2026-02-02 170203" src="https://github.com/user-attachments/assets/caba55a7-3d0d-49f0-b56f-78ead5730c63" />

5. Rename the NIC to "xINTERNET" for easier identification.

6. Rename the second NIC to something like _INTERNAL for easier identification.

7. To configure the Internal NIC, double-click it, select Internet Protocol Version 4 (TCP/IPv4), and assign the specified addresses.
<img width="1789" height="958" alt="Screenshot 2026-02-02 170203" src="https://github.com/user-attachments/assets/fcd72737-e2a7-44d4-a9fe-120990099e9f" />

8. Depending on the network architecture, IP addresses may vary. For this setup, assign the following to the Internal NIC:
* IP: 172.16.0.1
* Subnet: 255.255.255.0
* Default gateway: (leave blank)
* DNS: 127.0.0.1 (loopback; DC acts as its own DNS and serves connected clients)

## Install AD & DS!
* In this step, Active Directory and Domain Services will be installed. Active Directory Domain Services (AD DS) is a Microsoft technology designed to manage users, passwords, and network file access efficiently while maintaining security.

1. Go to the Server Manager

2. Open Add Roles and Features, and choose the server from the list (in this case, the only server is named DC).
<img width="1314" height="606" alt="Screenshot 2026-02-02 170550" src="https://github.com/user-attachments/assets/fa9c1b34-01fc-4151-9ecb-0922a2a4202c" />

3. Click the Active Directory Domain Services option.
<img width="1317" height="621" alt="Screenshot 2026-02-02 170649" src="https://github.com/user-attachments/assets/ced789fb-bd04-4866-bdcf-826ddff2339f" />

4. Continue and complete installation.

5. With Active Directory installed, the next step is to create the domain. Click the flag notification, then choose Promote this server to a domain controller.
<img width="1467" height="468" alt="Screenshot 2026-02-02 171417" src="https://github.com/user-attachments/assets/c234f4f3-e549-41b6-8c3a-ba1b53068fa1" />

6. Click the add a new forest option and provide your desired domain name.
<img width="762" height="556" alt="Screenshot 2026-02-02 174213" src="https://github.com/user-attachments/assets/f94b30db-2590-4012-8925-51a700b93440" />

7. Specify a password for Directory Services Restore Mode (DSRM), which will be required for any future restoration of Active Directory.
<img width="757" height="562" alt="Screenshot 2026-02-02 174229" src="https://github.com/user-attachments/assets/da72d5f1-534b-462a-b7da-8ed6f7874f38" />

8. Continue clicking Next until the Install button is displayed, then select Install. The installation may take several minutes, after which the server will restart automatically.

9. After the server restarts, log in and We will create a dedicated administrative account to use instead of the built-in Administrator account.

10. Open the Start menu, navigate to Windows Administrative Tools, and choose Active Directory Users and Computers.

11. Click your domain name → New → Organizational Unit.
<img width="749" height="523" alt="Screenshot 2026-02-02 180112" src="https://github.com/user-attachments/assets/3f335b49-e2d6-41b8-aba0-493d554780b8" />

12. Name the OU something like _ADMINS
<img width="749" height="519" alt="Screenshot 2026-02-02 180247" src="https://github.com/user-attachments/assets/a16cc6c6-c174-421d-a866-52a6621015cc" />

13. Create a new user under the OU that was just created.
<img width="753" height="530" alt="Screenshot 2026-02-02 180421" src="https://github.com/user-attachments/assets/dc3dcf4d-e8d7-4fa7-b6fe-e54a096ad9a5" />

14. Provide the First Name, Last Name, and User logon name. Administrative accounts typically follow a special naming convention, such as prefixing the username with “a-”.
<img width="752" height="528" alt="Screenshot 2026-02-02 180552" src="https://github.com/user-attachments/assets/6459da5a-f58b-40da-863a-e5e1cbc32a0f" />

15. Set a password and continue.
<img width="749" height="527" alt="Screenshot 2026-02-02 180622" src="https://github.com/user-attachments/assets/81a6728d-45c7-42a5-b7f0-cb7946600d86" />

16. To assign the user to the Domain Admins group, right-click the account, select Properties, navigate to Member Of, click Add, enter Domain Admins, click Check Names, and confirm by pressing OK.
<img width="1031" height="656" alt="Screenshot 2026-02-02 180834" src="https://github.com/user-attachments/assets/34e44ef9-6a5d-4fc0-973a-9ea50fe8bd26" />

17. After clicking Apply, ensure that the user has been added to the Domain Admins group, then select OK to finish.
<img width="784" height="651" alt="Screenshot 2026-02-02 180912" src="https://github.com/user-attachments/assets/702ca3fe-eb3f-4390-926c-0f387527986f" />

18. Sign out and Login as the new user.
<img width="1073" height="958" alt="Screenshot 2026-02-02 181156" src="https://github.com/user-attachments/assets/7be10226-bad2-4be1-8a51-257883044a60" />

## Install RAS/NAT
* The objective of this configuration is to enable clients on the internal virtual network to access the Internet through the Domain Controller (DC).

1. Go to the Server Manager in the start menu.

2. Open Add Roles and Features, proceed through the wizard until the Server Roles page, and then select Remote Access.
<img width="957" height="610" alt="Screenshot 2026-02-02 181311" src="https://github.com/user-attachments/assets/55bfca4c-3a10-4626-9c3a-850fd4a2c711" />

3. Click Routing
<img width="916" height="608" alt="Screenshot 2026-02-02 181350" src="https://github.com/user-attachments/assets/abb71443-4b68-4a5a-88f8-3f98cd69e1c2" />

4. After the installation finishes, close the window, then select Tools in the top-right corner and open Routing and Remote Access.
<img width="1459" height="717" alt="Screenshot 2026-02-02 181635" src="https://github.com/user-attachments/assets/6d97472d-62d6-4a3a-b52b-7f558c12c866" />

5. The Routing and Remote Access control panel will open. Right-click the server (DC) and choose Configure and Enable Routing and Remote Access.
<img width="839" height="589" alt="Screenshot 2026-02-02 181652" src="https://github.com/user-attachments/assets/57bc0eb9-18a1-4db2-b4dc-27924e1e20cd" />

6. Click Next, then choose Network Address Translation (NAT).
<img width="792" height="487" alt="Screenshot 2026-02-02 181708" src="https://github.com/user-attachments/assets/82c5527f-d0f8-4354-a0b2-90a58ab32b23" />

7. Choose the public interface (having named your NICs earlier helps) and click Next.
<img width="741" height="488" alt="Screenshot 2026-02-02 181745" src="https://github.com/user-attachments/assets/81e60efd-bbb5-4b46-9eb7-9e57b38815cf" />

8. The configuration is complete. The next step is to configure the DHCP server for the client VM.

## DHCP Setup!
* The DC will now distribute IP addresses automatically, enabling the client VM to access the Internet.

1. Open Add Roles and Features, proceed through the wizard by clicking Next, and select the DC server. On the Server Roles page, select DHCP Server, click Add Features, then continue with Next and click Install.
<img width="788" height="561" alt="Screenshot 2026-02-02 182145" src="https://github.com/user-attachments/assets/503fd6f0-ea35-45b8-9d64-c47dd59245d3" />

2. Once complete, click close.

3. Now navigate to tools and DHCP.
<img width="1661" height="703" alt="Screenshot 2026-02-02 182407" src="https://github.com/user-attachments/assets/cbc8ecb2-85bf-43ae-8bf9-fe0f231d17bf" />

4. To define the IP address range for clients, click IPv4 and choose New Scope.

5. Enter a descriptive name for the scope; using the IP range can make it easier to identify. Then click Next.
<img width="963" height="574" alt="Screenshot 2026-02-02 182514" src="https://github.com/user-attachments/assets/5d923d32-f01a-46b1-9cc9-c4f9df8f07bc" />

6. Configure the IP address scope according to the lab diagram. Set the subnet mask length to 24, allowing for 254 available hosts, then click Next.
<img width="920" height="544" alt="Screenshot 2026-02-02 182547" src="https://github.com/user-attachments/assets/83bde179-dc04-4aa4-94b6-8632372e93c4" />

7. Lease duration is how long an IP is assigned to a device. For a lab, it can be anything. In production, it depends on the environment. Set it and click Next.
<img width="913" height="503" alt="Screenshot 2026-02-02 182601" src="https://github.com/user-attachments/assets/e4e1eb66-7eba-4d52-b8c4-cae83af4151a" />

8. Click Configure Options, and proceed by selecting Next.
<img width="963" height="512" alt="Screenshot 2026-02-02 182614" src="https://github.com/user-attachments/assets/8ed1b1d8-6e26-4da2-bf7f-37ab5a3773f6" />

9. Enter the DC’s IP as the router, click Add → Next.
<img width="935" height="528" alt="Screenshot 2026-02-02 182634" src="https://github.com/user-attachments/assets/b0212b94-7edf-4552-88c9-45050df906b8" />

10. Ensure that the DC’s IP address appears in the list, then proceed by clicking Next.
<img width="875" height="471" alt="Screenshot 2026-02-03 002138" src="https://github.com/user-attachments/assets/330c0e4c-6696-4f08-a556-be6e33b4f1a7" />

11. Activate the scope and continue.
<img width="945" height="533" alt="Screenshot 2026-02-02 182930" src="https://github.com/user-attachments/assets/793d0d42-72b8-4440-b5ea-8a86cd9908b7" />

12. Authorize the DHCP server and refresh the domain to verify proper operation.
<img width="971" height="519" alt="Screenshot 2026-02-02 183026" src="https://github.com/user-attachments/assets/c33600a2-2806-46a4-9c0a-8dc13507ba4a" />
<img width="973" height="555" alt="Screenshot 2026-02-02 183044" src="https://github.com/user-attachments/assets/db33cde3-6835-4c83-8a6a-d9a1e37721a4" />

13. The setup is complete. The next step is to execute the PowerShell script to add roughly 1,000 users to Active Directory.

## Adding Users to AD with PowerShell Script!
* This PowerShell Script will add approximately 1k users to Active Directory.
* With Copy/Paste and Drag/Drop enabled, copy the PowerShell script from your computer into the DC VM.

1. Add your name to the names.txt file then save it.

2. Open Start → Windows PowerShell ISE, right-click More, and choose Run as Administrator.

3. Select Open from the top-left menu in PowerShell ISE. Locate the PowerShell script in the folder on the Desktop and open it.
<img width="1789" height="958" alt="Screenshot 2026-02-02 185140" src="https://github.com/user-attachments/assets/e784ff36-4e4b-4f56-88a5-cdc6cc70510c" />

4. Run Set-ExecutionPolicy Unrestricted in PowerShell and select Yes to All. This allows scripts to run in our lab environment.
<img width="1567" height="156" alt="Screenshot 2026-02-02 185429" src="https://github.com/user-attachments/assets/ae168e30-2d6c-4f13-9735-1f10e7f300d9" />

5. Go to the folder containing the PowerShell script.
<img width="583" height="16" alt="Screenshot 2026-02-02 194903" src="https://github.com/user-attachments/assets/49994449-1498-4c3c-9e8f-2b7ca96e8acc" />

6. Navigate to the folder containing the PowerShell script, and execute it by clicking Play on the PowerShell ISE toolbar.
<img width="1789" height="958" alt="Screenshot 2026-02-02 195007" src="https://github.com/user-attachments/assets/5c86a1f2-58b4-4578-a56f-1190acfd2197" />

7. Complete! Verify the accounts in Server Manager → Active Directory Users and Computers.

## Create VM 2 (Client 1)!
* The next step is to create a new virtual machine and configure it to connect to the private network.

1. Open Oracle VM VirtualBox, select New, enter CLIENT1 as the VM name, choose the correct version, and click Next to configure the hardware settings.
<img width="1622" height="812" alt="Screenshot 2026-02-02 200157" src="https://github.com/user-attachments/assets/f9e1d9ab-19ab-4781-975b-2cd9781e001e" />

2. After setting up the VM, right-click it, open Settings, navigate to the Network tab, and configure Adapter 1 to use Internal Network rather than the default NAT.
<img width="1622" height="812" alt="Screenshot 2026-02-02 200517" src="https://github.com/user-attachments/assets/19a7f7c2-571d-4e44-a7ff-2392934d9c96" />

3. Once done, start the VM.

4. Complete the installation and skip the product key.
<img width="638" height="479" alt="Screenshot 2026-02-02 200644" src="https://github.com/user-attachments/assets/b3188f6f-7935-4163-ad6f-1c9f4bddf2d3" />

5. Choose Windows 10 Pro then continue.
<img width="1026" height="854" alt="Screenshot 2026-02-02 200655" src="https://github.com/user-attachments/assets/28c99934-4fcb-4786-a062-3d46e28c9ca6" />

6. Wait for the installation to finish. Be patient!

7. Set your region and language, then select Continue with limited setup.
<img width="1026" height="854" alt="Screenshot 2026-02-02 201449" src="https://github.com/user-attachments/assets/20dfa4a1-ad1b-4875-9e45-f8d5d809bcfe" />

8. Provide a username and skip the password during setup.

9. It is recommended to disable all optional settings at this stage.

## Join Domain!
* With the VM operational, assign it an appropriate name and configure it to join the domain.

1. To rename the computer, right-click Start and select System.

2. Navigate down and select Rename this PC (Advanced).
<img width="799" height="624" alt="Screenshot 2026-02-02 204212" src="https://github.com/user-attachments/assets/0252683e-0608-46b8-acff-c2317cdf08cc" />

3. Select Change, provide the desired computer name, and configure the system to join the domain.
<img width="842" height="636" alt="Screenshot 2026-02-02 204341" src="https://github.com/user-attachments/assets/46fab62c-10ff-4ce5-bbd9-1a2dd8e5589f" />

4. Enter username and password.
<img width="877" height="461" alt="Screenshot 2026-02-02 204422" src="https://github.com/user-attachments/assets/cb8bee57-5348-4d1f-bf03-f07019513730" />

5. The PC has successfully joined the domain! Now, reboot the computer to apply the changes.
<img width="750" height="476" alt="Screenshot 2026-02-02 204646" src="https://github.com/user-attachments/assets/fe398a72-82fe-4604-ac9f-a2f606ad4bd9" />

## Credits
Special thanks to Josh Madakor for his excellent AD home lab tutorial on YouTube! [Video Here](https://youtu.be/MHsI8hJmggI?si=92T5RpU52GKvcAam)
