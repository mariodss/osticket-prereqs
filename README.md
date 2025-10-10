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
