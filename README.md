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
<p>We need:</p>
<p>-PHP Manager for IIS (PHPManagerForIIS_V1.5.0.msi)</p>
<p>-Rewrite Module (rewrite_amd64_en-US.msi)</p>
<p>-VC_redist.x86.exe.</p>
<p>-MySQL 5.5.62 (mysql-5.5.62-win32.msi)</p>
<p>-PHP 7.3.8 (php-7.3.8-nts-Win32-VC15-x86.zip) </p>
<p>-HeidiSQL</p>
<p>-osTicket-v1.15.8.zip</p>

<h2>Installation Steps</h2>

<p>
<img width="1035" height="613" alt="image" src="https://github.com/user-attachments/assets/dd303c51-e962-47b3-95d9-3f02ffbae37b" />
</p>
 <p><b>1) </b> After you log in to your Microsoft Azure Account, go ahead and create a virtual machine that is going to be used to host the osTicket System.</p>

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
<b>2) </b>Using Remote Desktop, log in to your new virtual Machine.It will prompt you to enter your admin user name and password that you created in the previous step.
</p>
<br />

<p>
<img width="1276" height="684" alt="image" src="https://github.com/user-attachments/assets/66410793-c65b-462a-a249-6c65657219c5" />
</p>
<p>
<b>3) </b>Download this zip file within your virtual machine and extract it: https://drive.google.com/uc?export=download&id=1b3RBkXTLNGXbibeMuAynkfzdBC1NnqaD 
</p>
<br />

<p>
<img width="612" height="707" alt="image" src="https://github.com/user-attachments/assets/7fbfcd17-fb64-4739-b6f8-7ef40dea26aa" />

</p>
<p><b>4) </b>Enable IIS within Windows with CGI. To do this follow the following steps:</p>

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
<b>5) </b>From the “osTicket-Installation-Files” folder, install PHP Manager for IIS (PHPManagerForIIS_V1.5.0.msi)
</p>
<br />

<p>
<img width="302" height="237" alt="image" src="https://github.com/user-attachments/assets/85a7ddf6-ed37-435f-98f9-980c76641705" />
</p>
<p>
<b>6) </b>From the “osTicket-Installation-Files” folder install the Rewrite Module (rewrite_amd64_en-US.msi).
</p>
<br />

<p>
<img width="446" height="417" alt="image" src="https://github.com/user-attachments/assets/9bc8225f-d40e-47c9-9104-41887da6aad2" />
</p>
<p>
<b>7) </b>Create the directory C:\PHP.
</p>
<br />

<p>
<img width="414" height="309" alt="image" src="https://github.com/user-attachments/assets/8383ec86-7339-4d6d-93bb-02da82bd7d7a" />
</p>
<p>
<b>8) </b>From the “osTicket-Installation-Files” folder, unzip PHP 7.3.8 (php-7.3.8-nts-Win32-VC15-x86.zip) into the “C:\PHP” folder.
</p>
<br />

<p>
<img width="320" height="199" alt="image" src="https://github.com/user-attachments/assets/97995272-ae7d-4eca-a986-4a0d5261a584" />
</p>
<p>
<b>9) </b>From the “osTicket-Installation-Files” folder, install VC_redist.x86.exe.
</p>
<br />

<p>
<img width="325" height="258" alt="image" src="https://github.com/user-attachments/assets/c799097b-c72b-4dbd-94d2-bf332b1564e8" />
</p>
<p>
<b>10) </b>From the “osTicket-Installation-Files” folder, install MySQL 5.5.62 (mysql-5.5.62-win32.msi).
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
<b>11) </b>Open IIS as an Admin
</p>
<br />

<p>
<img width="620" height="551" alt="image" src="https://github.com/user-attachments/assets/8d872946-4d1c-48bb-8a2a-8e4c5435e19b" />
</p>
<p>
<b>12) </b>Register PHP from within IIS (PHP Manager -> C:\PHP\php-cgi.exe)
</p>
<br />


<p>
<img width="618" height="648" alt="image" src="https://github.com/user-attachments/assets/f1cb9a20-f154-4cac-a164-45e1c1b6d16e" />
</p>
<p>
<b>13) </b>Reload IIS (Open IIS, Stop and Start the server)
</p>
<br />

<p>
<img width="441" height="418" alt="image" src="https://github.com/user-attachments/assets/f662fd89-fe98-4ec1-b5ad-63bdb806a4ea" />
</p>
<p>
<img width="443" height="406" alt="image" src="https://github.com/user-attachments/assets/f263653e-e79d-420f-9f2c-32b0dee0b773" />
</p>
<p><b>14) </b>Install osTicket v1.15.8 </p>
<p></p>-From the “osTicket-Installation-Files” folder, unzip “osTicket-v1.15.8.zip” and copy the “upload” folder into “c:\inetpub\wwwroot”</p>
<p>-Within “c:\inetpub\wwwroot”, Rename “upload” to “osTicket”</p>

</p>
<br />

<p>
<img width="616" height="590" alt="image" src="https://github.com/user-attachments/assets/e667ed7c-9a1c-4128-885b-e16864f32f8b" />
</p>
<p>
<b>15) </b>Reload IIS (Open IIS, Stop and Start the server)
</p>
<br />

<p>
<img width="618" height="537" alt="image" src="https://github.com/user-attachments/assets/9428f0ca-5cc1-418e-bdb1-5595fc8a1e50" />
<img width="609" height="702" alt="image" src="https://github.com/user-attachments/assets/cdfe3e09-2c49-4315-8dd1-11d0d398a422" />
</p>
<p><b>16) </b>Go to sites -> Default -> osTicket</p>
<p>-On the right, click “Browse *:80”</p>
<br />

<p>
<img width="617" height="602" alt="image" src="https://github.com/user-attachments/assets/d95a2b23-5e07-4bad-aa97-e6d1f69efefb" />
<img width="348" height="563" alt="image" src="https://github.com/user-attachments/assets/f810c330-0d3d-4977-964f-0bbedc3bc660" />
</p>
<p><b>17) </b>Note that some extensions are not enabled</p>
<p>Go back to IIS, sites -> Default -> osTicket</p>
<p>Double-click PHP Manager</p>
<p>Click “Enable or disable an extension”</p>
<p>-Enable: php_imap.dll</p>
<p>-Enable: php_intl.dll</p>
<p>-Enable: php_opcache.dll</p>
<p>Refresh the osTicket site in your browser, observe the changes</p>

<br />

<p>
<img width="446" height="405" alt="image" src="https://github.com/user-attachments/assets/b4bc67ce-86d6-49c7-94a7-cc8a30647114" />
<img width="442" height="406" alt="image" src="https://github.com/user-attachments/assets/7041c9b8-1d81-4294-8509-d60d1b66cf90" />
</p>
<p><b>18) </b>Rename: ost-config.php</p>
<p>-From: C:\inetpub\wwwroot\osTicket\include\ost-sampleconfig.php</p>
<p>-To: C:\inetpub\wwwroot\osTicket\include\ost-config.php</p>
<br />

<p>
<img width="451" height="490" alt="image" src="https://github.com/user-attachments/assets/2174d17c-cf6a-410a-9078-43b596782618" />
<img width="511" height="322" alt="image" src="https://github.com/user-attachments/assets/435c3a93-c6e7-406f-b639-8efddba1ceda" />
<img width="604" height="391" alt="image" src="https://github.com/user-attachments/assets/7981ce53-1ce6-4ea7-91b6-798e4c224e19" />
</p>
<p><b>19) </b>Assign Permissions: ost-config.php</p>
<p>-Disable inheritance -> Remove All</p>
<p>-New Permissions -> Everyone -> All</p>


<br />


<p>
<img width="612" height="657" alt="image" src="https://github.com/user-attachments/assets/6269f307-d74c-4ab2-81d0-b05de83913e3" />
</p>
<p><b>20) </b>Continue Setting up osTicket in the browser (click Continue)</p>
<p>-Name Helpdesk</p>
<p>-Default email (receives email from customers)</p>

<br />

<p>
<img width="397" height="306" alt="image" src="https://github.com/user-attachments/assets/4d0fb6a6-97b3-4e1a-bf95-2ff2102cba57" />
<img width="460" height="308" alt="image" src="https://github.com/user-attachments/assets/60283c36-c7ae-45ed-98ca-0dd43e7ba12c" />
<img width="602" height="401" alt="image" src="https://github.com/user-attachments/assets/5eadd636-6c83-4cfb-9c8b-dc25323111bc" />
</p>
<p><b>21) </b>From the “osTicket-Installation-Files” folder, install HeidiSQL.</p>
<p>-Open Heidi SQL</p>
<p>-Create a new session, root/root</p>
<p>-Create a database called “osTicket”</p>

<br />

<p>
<img width="473" height="216" alt="image" src="https://github.com/user-attachments/assets/f6becd76-62a9-44b4-a8c9-6823bb05bbed" />
</p>
<p><b>22) </b>Continue Setting up osTicket in the browser</p>
<p>-MySQL Database: osTicket</p>
<p>-MySQL Username: root</p>
<p>-MySQL Password: root</p>
<p>Click “Install Now!”</p>

<br />

<p>
<img width="636" height="183" alt="image" src="https://github.com/user-attachments/assets/35406096-b56d-4354-b501-a3cefa47277c" />
<img width="555" height="324" alt="image" src="https://github.com/user-attachments/assets/3bb672cb-53b1-448e-ac03-e63393751cbf" />
</p>
<p><b>23) </b>Congratulations, hopefully it is installed with no errors!</p>
<p>-Browse to your help desk login page: http://localhost/osTicket/scp/login.php</p>
<p>-End Users osTicket URL: http://localhost/osTicket/ </p>

<br />
