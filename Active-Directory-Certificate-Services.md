<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Active Directory Certificate Services (AD CS) Lab</h1><h2> Overview</h2><p>This lab configures a full <strong>Public Key Infrastructure (PKI)</strong> in a Windows domain environment.<br>You will deploy:</p><ul><li><p>Enterprise Root CA (ad01)</p></li><li><p>Enterprise Subordinate CA (mgmt01)</p></li><li><p>Custom certificate template</p></li><li><p>Auto-enrollment via Group Policy</p></li><li><p>Windows Admin Center (WAC)</p></li></ul><hr><h2> Environment</h2>
Host | Role
-- | --
ad01 | Domain Controller + Root CA
mgmt01 | Subordinate CA + Management
wks01 | Client workstation

<hr><h1> PART 1 — Root CA (ad01)</h1><h2>Install AD CS</h2><pre><code>Server Manager → Add Roles → Active Directory Certificate Services
</code></pre><p>Select:</p><ul><li><p>Certification Authority</p></li></ul><hr><h2>Configure Root CA</h2><pre><code>Server Manager → Flag → Configure AD CS
</code></pre><p>Settings:</p><ul><li><p>Enterprise CA</p></li><li><p>Root CA</p></li><li><p>New Private Key</p></li><li><p>SHA512</p></li><li><p>4096 bit key</p></li><li><p>Validity: 7 years</p></li></ul><hr><h2>Verify Root CA</h2><pre><code>certsrv.msc
→ Right-click CA → Properties → View Certificate
</code></pre><hr><h2>Export Root Certificate</h2><pre><code>Details → Copy to File
→ DER encoded (.cer)
→ Save: C:\rootca.cer
</code></pre><hr><h1> PART 2 — Subordinate CA (mgmt01)</h1><h2>Install AD CS</h2><p>Select:</p><ul><li><p>Certification Authority</p></li><li><p>Web Enrollment</p></li></ul><hr><h2>Configure Sub CA</h2><p>Settings:</p><ul><li><p>Enterprise CA</p></li><li><p>Subordinate CA</p></li><li><p>New private key</p></li><li><p>SHA512 / 4096</p></li></ul><h3>Save request file:</h3><pre><code>C:\subca.req
</code></pre><hr><h1> PART 3 — Issue Sub CA Certificate (ad01)</h1><h2>Submit request</h2><pre><code>certsrv.msc
→ Right-click Root CA
→ All Tasks → Submit new request
→ Select subca.req
</code></pre><hr><h2>Issue certificate</h2><pre><code>Pending Requests → Right-click → Issue
</code></pre><hr><h2>Export certificate</h2><pre><code>Issued Certificates → Open cert
→ Copy to File → Base-64 (.cer)
→ Save: C:\subca.cer
</code></pre><hr><h1> PART 4 — Complete Sub CA (mgmt01)</h1><h2>Install issued certificate</h2><pre><code>certutil -installcert C:\subca.cer
</code></pre><h2>Start service</h2><pre><code>net start certsvc
</code></pre><h2>Verify</h2><pre><code>certsrv.msc → Properties → View Certificate
</code></pre><hr><h1> PART 5 — Create Certificate Template</h1><h2>Open template console</h2><pre><code>certsrv.msc
→ Certificate Templates → Manage
</code></pre><hr><h2>Duplicate template</h2><pre><code>Right-click "User" → Duplicate Template
</code></pre><h3>General tab:</h3><pre><code>Name: Champ Lab User
</code></pre><hr><h2>Subject Name tab</h2><pre><code>Build from Active Directory information
✔ Common Name
 NO email
</code></pre><hr><h2>Extensions tab</h2><p>Add:</p><pre><code>Smart Card Logon
</code></pre><hr><h2>Security tab</h2><p>Add:</p><pre><code>Authenticated Users
✔ Read
✔ Enroll
✔ Autoenroll
</code></pre><hr><h2>Issue template</h2><pre><code>Certification Authority
→ Certificate Templates
→ New → Certificate Template to Issue
→ Champ Lab User
</code></pre><hr><h1> PART 6 — Group Policy (Auto Enrollment)</h1><h2>Create GPO</h2><pre><code>Group Policy Management
→ New GPO: Champ Lab Users
</code></pre><hr><h2>Configure policy</h2><pre><code>User Configuration
→ Windows Settings
→ Security Settings
→ Public Key Policies
→ Certificate Services Client - Auto-Enrollment
</code></pre><p>Set:</p><pre><code>Enabled
✔ Renew expired
✔ Update pending
✔ Remove revoked
</code></pre><hr><h1> PART 7 — Apply + Verify (wks01)</h1><h2>Update policy</h2><pre><code>gpupdate /force
</code></pre><h2>Verify GPO</h2><pre><code>gpresult /r
</code></pre><hr><h2>Force enrollment</h2><pre><code>certutil -pulse
</code></pre><hr><h2>Verify certificate</h2><pre><code>mmc
→ Add Certificates (Current User)
→ Personal → Certificates
</code></pre><p>Should show:</p><ul><li><p>Champ Lab User</p></li><li><p>Smart Card Logon</p></li></ul><hr><h1> PART 8 — Manual Enrollment (if needed)</h1><pre><code>mmc → Certificates
→ Personal → All Tasks → Request New Certificate
→ Select "Champ Lab User"
→ Enroll
</code></pre><hr><h1> PART 9 — Windows Admin Center</h1><h2>Download</h2><p><a href="https://www.microsoft.com/en-us/evalcenter/download-windows-admin-center">https://www.microsoft.com/en-us/evalcenter/download-windows-admin-center</a></p><hr><h2>Install</h2><ul><li><p>Express setup</p></li><li><p>Self-signed cert</p></li><li><p>Disable updates</p></li></ul><hr><h2>Access</h2><pre><code>https://mgmt01
</code></pre><p>Login format:</p><pre><code>OWEN\owen.kelly-adm
</code></pre><hr><h2>Add servers</h2><ul><li><p>ad01</p></li><li><p>mgmt01</p></li><li><p>wks01</p></li></ul><hr><h2>Install extensions</h2><p>Install:</p><ul><li><p>Active Directory</p></li><li><p>DNS</p></li></ul><p>Remove:</p><ul><li><p>Azure</p></li><li><p>Cluster</p></li></ul><hr><h1> Deliverables Checklist</h1><h2>✔ Deliverable 1</h2><p>Root CA certificate screenshot</p><h2>✔ Deliverable 2</h2><p>Sub CA certificate screenshot</p><h2>✔ Deliverable 3</h2><p>gpresult showing GPO applied</p><h2>✔ Deliverable 4</h2><p>User certificate (Champ Lab User + Smart Card Logon)</p><h2>✔ Deliverable 5</h2><p>WAC showing 3 hosts</p><hr><h1> Common Issues + Fixes</h1><h2>Cert not appearing</h2><pre><code>certutil -pulse
</code></pre><h2>Wrong CA</h2><p>Use:</p><pre><code>Sub CA (mgmt01)
</code></pre><h2>Email error</h2><p>Remove email from template:</p><pre><code>Subject Name tab → NO email
</code></pre><h2>WAC login fails</h2><p>Use:</p><pre><code>OWEN\username
</code></pre><hr><h1> Final Result</h1><ul><li><p>Full PKI hierarchy</p></li><li><p>Working Sub CA</p></li><li><p>Auto-enrolled user certificates</p></li><li><p>Centralized management via WAC</p></li></ul><hr></body></html><!--EndFragment-->
</body>
</html>