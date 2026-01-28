<html>
<body>
<!--StartFragment--><h1 data-start="260" data-end="320">Network Management Lab – SNMP Configuration and Monitoring</h1>
<h2 data-start="322" data-end="333">Overview</h2>
<p data-start="335" data-end="688">In this lab, SNMP (Simple Network Management Protocol) services were configured on multiple hosts (<code data-start="434" data-end="440">fw01</code>, <code data-start="442" data-end="449">web01</code>, and <code data-start="455" data-end="461">ad01</code>) and queried from a centralized monitoring system (<code data-start="513" data-end="521">nmon01</code>). Packet capture was used to demonstrate that SNMPv2c community strings are transmitted in cleartext and can be intercepted by anyone with access to the network path.</p>
<hr data-start="690" data-end="693">
<h2 data-start="695" data-end="714">Network Topology</h2>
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
<hr data-start="1215" data-end="1218">
<h2 data-start="1220" data-end="1236">Prerequisites</h2>
<ul data-start="1238" data-end="1473">
<li data-start="1238" data-end="1326">
<p data-start="1240" data-end="1264"><code data-start="1240" data-end="1247">web01</code> configured with:</p>
<ul data-start="1267" data-end="1326">
<li data-start="1267" data-end="1295">
<p data-start="1269" data-end="1295">Static IP: <code data-start="1280" data-end="1295">10.0.5.200/24</code></p>
</li>
<li data-start="1298" data-end="1326">
<p data-start="1300" data-end="1326">Hostname: <code data-start="1310" data-end="1326">web01-yourname</code></p>
</li>
</ul>
</li>
<li data-start="1327" data-end="1367">
<p data-start="1329" data-end="1367">Active Directory functioning correctly</p>
</li>
<li data-start="1368" data-end="1411">
<p data-start="1370" data-end="1411">DNS name resolution working for all hosts</p>
</li>
<li data-start="1412" data-end="1473">
<p data-start="1414" data-end="1473">Administrative access to pfSense, MGMT01, and Linux systems</p>
</li>
</ul>
<hr data-start="1475" data-end="1478">
<h2 data-start="1480" data-end="1515">Configure SNMP on fw01 (pfSense)</h2>
<h3 data-start="1517" data-end="1540">Enable SNMP Service</h3>
<ol data-start="1542" data-end="1785">
<li data-start="1542" data-end="1580">
<p data-start="1545" data-end="1580">Log into the pfSense web interface.</p>
</li>
<li data-start="1581" data-end="1615">
<p data-start="1584" data-end="1615">Navigate to <strong data-start="1596" data-end="1615">Services → SNMP</strong></p>
</li>
<li data-start="1616" data-end="1641">
<p data-start="1619" data-end="1641">Enable <strong data-start="1626" data-end="1641">SNMP Daemon</strong></p>
</li>
<li data-start="1642" data-end="1758">
<p data-start="1645" data-end="1655">Configure:</p>
<ul data-start="1659" data-end="1758">
<li data-start="1659" data-end="1691">
<p data-start="1661" data-end="1691"><strong data-start="1661" data-end="1681">Community String</strong>: <code data-start="1683" data-end="1691">SYS265</code></p>
</li>
<li data-start="1695" data-end="1723">
<p data-start="1697" data-end="1723"><strong data-start="1697" data-end="1716">Bind Interfaces</strong>: <code data-start="1718" data-end="1723">LAN</code></p>
</li>
<li data-start="1727" data-end="1758">
<p data-start="1729" data-end="1758"><strong data-start="1729" data-end="1747">System Contact</strong>: your name</p>
</li>
</ul>
</li>
<li data-start="1759" data-end="1785">
<p data-start="1762" data-end="1785">Save and apply changes.</p>
</li>
</ol>
<h3 data-start="1787" data-end="1811">Restart SNMP Service</h3>
<p data-start="1813" data-end="1950">SNMP restarts automatically after applying changes.<br data-start="1864" data-end="1867">
To manually restart the service, disable SNMP, save, then re-enable and save again.</p>
<hr data-start="1952" data-end="1955">
<h2 data-start="1957" data-end="1976">Configure nmon01</h2>
<h3 data-start="1978" data-end="2008">Base Network Configuration</h3>
<ul data-start="2010" data-end="2182">
<li data-start="2010" data-end="2038">
<p data-start="2012" data-end="2038">IP Address: <code data-start="2024" data-end="2038">10.0.5.11/24</code></p>
</li>
<li data-start="2039" data-end="2063">
<p data-start="2041" data-end="2063">DNS Server: <code data-start="2053" data-end="2063">10.0.5.5</code></p>
</li>
<li data-start="2064" data-end="2097">
<p data-start="2066" data-end="2097">Domain search suffix configured</p>
</li>
<li data-start="2098" data-end="2182">
<p data-start="2100" data-end="2118">Hostname set with:</p>
<pre class="overflow-visible! px-0!" data-start="2121" data-end="2182"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> hostnamectl set-hostname nmon01-yourname
</span></span></code></div></div></pre>
</li>
</ul>
<h3 data-start="2184" data-end="2219">User and Security Configuration</h3>
<ul data-start="2221" data-end="2346">
<li data-start="2221" data-end="2247">
<p data-start="2223" data-end="2247">Create a named sudo user</p>
</li>
<li data-start="2248" data-end="2273">
<p data-start="2250" data-end="2273">Disable root SSH access</p>
</li>
<li data-start="2274" data-end="2346">
<p data-start="2276" data-end="2346">Manage the system remotely from <code data-start="2308" data-end="2316">mgmt01</code> using PuTTY or PowerShell SSH</p>
</li>
</ul>
<hr data-start="2348" data-end="2351">
<h2 data-start="2353" data-end="2394">Install and Test SNMP Client on nmon01</h2>
<pre class="overflow-visible! px-0!" data-start="2396" data-end="2451"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> dnf install -y net-snmp net-snmp-utils
</span></span></code></div></div></pre>
<p data-start="2453" data-end="2490">Verify name resolution and test SNMP:</p>
<pre class="overflow-visible! px-0!" data-start="2491" data-end="2545"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>nslookup fw01
snmpwalk -v2c -c SYS265 fw01
</span></span></code></div></div></pre>
<hr data-start="2547" data-end="2550">
<h2 data-start="2552" data-end="2591">Install and Configure SNMPD on web01</h2>
<h3 data-start="2593" data-end="2616">Install SNMP Server</h3>
<pre class="overflow-visible! px-0!" data-start="2618" data-end="2673"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> dnf install -y net-snmp net-snmp-utils
</span></span></code></div></div></pre>
<h3 data-start="2675" data-end="2705">Replace SNMP Configuration</h3>
<p data-start="2707" data-end="2750">Backup and wipe the original configuration:</p>
<pre class="overflow-visible! px-0!" data-start="2751" data-end="2885"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> </span><span><span class="hljs-built_in">cp</span></span><span> /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak
</span><span><span class="hljs-built_in">sudo</span></span><span> </span><span><span class="hljs-built_in">truncate</span></span><span> -s 0 /etc/snmp/snmpd.conf
</span><span><span class="hljs-built_in">sudo</span></span><span> vi /etc/snmp/snmpd.conf
</span></span></code></div></div></pre>
<h3 data-start="2887" data-end="2932"><code data-start="2891" data-end="2913">/etc/snmp/snmpd.conf</code> (ONLY these lines)</h3>
<pre class="overflow-visible! px-0!" data-start="2934" data-end="3083"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>com2sec myNetwork </span><span><span class="hljs-number">10.0</span></span><span><span class="hljs-number">.5</span></span><span><span class="hljs-number">.0</span></span><span>/</span><span><span class="hljs-number">24</span></span><span> SYS265
</span><span><span class="hljs-keyword">group</span></span><span> myROGroup v2c myNetwork
</span><span><span class="hljs-keyword">view</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span> included </span><span><span class="hljs-number">.1</span></span><span> </span><span><span class="hljs-number">80</span></span><span>
</span><span><span class="hljs-keyword">access</span></span><span> myROGroup "" </span><span><span class="hljs-keyword">any</span></span><span> noauth exact </span><span><span class="hljs-keyword">all</span></span><span> </span><span><span class="hljs-keyword">none</span></span><span> </span><span><span class="hljs-keyword">none</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3085" data-end="3088">
<h3 data-start="3090" data-end="3116">Enable and Start SNMPD</h3>
<pre class="overflow-visible! px-0!" data-start="3118" data-end="3163"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> systemctl </span><span><span class="hljs-built_in">enable</span></span><span> --now snmpd
</span></span></code></div></div></pre>
<p data-start="3165" data-end="3187">Verify service status:</p>
<pre class="overflow-visible! px-0!" data-start="3188" data-end="3227"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> systemctl status snmpd
</span></span></code></div></div></pre>
<hr data-start="3229" data-end="3232">
<h3 data-start="3234" data-end="3269">Allow SNMP Through the Firewall</h3>
<pre class="overflow-visible! px-0!" data-start="3271" data-end="3358"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> firewall-cmd --add-service=snmp --permanent
</span><span><span class="hljs-built_in">sudo</span></span><span> firewall-cmd --reload
</span></span></code></div></div></pre>
<hr data-start="3360" data-end="3363">
<h2 data-start="3365" data-end="3391">Query web01 from nmon01</h2>
<pre class="overflow-visible! px-0!" data-start="3393" data-end="3434"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>snmpwalk -v2c -c SYS265 web01
</span></span></code></div></div></pre>
<hr data-start="3436" data-end="3439">
<h2 data-start="3441" data-end="3472">Install SNMP Service on AD01</h2>
<h3 data-start="3474" data-end="3510">Using Server Manager from MGMT01</h3>
<ol data-start="3512" data-end="3685">
<li data-start="3512" data-end="3538">
<p data-start="3515" data-end="3538">Open <strong data-start="3520" data-end="3538">Server Manager</strong></p>
</li>
<li data-start="3539" data-end="3575">
<p data-start="3542" data-end="3575">Select <strong data-start="3549" data-end="3575">Add Roles and Features</strong></p>
</li>
<li data-start="3576" data-end="3656">
<p data-start="3579" data-end="3607">Under <strong data-start="3585" data-end="3597">Features</strong>, install:</p>
<ul data-start="3611" data-end="3656">
<li data-start="3611" data-end="3629">
<p data-start="3613" data-end="3629"><strong data-start="3613" data-end="3629">SNMP Service</strong></p>
</li>
<li data-start="3633" data-end="3656">
<p data-start="3635" data-end="3656"><strong data-start="3635" data-end="3656">SNMP WMI Provider</strong></p>
</li>
</ul>
</li>
<li data-start="3657" data-end="3685">
<p data-start="3660" data-end="3685">Complete the installation</p>
</li>
</ol>
<hr data-start="3687" data-end="3690">
<h2 data-start="3692" data-end="3723">Install SNMP Tools on MGMT01</h2>
<ol data-start="3725" data-end="3854">
<li data-start="3725" data-end="3751">
<p data-start="3728" data-end="3751">Open <strong data-start="3733" data-end="3751">Server Manager</strong></p>
</li>
<li data-start="3752" data-end="3777">
<p data-start="3755" data-end="3777">Add Roles and Features</p>
</li>
<li data-start="3778" data-end="3843">
<p data-start="3781" data-end="3843">Enable <strong data-start="3788" data-end="3802">SNMP Tools</strong> under Remote Server Administration Tools</p>
</li>
<li data-start="3844" data-end="3854">
<p data-start="3847" data-end="3854">Install</p>
</li>
</ol>
<hr data-start="3856" data-end="3859">
<h2 data-start="3861" data-end="3896">Enable Remote Management on AD01</h2>
<p data-start="3898" data-end="3970">Remote Computer Management initially fails due to firewall restrictions.</p>
<p data-start="3972" data-end="4022">From <strong data-start="3977" data-end="3987">MGMT01</strong>, open PowerShell as Administrator:</p>
<pre class="overflow-visible! px-0!" data-start="4024" data-end="4144"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-powershell"><span><span><span class="hljs-built_in">Enter-PSSession</span></span><span> ad01
</span><span><span class="hljs-built_in">Enable-NetFirewallRule</span></span><span> </span><span><span class="hljs-literal">-DisplayGroup</span></span><span> </span><span><span class="hljs-string">"Remote Event Log Management"</span></span><span>
</span><span><span class="hljs-built_in">Exit-PSSession</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4146" data-end="4233">After enabling the firewall rule group, Remote Computer Management functions correctly.</p>
<hr data-start="4235" data-end="4238">
<h2 data-start="4240" data-end="4274">Configure SNMP Security on AD01</h2>
<ol data-start="4276" data-end="4473">
<li data-start="4276" data-end="4296">
<p data-start="4279" data-end="4296">Open <strong data-start="4284" data-end="4296">Services</strong></p>
</li>
<li data-start="4297" data-end="4334">
<p data-start="4300" data-end="4334">Open <strong data-start="4305" data-end="4334">SNMP Service → Properties</strong></p>
</li>
<li data-start="4335" data-end="4456">
<p data-start="4338" data-end="4351">Security tab:</p>
<ul data-start="4355" data-end="4456">
<li data-start="4355" data-end="4399">
<p data-start="4357" data-end="4399">Add community string: <code data-start="4379" data-end="4387">SYS265</code> (READ ONLY)</p>
</li>
<li data-start="4403" data-end="4456">
<p data-start="4405" data-end="4456">Limit accepted SNMP packets to <code data-start="4436" data-end="4456">nmon01 (10.0.5.11)</code></p>
</li>
</ul>
</li>
<li data-start="4457" data-end="4473">
<p data-start="4460" data-end="4473">Apply changes</p>
</li>
</ol>
<p data-start="4475" data-end="4496">Restart SNMP service:</p>
<pre class="overflow-visible! px-0!" data-start="4497" data-end="4535"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-powershell"><span><span><span class="hljs-built_in">Restart-Service</span></span><span> SNMP
</span></span></code></div></div></pre>
<hr data-start="4537" data-end="4540">
<h2 data-start="4542" data-end="4567">Query AD01 from nmon01</h2>
<pre class="overflow-visible! px-0!" data-start="4569" data-end="4617"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>snmpwalk -v2c -c SYS265 ad01 | </span><span><span class="hljs-built_in">wc</span></span><span> -l
</span></span></code></div></div></pre>
<p data-start="4619" data-end="4723">This query returned 11,843 lines of SNMP data, demonstrating the breadth of information exposed by SNMP.</p>
<hr data-start="4725" data-end="4728">
<h2 data-start="4730" data-end="4784">Capture SNMP Traffic and Cleartext Community String</h2>
<h3 data-start="4786" data-end="4798">On web01</h3>
<pre class="overflow-visible! px-0!" data-start="4800" data-end="4859"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> tcpdump -i ens18 udp port 161 -vv -A -c 10
</span></span></code></div></div></pre>
<h3 data-start="4861" data-end="4874">On nmon01</h3>
<pre class="overflow-visible! px-0!" data-start="4876" data-end="4917"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>snmpwalk -v2c -c SYS265 web01
</span></span></code></div></div></pre>
<p data-start="4919" data-end="5031">The packet capture clearly shows the SNMP community string in plaintext, illustrating the insecurity of SNMPv2c.</p>
<hr data-start="5033" data-end="5036">
<h2 data-start="5038" data-end="5070">SNMP Reflections and Research</h2>
<h3 data-start="5072" data-end="5098">SNMP Community Strings</h3>
<p data-start="5099" data-end="5319">SNMPv2c relies on community strings for authentication, which function similarly to plaintext passwords. Because these strings are not encrypted, anyone capable of capturing packets on the network can read them directly.</p>
<h3 data-start="5321" data-end="5344">SNMP Access Control</h3>
<p data-start="5345" data-end="5574">Using <code data-start="5351" data-end="5360">com2sec</code>, <code data-start="5362" data-end="5369">group</code>, <code data-start="5371" data-end="5377">view</code>, and <code data-start="5383" data-end="5391">access</code> directives allows administrators to restrict SNMP access by network, protocol version, and object identifiers. While this improves control, it does not address encryption weaknesses.</p>
<h3 data-start="5576" data-end="5601">Security Implications</h3>
<p data-start="5602" data-end="5901">This lab demonstrates why SNMPv2c is considered insecure in modern environments. SNMPv3, which supports authentication and encryption, should be used in production networks whenever possible. Packet capture reinforces the importance of encrypted management protocols and proper network segmentation.</p><!--EndFragment-->
</body>
</html>