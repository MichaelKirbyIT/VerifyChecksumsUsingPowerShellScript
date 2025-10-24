<h1>Verifying Checksums using cmd and sha256 hashing algorithm</h1>

<h2>Description</h2>
Verify Kali Linux VirtualBox .iso checksum using powershell script.<br />
<ul>
  <li>Matches Kali Linux VirtualBox image checksum on website with downloaded image.</li>
  <li>Compairs two hash values to verify integrity </li>
</ul>

<h2>Languages and Utilities Used</h2>

- <b>PowerShell, Command Prompt</b> 

<h2>Environments Used </h2>

- <b>Windows 11, PowerShell, cmd</b>

<h2>Program walk-through:</h2>

<h3>Part 1: Retrieve the expected hash value from vendor
</h3>

<p>When downloading the Kali Linux VirtualBox iso, there is a sum option. Sum refers to the checksum of the download in order to verify integrity.</p>

<img src="https://i.imgur.com/1M4Y2wL.png" height="80%" width="80%" alt="Kali Linux VirtualBox Sum"/>

<p>Notice in the bottom right has the option to view the sum (checksum) of the download</p>

<img src="https://i.imgur.com/kTH0Jjo.png" height="80%" width="80%" alt="Kali Linux VirtualBox Sum Value Image"/>

<p>SHA256sum means that if you run the download through a SHA256 hashing algorithm, you should get the same output as shown on their website. This allows you to verify that the file has not been tampered with or is corrupt.</p>

<img src="https://i.imgur.com/Z9sCCZk.png" height="80%" width="80%" alt="Kali Linux VirtualBox Sum Value"/>

<p>This is the checksum value provided on the Kali website. After downloading the Kali Linux VirtualBox image, run a hashing algorithm against the zip file and check to make sure it matches exactly with the sum provided on their website.</p>

<h3>Part 2: Verify downloaded image checksum with PowerShell
</h3>

<p>Use the command below to get the hash of the downloaded file, replace “path to your file” with the actual path to your file.</p>
<ul>
<li>Get-FileHash -Path "C:\path\to\your\file.zip" -Algorithm SHA256</li>
  <li>Note: You can right click the download file and select Copy as Path and paste it into the code (as shown in the image below).</li>
</ul>

<img src="https://i.imgur.com/O5GHs7q.png" height="80%" width="80%" alt="Kali Linux VirtualBox Sum Value"/>

<p>The path on my system is listed below.</p>
<ul>
<li>Get-FileHash -Path "C:\Users\User 1\Downloads\kali-linux-2025.3-virtualbox-amd64.7z" -Algorithm SHA256</li>
</ul>
<br />

<p>Enter that into PowerShell</p>

<img src="https://i.imgur.com/21chcUK.png" height="80%" width="80%" alt="PowerShell Download Image Hash"/>

<p>In this demonstration: notice that the hash is quite similar to the one provided on the Kali website.</p>

<h3>Part 3: Using a PowerShell script to automate the verifying process.
</h3>

<p>Below is a PowerShell script received from a chatgpt prompt. With a few added variables for reusability and comments to eliminate complexity.</p>

<img src="https://i.imgur.com/5THqeK2.png" height="80%" width="80%" alt="Check Hash PowerShell Script Image"/>

<p>Script Explanation:</p>
<ul>
  <li>Paste the file path into the filePath variable (right click the file on the system and copy path)</li>
  <li>fileHash converts that path to a SHA256 hash value</li>
  <li>expectedHash is the hash value received from the vendor</li>
  <li>The if statement compares the filePath hash to the expected hash value to verify integrity</li>
  <li>If the if statement fails, it will write integrity compromised and output the file hash that you downloaded and the expected hash from the vendor</li>
</ul>

<br />

<p>Use the & key followed by the full file path to the script to attempt to run the script, an authorized access error might occur if the execution permissions do not allow you to run scripts on the system.</p>


<img src="https://i.imgur.com/gVLdaJg.png" height="80%" width="80%" alt="Unauthorized Access While Running Script Error"/>

<p>Use Get-ExecutionPolicy to verify permissions to run scripts on this system, it came back as Restricted which does not allow any scripts.</p>

<img src="https://i.imgur.com/06NkULm.png" height="80%" width="80%" alt="Get-ExecutionPolicy - Restricted Image"/>

<p>Four Execution policy options</p>
<ul>
  <li>Restricted - No scripts</li>
  <li>Unrestricted - All scripts</li>
  <li>Remote signed - local scripts or remote scripts that have been signed</li>
  <li>All signed - all scripts must be signed</li>
</ul>

<br />

<p>Set the execution policy to remote signing to run a local script.</p>

<img src="https://i.imgur.com/ZHY4Uyp.png" height="80%" width="80%" alt="Set-ExecutionPolicy - RemoteSigned"/>

<p>Run the script again with the appropriate permissions.</p>
<ul>
  <li>& "C:\MyScripts\CheckHashPowerShell.ps1"</li>
</ul>

<img src="https://i.imgur.com/IxWX0sd.png" height="80%" width="80%" alt="Hash Checking Script Execute"/>

<p>The output shows the hashes match and the downloaded file is the intended file from the Kali Linux website.</p>

<br />

<p>To double check the code, change the hash of the expected hash to verify it is working. In this example, the last two characters of the expected hash to an “ai” and ran it again.</p>

<img src="https://i.imgur.com/fbSvchK.png" height="80%" width="80%" alt="Else statement Test"/>

<p>The script now verifies that the last two characters do not match, and a different error message saying the integrity compromised! Hashes do NOT match.</p>

<h3>Part 3: Running the PowerShell script with Command Prompt
</h3>

<p>Use the powershell.exe -File command followed by the full path to your script.</p>
<ul>
  <li>powershell.exe -File "C:\MyScripts\CheckHashPowerShell.ps1"</li>
</ul>

<img src="https://i.imgur.com/MHyS4Cd.png" height="80%" width="80%" alt="Run Script In Command Prompt"/>

<p>The output verifies that our hashes match and the script works in Command Prompt as well.</p>

<h3>Part 4: Changing the code to allow user inputs for automation (without sanitization)
</h3>

<p>Add inputs for file path and expected hash value</p>
<img src="https://i.imgur.com/EIikLTO.png" height="80%" width="80%" alt="PowerShell Hash Script With Input"/>

<p>Script explanation:<p>
<ul>
  <li>Code asks user for file path and expected hash as input</li>
  <li>Converts path input to hash</li>
  <li>The if statement compares the file path hash to the expected hash value to verify integrity</li>
  <li>If the if statement fails, it will write integrity compromised and output the file hash that you downloaded and the expected hash from the vendor</li>
</ul>

<br />

<p>Run the new script with the following command</p>
<ul>
  <li>& "C:\MyScripts\CheckHashPowerShellWithInput.ps1"</li>
</ul>

<img src="https://i.imgur.com/0bX83lw.png" height="80%" width="80%" alt="Hash Input Script Check"/>

<p>Check to make sure the else section of the if statement works by changing the expected hash.</p>

<img src="https://i.imgur.com/Pt4pubW.png" height="80%" width="80%" alt="Hash Input Script Else Check"/>

<h3>Summary</h3>

<p>In order to verify the integrity of a file, could be a application, update, backup image, you need to verify that the contents in the file are not corrupt or tampered with during transmission or storage. In this simple example, A PowerShell saved the file path and the expected hash value from the vendor. The variables were compared against eachother to make sure the hash values matched.</p>
