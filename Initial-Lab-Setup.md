<html>
<body>
<!--StartFragment--><p data-start="412" data-end="433"><strong data-start="412" data-end="433">Initial Setup Lab</strong></p>
<p data-start="435" data-end="529"><strong data-start="435" data-end="447">Student:</strong> Owen<br data-start="452" data-end="455">
<strong data-start="455" data-end="466">Course:</strong> SYS-265<br data-start="474" data-end="477">
<strong data-start="477" data-end="485">Lab:</strong> Initial Setup Lab<br data-start="503" data-end="506">
<strong data-start="506" data-end="515">Term:</strong> Spring 2026</p>
<hr data-start="531" data-end="534">
<h2 data-start="536" data-end="575">📘 Journal Entry – Initial Setup Lab</h2>
<h3 data-start="577" data-end="600">Purpose of This Lab</h3>
<p data-start="601" data-end="879">The goal of this lab was to design and implement a realistic enterprise-style network using a routed LAN/WAN architecture. This environment will serve as the foundation for all future SYS-265 labs, so accuracy, consistency, and full understanding of each component was critical.</p>
<p data-start="881" data-end="901">This lab focused on:</p>
<ul data-start="902" data-end="1128">
<li data-start="902" data-end="954">
<p data-start="904" data-end="954">Routing and firewall configuration using pfSense</p>
</li>
<li data-start="955" data-end="1004">
<p data-start="957" data-end="1004">Windows Server 2022 (Core and GUI) deployment</p>
</li>
<li data-start="1005" data-end="1041">
<p data-start="1007" data-end="1041">Active Directory Domain Services</p>
</li>
<li data-start="1042" data-end="1090">
<p data-start="1044" data-end="1090">DNS forward and reverse lookup configuration</p>
</li>
<li data-start="1091" data-end="1128">
<p data-start="1093" data-end="1128">Domain user and system management</p>
</li>
</ul>
<hr data-start="1130" data-end="1133">
<h2 data-start="1135" data-end="1170">🧱 Network Architecture Overview</h2>
<h3 data-start="1172" data-end="1198">Logical Network Design</h3>
<ul data-start="1199" data-end="1343">
<li data-start="1199" data-end="1253">
<p data-start="1201" data-end="1253"><strong data-start="1201" data-end="1217">WAN Network:</strong> Provided by course infrastructure</p>
</li>
<li data-start="1254" data-end="1288">
<p data-start="1256" data-end="1288"><strong data-start="1256" data-end="1272">LAN Network:</strong> <code data-start="1273" data-end="1286">10.0.5.0/24</code></p>
</li>
<li data-start="1289" data-end="1343">
<p data-start="1291" data-end="1343"><strong data-start="1291" data-end="1311">Default Gateway:</strong> <code data-start="1312" data-end="1322">10.0.5.2</code> (FW01 LAN interface)</p>
</li>
</ul>
<h3 data-start="1345" data-end="1365">Systems Deployed</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
System | Role | IP Address
-- | -- | --
FW01 | pfSense Firewall / Router | LAN: 10.0.5.2
WKS01 | Windows 11 Client | 10.0.5.100
AD01 | Server 2022 Core (Domain Controller) | 10.0.5.5
MGMT01 | Server 2022 GUI (Management Server) | 10.0.5.10

</div></div>
<ul data-start="4004" data-end="4091">
<li data-start="4004" data-end="4053">
<p data-start="4006" data-end="4053"><code data-start="4006" data-end="4012">-adm</code> account added to <strong data-start="4030" data-end="4047">Domain Admins</strong> group</p>
</li>
<li data-start="4054" data-end="4091">
<p data-start="4056" data-end="4091">Confirmed administrative privileges</p>
</li>
</ul>
<hr data-start="4093" data-end="4096">
<h2 data-start="4098" data-end="4121">🌐 DNS Configuration</h2>
<h3 data-start="4123" data-end="4141">Forward Lookup</h3>
<ul data-start="4142" data-end="4220">
<li data-start="4142" data-end="4220">
<p data-start="4144" data-end="4170">Created <strong data-start="4152" data-end="4165">A records</strong> for:</p>
<ul data-start="4173" data-end="4220">
<li data-start="4173" data-end="4186">
<p data-start="4175" data-end="4186"><code data-start="4175" data-end="4186">fw01-owen</code></p>
</li>
<li data-start="4189" data-end="4202">
<p data-start="4191" data-end="4202"><code data-start="4191" data-end="4202">ad01-owen</code></p>
</li>
<li data-start="4205" data-end="4220">
<p data-start="4207" data-end="4220"><code data-start="4207" data-end="4220">mgmt01-owen</code></p>
</li>
</ul>
</li>
</ul>
<h3 data-start="4222" data-end="4245">Reverse Lookup Zone</h3>
<ul data-start="4246" data-end="4353">
<li data-start="4246" data-end="4273">
<p data-start="4248" data-end="4273">Network ID: <code data-start="4260" data-end="4273">10.0.5.0/24</code></p>
</li>
<li data-start="4274" data-end="4353">
<p data-start="4276" data-end="4307">Manually added PTR records for:</p>
<ul data-start="4310" data-end="4353">
<li data-start="4310" data-end="4322">
<p data-start="4312" data-end="4322"><code data-start="4312" data-end="4322">10.0.5.2</code></p>
</li>
<li data-start="4325" data-end="4337">
<p data-start="4327" data-end="4337"><code data-start="4327" data-end="4337">10.0.5.5</code></p>
</li>
<li data-start="4340" data-end="4353">
<p data-start="4342" data-end="4353"><code data-start="4342" data-end="4353">10.0.5.10</code></p>
</li>
</ul>
</li>
</ul>
<p data-start="4355" data-end="4414">PTR records correctly resolved hostnames from IP addresses.</p>
<hr data-start="4416" data-end="4419">
<h2 data-start="4421" data-end="4446">🔐 Domain Join – WKS01</h2>
<p data-start="4448" data-end="4519">WKS01 was joined to the domain using the <strong data-start="4489" data-end="4510">named domain user</strong> account.</p>
<p data-start="4521" data-end="4543"><strong data-start="4521" data-end="4541">Required change:</strong></p>
<ul data-start="4544" data-end="4633">
<li data-start="4544" data-end="4633">
<p data-start="4546" data-end="4633">DNS on WKS01 already pointed to the Domain Controller, allowing successful domain join.</p>
</li>
</ul>
<hr data-start="4635" data-end="4638">
<h2 data-start="4640" data-end="4681">📚 Topics for Further Study &amp; Research</h2>
<h3 data-start="4683" data-end="4739">1. <strong data-start="4690" data-end="4739">Active Directory Forest &amp; Domain Architecture</strong></h3>
<p data-start="4740" data-end="4852"><strong data-start="4740" data-end="4748">Why:</strong> Understanding how forests, trees, and domains scale in enterprise environments.<br data-start="4828" data-end="4831">
<strong data-start="4831" data-end="4850">Research Notes:</strong></p>
<ul data-start="4853" data-end="4967">
<li data-start="4853" data-end="4883">
<p data-start="4855" data-end="4883">Forest = security boundary</p>
</li>
<li data-start="4884" data-end="4927">
<p data-start="4886" data-end="4927">Domains allow administrative separation</p>
</li>
<li data-start="4928" data-end="4967">
<p data-start="4930" data-end="4967">Trusts control access between domains</p>
</li>
</ul>
<hr data-start="4969" data-end="4972">
<h3 data-start="4974" data-end="5009">2. <strong data-start="4981" data-end="5009">DNS Reverse Lookup Zones</strong></h3>
<p data-start="5010" data-end="5119"><strong data-start="5010" data-end="5018">Why:</strong> Required for authentication logging, security auditing, and troubleshooting.<br data-start="5095" data-end="5098">
<strong data-start="5098" data-end="5117">Research Notes:</strong></p>
<ul data-start="5120" data-end="5203">
<li data-start="5120" data-end="5153">
<p data-start="5122" data-end="5153">PTR records map IP → hostname</p>
</li>
<li data-start="5154" data-end="5203">
<p data-start="5156" data-end="5203">Critical for Kerberos and some monitoring tools</p>
</li>
</ul>
<hr data-start="5205" data-end="5208">
<h3 data-start="5210" data-end="5253">3. <strong data-start="5217" data-end="5253">pfSense Firewall Rule Processing</strong></h3>
<p data-start="5254" data-end="5342"><strong data-start="5254" data-end="5262">Why:</strong> Needed to control traffic flow securely in future labs.<br data-start="5318" data-end="5321">
<strong data-start="5321" data-end="5340">Research Notes:</strong></p>
<ul data-start="5343" data-end="5441">
<li data-start="5343" data-end="5375">
<p data-start="5345" data-end="5375">Rules are evaluated top-down</p>
</li>
<li data-start="5376" data-end="5413">
<p data-start="5378" data-end="5413">NAT happens before firewall rules</p>
</li>
<li data-start="5414" data-end="5441">
<p data-start="5416" data-end="5441">Interface-based rule sets</p></li></ul><!--EndFragment-->
</body>
</html>