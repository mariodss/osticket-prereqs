<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>List of Prerequisites</h2>

<h2>Installation Steps</h2>

<p>
<img width="1035" height="613" alt="image" src="https://github.com/user-attachments/assets/dd303c51-e962-47b3-95d9-3f02ffbae37b" />
</p>
 <p>After you log in to your Microsoft Azure Account, go ahead and create a virtual machine that is going to be used to host the osTicket System.</p>

  <p>You can create your virtual machine with the following specifications:</p>

  <p>- Resource Group: Create a new resource group called osTicket.</p>

  <p>- Virtual Machine Name: osticket-vm.</p>

  <p>- Region: (US) East US 2.</p>

  <p>- Image: Windows 10 Pro, version 22H2 - x64 Gen2.</p>

  <p>- Size: Standard_D2s_v3 - 2 vCPUs, 8 GiB memory.</p>

  <p>- Virtual Network/Subnet/IP: Automatically assigned.</p>
<br />

<p>
  <img width="402" height="236" alt="image" src="https://github.com/user-attachments/assets/32ae1485-eda3-4627-9df0-043d00bc3add" />
</p>
<p>
Using Remote Desktop, log in to your new virtual Machine.It will prompt you to enter your admin user name and password that you created in the previous step.
</p>
<br />

<p>
<img width="1276" height="684" alt="image" src="https://github.com/user-attachments/assets/66410793-c65b-462a-a249-6c65657219c5" />
</p>
<p>
Download this zip file within your virtual machine and extract it: https://drive.google.com/uc?export=download&id=1b3RBkXTLNGXbibeMuAynkfzdBC1NnqaD 
</p>
<br />

<p>
<img width="612" height="707" alt="image" src="https://github.com/user-attachments/assets/7fbfcd17-fb64-4739-b6f8-7ef40dea26aa" />

</p>
<p>Enable IIS within Windows with CGI. To do this follow the following steps:</p>

<p>- Go to Control Panel.</p>

<p>- Click on "Uninstall Program" under Programs.</p>

<p>- Click on "Turn Windows features on and off".</p>

<p>- Check the Internet Information Systems box.</p>

<p>- Expand IIS box -> expand World Web Services -> expand Application Development Features.</p>

<p>- Go to the web browser of your preference and type 127.0.0.1 which is a loopback address that lets us communicate with our own system.</p>
<br />

<p>
<img width="306" height="256" alt="image" src="https://github.com/user-attachments/assets/c4028015-d336-4356-8c8f-f0efb5312141" />
</p>
<p>
From the “osTicket-Installation-Files” folder, install PHP Manager for IIS (PHPManagerForIIS_V1.5.0.msi)
</p>
<br />

<p>
<img width="302" height="237" alt="image" src="https://github.com/user-attachments/assets/85a7ddf6-ed37-435f-98f9-980c76641705" />
</p>
<p>
From the “osTicket-Installation-Files” folder install the Rewrite Module (rewrite_amd64_en-US.msi).
</p>
<br />

<p>
<img width="446" height="417" alt="image" src="https://github.com/user-attachments/assets/9bc8225f-d40e-47c9-9104-41887da6aad2" />
</p>
<p>
Create the directory C:\PHP.
</p>
<br />

<p>
<img width="414" height="309" alt="image" src="https://github.com/user-attachments/assets/8383ec86-7339-4d6d-93bb-02da82bd7d7a" />
</p>
<p>
From the “osTicket-Installation-Files” folder, unzip PHP 7.3.8 (php-7.3.8-nts-Win32-VC15-x86.zip) into the “C:\PHP” folder.
</p>
<br />

<p>
<img width="320" height="199" alt="image" src="https://github.com/user-attachments/assets/97995272-ae7d-4eca-a986-4a0d5261a584" />
</p>
<p>
From the “osTicket-Installation-Files” folder, install VC_redist.x86.exe.
</p>
<br />

<p>
<img width="325" height="258" alt="image" src="https://github.com/user-attachments/assets/c799097b-c72b-4dbd-94d2-bf332b1564e8" />
</p>
<p>
From the “osTicket-Installation-Files” folder, install MySQL 5.5.62 (mysql-5.5.62-win32.msi).
<p>Typical Setup ->
Launch Configuration Wizard (after install) ->
Standard Configuration ->
Username: root
Password: root
</p>
</p>
<br />

<p>
<img width="621" height="716" alt="image" src="https://github.com/user-attachments/assets/e4478ea1-b40f-420f-8171-36978a87ed69" />
</p>
<p>
Open IIS as an Admin
</p>
<br />

<p>
<img width="620" height="551" alt="image" src="https://github.com/user-attachments/assets/8d872946-4d1c-48bb-8a2a-8e4c5435e19b" />
</p>
<p>
Register PHP from within IIS (PHP Manager -> C:\PHP\php-cgi.exe)
</p>
<br />


<p>
<img width="618" height="648" alt="image" src="https://github.com/user-attachments/assets/f1cb9a20-f154-4cac-a164-45e1c1b6d16e" />
</p>
<p>
Reload IIS (Open IIS, Stop and Start the server)
</p>
<br />

<p>
<img width="441" height="418" alt="image" src="https://github.com/user-attachments/assets/f662fd89-fe98-4ec1-b5ad-63bdb806a4ea" />
</p>
<p>
<img width="443" height="406" alt="image" src="https://github.com/user-attachments/assets/f263653e-e79d-420f-9f2c-32b0dee0b773" />
</p>
<p>Install osTicket v1.15.8 </p>
<p></p>-From the “osTicket-Installation-Files” folder, unzip “osTicket-v1.15.8.zip” and copy the “upload” folder into “c:\inetpub\wwwroot”</p>
<p>-Within “c:\inetpub\wwwroot”, Rename “upload” to “osTicket”</p>

</p>
<br />
