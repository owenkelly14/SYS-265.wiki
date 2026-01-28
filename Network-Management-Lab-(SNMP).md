<html>
<body>
<!--StartFragment--><h1 data-start="442" data-end="502">Network Management Lab – SNMP Configuration and Monitoring</h1>
<h2 data-start="504" data-end="515">Overview</h2>
<p data-start="517" data-end="828">In this lab, SNMP (Simple Network Management Protocol) services were configured on multiple hosts (<code data-start="616" data-end="622">fw01</code>, <code data-start="624" data-end="631">web01</code>, and <code data-start="637" data-end="643">ad01</code>) and queried from a centralized monitoring system (<code data-start="695" data-end="703">nmon01</code>). Packet capture was used to demonstrate that SNMPv2c community strings are transmitted in cleartext and can be intercepted.</p>
<hr data-start="830" data-end="833">
<h2 data-start="835" data-end="854">Network Topology</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Host | Role | IP Address
-- | -- | --
fw01 | Firewall (pfSense) | 10.0.5.2/24
mgmt01 | Management Workstation | 10.0.5.10/24
nmon01 | Network Monitoring Server | 10.0.5.11/24
ad01 | Active Directory / DNS | 10.0.5.5/24
web01 | Linux Web Server | 10.0.5.200/24
wks01 | Windows Workstation | 10.0.5.150/24

</div></div>
<hr data-start="1355" data-end="1358">
<h2 data-start="1360" data-end="1376">Prerequisites</h2>
<ul data-start="1378" data-end="1611">
<li data-start="1378" data-end="1466">
<p data-start="1380" data-end="1404"><code data-start="1380" data-end="1387">web01</code> configured with:</p>
<ul data-start="1407" data-end="1466">
<li data-start="1407" data-end="1435">
<p data-start="1409" data-end="1435">Static IP: <code data-start="1420" data-end="1435">10.0.5.200/24</code></p>
</li>
<li data-start="1438" data-end="1466">
<p data-start="1440" data-end="1466">Hostname: <code data-start="1450" data-end="1466">web01-yourname</code></p>
</li>
</ul>
</li>
<li data-start="1467" data-end="1514">
<p data-start="1469" data-end="1514">Active Directory functional and resolving DNS</p>
</li>
<li data-start="1515" data-end="1549">
<p data-start="1517" data-end="1549">All hosts resolvable by hostname</p>
</li>
<li data-start="1550" data-end="1611">
<p data-start="1552" data-end="1611">Administrative access to pfSense, MGMT01, and Linux systems</p>
</li>
</ul>
<hr data-start="1613" data-end="1616">
<h2 data-start="1618" data-end="1653">Configure SNMP on fw01 (pfSense)</h2>
<h3 data-start="1655" data-end="1678">Enable SNMP Service</h3>
<ol data-start="1680" data-end="1923">
<li data-start="1680" data-end="1718">
<p data-start="1683" data-end="1718">Log into the pfSense web interface.</p>
</li>
<li data-start="1719" data-end="1753">
<p data-start="1722" data-end="1753">Navigate to <strong data-start="1734" data-end="1753">Services → SNMP</strong></p>
</li>
<li data-start="1754" data-end="1779">
<p data-start="1757" data-end="1779">Enable <strong data-start="1764" data-end="1779">SNMP Daemon</strong></p>
</li>
<li data-start="1780" data-end="1896">
<p data-start="1783" data-end="1793">Configure:</p>
<ul data-start="1797" data-end="1896">
<li data-start="1797" data-end="1829">
<p data-start="1799" data-end="1829"><strong data-start="1799" data-end="1819">Community String</strong>: <code data-start="1821" data-end="1829">SYS265</code></p>
</li>
<li data-start="1833" data-end="1861">
<p data-start="1835" data-end="1861"><strong data-start="1835" data-end="1854">Bind Interfaces</strong>: <code data-start="1856" data-end="1861">LAN</code></p>
</li>
<li data-start="1865" data-end="1896">
<p data-start="1867" data-end="1896"><strong data-start="1867" data-end="1885">System Contact</strong>: your name</p>
</li>
</ul>
</li>
<li data-start="1897" data-end="1923">
<p data-start="1900" data-end="1923">Save and apply changes.</p>
</li>
</ol>
<h3 data-start="1925" data-end="1949">Restart SNMP Service</h3>
<p data-start="1951" data-end="2076">SNMP restarts automatically after applying changes.<br data-start="2002" data-end="2005">
To manually restart, disable SNMP, save, then re-enable and save again.</p>
<hr data-start="2078" data-end="2081">
<h2 data-start="2083" data-end="2102">Configure nmon01</h2>
<h3 data-start="2104" data-end="2134">Base Network Configuration</h3>
<ul data-start="2136" data-end="2293">
<li data-start="2136" data-end="2164">
<p data-start="2138" data-end="2164">IP Address: <code data-start="2150" data-end="2164">10.0.5.11/24</code></p>
</li>
<li data-start="2165" data-end="2189">
<p data-start="2167" data-end="2189">DNS Server: <code data-start="2179" data-end="2189">10.0.5.5</code></p>
</li>
<li data-start="2190" data-end="2217">
<p data-start="2192" data-end="2217">Search Domain: lab domain</p>
</li>
<li data-start="2218" data-end="2293">
<p data-start="2220" data-end="2229">Hostname:</p>
<pre class="overflow-visible! px-0!" data-start="2232" data-end="2293"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> hostnamectl set-hostname nmon01-yourname
</span></span></code></div></div></pre>
</li>
</ul>
<h3 data-start="2295" data-end="2322">User and Security Setup</h3>
<ul data-start="2324" data-end="2443">
<li data-start="2324" data-end="2350">
<p data-start="2326" data-end="2350">Create a named sudo user</p>
</li>
<li data-start="2351" data-end="2376">
<p data-start="2353" data-end="2376">Disable root SSH access</p>
</li>
<li data-start="2377" data-end="2443">
<p data-start="2379" data-end="2443">Manage system remotely from <code data-start="2407" data-end="2415">mgmt01</code> via PuTTY or PowerShell SSH</p>
</li>
</ul>
<hr data-start="2445" data-end="2448">
<h2 data-start="2450" data-end="2491">Install and Test SNMP Client on nmon01</h2>
<pre class="overflow-visible! px-0!" data-start="2493" data-end="2548"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> dnf install -y net-snmp net-snmp-utils
</span></span></code></div></div></pre>
<p data-start="2550" data-end="2573">Test SNMP against fw01:</p>
<pre class="overflow-visible! px-0!" data-start="2574" data-end="2628"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>nslookup fw01
snmpwalk -v2c -c SYS265 fw01
</span></span></code></div></div></pre>
<hr data-start="2630" data-end="2633">
<h3 data-start="2635" data-end="2656"><strong data-start="2639" data-end="2656">Deliverable 1</strong></h3>
<p data-start="2657" data-end="2733">Screenshot showing SNMP output from <code data-start="2693" data-end="2699">fw01</code>, including hostname verification.</p>
<hr data-start="2735" data-end="2738">
<h2 data-start="2740" data-end="2779">Install and Configure SNMPD on web01</h2>
<h3 data-start="2781" data-end="2804">Install SNMP Server</h3>
<pre class="overflow-visible! px-0!" data-start="2806" data-end="2861"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> dnf install -y net-snmp net-snmp-utils
</span></span></code></div></div></pre>
<h3 data-start="2863" data-end="2893">Replace SNMP Configuration</h3>
<p data-start="2895" data-end="2938">Backup and wipe the original configuration:</p>
<pre class="overflow-visible! px-0!" data-start="2939" data-end="3073"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> </span><span><span class="hljs-built_in">cp</span></span><span> /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak
</span><span><span class="hljs-built_in">sudo</span></span><span> </span><span><span class="hljs-built_in">truncate</span></span><span> -s 0 /etc/snmp/snmpd.conf
</span><span><span class="hljs-built_in">sudo</span></span><span> vi /etc/snmp/snmpd.conf
</span></span></code></div></div></pre>
<h3 data-start="3075" data-end="3126"><code data-start="3079" data-end="3101">/etc/snmp/snmpd.conf</code> (REQUIRED CONTENTS ONLY)</h3>
<pre class="overflow-visible! px-0!" data-start="3128" data-end="3277"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>com2sec myNetwork </span><span><span class="hljs-number">10.0</span></span><span><span class="hljs-number">.5</span></span><span><span class="hljs-number">.0</span></span><span>/</span><span><span class="hljs-number">24</span></span><span> SYS265
</span><span><span class="hljs-keyword">group</span></span><span> myROGroup v2c myNetwork
</span><span><span class="hljs-keyword">view</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span> included </span><span><span class="hljs-number">.1</span></span><span> </span><span><span class="hljs-number">80</span></span><span>
</span><span><span class="hljs-keyword">access</span></span><span> myROGroup "" </span><span><span class="hljs-keyword">any</span></span><span> noauth exact </span><span><span class="hljs-keyword">all</span></span><span> </span><span><span class="hljs-keyword">none</span></span><span> </span><span><span class="hljs-keyword">none</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3279" data-end="3282">
<h3 data-start="3284" data-end="3310">Enable and Start SNMPD</h3>
<pre class="overflow-visible! px-0!" data-start="3312" data-end="3357"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> systemctl </span><span><span class="hljs-built_in">enable</span></span><span> --now snmpd
</span></span></code></div></div></pre>
<p data-start="3359" data-end="3373">Verify status:</p>
<pre class="overflow-visible! px-0!" data-start="3374" data-end="3413"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> systemctl status snmpd
</span></span></code></div></div></pre>
<hr data-start="3415" data-end="3418">
<h3 data-start="3420" data-end="3451">Allow SNMP Through Firewall</h3>
<pre class="overflow-visible! px-0!" data-start="3453" data-end="3540"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> firewall-cmd --add-service=snmp --permanent
</span><span><span class="hljs-built_in">sudo</span></span><span> firewall-cmd --reload
</span></span></code></div></div></pre>
<hr data-start="3542" data-end="3545">
<h2 data-start="3547" data-end="3573">Query web01 from nmon01</h2>
<pre class="overflow-visible! px-0!" data-start="3575" data-end="3616"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>snmpwalk -v2c -c SYS265 web01
</span></span></code></div></div></pre>
<hr data-start="3618" data-end="3621">
<h3 data-start="3623" data-end="3644"><strong data-start="3627" data-end="3644">Deliverable 2</strong></h3>
<p data-start="3645" data-end="3695">Output of the SNMP query from <code data-start="3675" data-end="3683">nmon01</code> to <code data-start="3687" data-end="3694">web01</code>.</p>
<hr data-start="3697" data-end="3700">
<h2 data-start="3702" data-end="3733">Install SNMP Service on AD01</h2>
<h3 data-start="3735" data-end="3773">Using Server Manager (from MGMT01)</h3>
<ol data-start="3775" data-end="3928">
<li data-start="3775" data-end="3801">
<p data-start="3778" data-end="3801">Open <strong data-start="3783" data-end="3801">Server Manager</strong></p>
</li>
<li data-start="3802" data-end="3827">
<p data-start="3805" data-end="3827">Add Roles and Features</p>
</li>
<li data-start="3828" data-end="3850">
<p data-start="3831" data-end="3850">Select <strong data-start="3838" data-end="3850">Features</strong></p>
</li>
<li data-start="3851" data-end="3903">
<p data-start="3854" data-end="3862">Install:</p>
<ul data-start="3866" data-end="3903">
<li data-start="3866" data-end="3880">
<p data-start="3868" data-end="3880">SNMP Service</p>
</li>
<li data-start="3884" data-end="3903">
<p data-start="3886" data-end="3903">SNMP WMI Provider</p>
</li>
</ul>
</li>
<li data-start="3904" data-end="3928">
<p data-start="3907" data-end="3928">Complete installation</p>
</li>
</ol>
<hr data-start="3930" data-end="3933">
<h2 data-start="3935" data-end="3966">Install SNMP Tools on MGMT01</h2>
<ol data-start="3968" data-end="4067">
<li data-start="3968" data-end="3994">
<p data-start="3971" data-end="3994">Open <strong data-start="3976" data-end="3994">Server Manager</strong></p>
</li>
<li data-start="3995" data-end="4020">
<p data-start="3998" data-end="4020">Add Roles and Features</p>
</li>
<li data-start="4021" data-end="4056">
<p data-start="4024" data-end="4056">Enable <strong data-start="4031" data-end="4045">SNMP Tools</strong> under RSAT</p>
</li>
<li data-start="4057" data-end="4067">
<p data-start="4060" data-end="4067">Install</p>
</li>
</ol>
<hr data-start="4069" data-end="4072">
<h2 data-start="4074" data-end="4109">Enable Remote Management on AD01</h2>
<p data-start="4111" data-end="4153">From MGMT01 (PowerShell as Administrator):</p>
<pre class="overflow-visible! px-0!" data-start="4155" data-end="4275"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-powershell"><span><span><span class="hljs-built_in">Enter-PSSession</span></span><span> ad01
</span><span><span class="hljs-built_in">Enable-NetFirewallRule</span></span><span> </span><span><span class="hljs-literal">-DisplayGroup</span></span><span> </span><span><span class="hljs-string">"Remote Event Log Management"</span></span><span>
</span><span><span class="hljs-built_in">Exit-PSSession</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4277" data-end="4334">Remote Computer Management should now function correctly.</p>
<hr data-start="4336" data-end="4339">
<h2 data-start="4341" data-end="4375">Configure SNMP Security on AD01</h2>
<ol data-start="4377" data-end="4569">
<li data-start="4377" data-end="4397">
<p data-start="4380" data-end="4397">Open <strong data-start="4385" data-end="4397">Services</strong></p>
</li>
<li data-start="4398" data-end="4435">
<p data-start="4401" data-end="4435">Open <strong data-start="4406" data-end="4435">SNMP Service → Properties</strong></p>
</li>
<li data-start="4436" data-end="4552">
<p data-start="4439" data-end="4452">Security tab:</p>
<ul data-start="4456" data-end="4552">
<li data-start="4456" data-end="4500">
<p data-start="4458" data-end="4500">Add community string: <code data-start="4480" data-end="4488">SYS265</code> (READ ONLY)</p>
</li>
<li data-start="4504" data-end="4552">
<p data-start="4506" data-end="4552">Accept SNMP packets from: <code data-start="4532" data-end="4552">nmon01 (10.0.5.11)</code></p>
</li>
</ul>
</li>
<li data-start="4553" data-end="4569">
<p data-start="4556" data-end="4569">Apply changes</p>
</li>
</ol>
<p data-start="4571" data-end="4592">Restart SNMP service:</p>
<pre class="overflow-visible! px-0!" data-start="4593" data-end="4631"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-powershell"><span><span><span class="hljs-built_in">Restart-Service</span></span><span> SNMP
</span></span></code></div></div></pre>
<hr data-start="4633" data-end="4636">
<h2 data-start="4638" data-end="4663">Query AD01 from nmon01</h2>
<pre class="overflow-visible! px-0!" data-start="4665" data-end="4713"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>snmpwalk -v2c -c SYS265 ad01 | </span><span><span class="hljs-built_in">wc</span></span><span> -l
</span></span></code></div></div></pre>
<p data-start="4715" data-end="4737">(11843 lines returned)</p>
<hr data-start="4739" data-end="4742">
<h3 data-start="4744" data-end="4765"><strong data-start="4748" data-end="4765">Deliverable 3</strong></h3>
<p data-start="4766" data-end="4812">Output showing SNMP system values from <code data-start="4805" data-end="4811">ad01</code>.</p>
<hr data-start="4814" data-end="4817">
<h2 data-start="4819" data-end="4871">Capture SNMP Traffic (Cleartext Community String)</h2>
<h3 data-start="4873" data-end="4885">On web01</h3>
<pre class="overflow-visible! px-0!" data-start="4887" data-end="4946"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> tcpdump -i ens18 udp port 161 -vv -A -c 10
</span></span></code></div></div></pre>
<h3 data-start="4948" data-end="4961">On nmon01</h3>
<pre class="overflow-visible! px-0!" data-start="4963" data-end="5004"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>snmpwalk -v2c -c SYS265 web01
</span></span></code></div></div></pre>
<hr data-start="5006" data-end="5009">
<h3 data-start="5011" data-end="5032"><strong data-start="5015" data-end="5032">Deliverable 4</strong></h3>
<p data-start="5033" data-end="5127">Screenshot showing the <strong data-start="5056" data-end="5066">SYS265</strong> community string visible in cleartext within tcpdump output.</p>
<hr data-start="5129" data-end="5132">
<h2 data-start="5134" data-end="5167">Tech Journal – SNMP Reflection</h2>
<h3 data-start="5169" data-end="5195">SNMP Community Strings</h3>
<p data-start="5196" data-end="5340">SNMPv2c uses plaintext community strings for authentication. These strings can be captured by anyone with packet-sniffing access to the network.</p>
<h3 data-start="5342" data-end="5365">SNMP Access Control</h3>
<p data-start="5366" data-end="5508">Using <code data-start="5372" data-end="5381">com2sec</code>, <code data-start="5383" data-end="5390">group</code>, <code data-start="5392" data-end="5398">view</code>, and <code data-start="5404" data-end="5412">access</code> provides granular control over which networks can query SNMP data and what OIDs are accessible.</p>
<h3 data-start="5510" data-end="5535">Security Implications</h3>
<p data-start="5536" data-end="5674">This lab demonstrates why SNMPv2c is insecure and why SNMPv3 or encrypted management protocols are recommended in production environments.</p><!--EndFragment-->
</body>
</html>