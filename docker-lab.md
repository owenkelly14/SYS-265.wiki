<html>
<body>
<!--StartFragment--><h1 data-start="456" data-end="506">🐳 Containerization with Docker — Tech Journal</h1>
<p data-start="507" data-end="614"><strong data-start="507" data-end="518">Course:</strong> SYS-265<br data-start="526" data-end="529">
<strong data-start="529" data-end="540">System:</strong> <code data-start="541" data-end="560">docker01-yourname</code><br data-start="560" data-end="563">
<strong data-start="563" data-end="570">OS:</strong> Ubuntu Server<br data-start="584" data-end="587">
<strong data-start="587" data-end="602">IP Address:</strong> <code data-start="603" data-end="614">10.0.5.12</code></p>
<hr data-start="616" data-end="619">
<h2 data-start="621" data-end="635">📌 Overview</h2>
<p data-start="637" data-end="1055">This lab introduced Docker containerization on an Ubuntu Server system and emphasized how containerized workloads interact with the host operating system, networking, and users. Beyond simply running containers, the lab required configuring <strong data-start="878" data-end="912">static networking with Netplan</strong>, <strong data-start="914" data-end="947">proper hostname and DNS setup</strong>, <strong data-start="949" data-end="971">secure sudo access</strong>, and <strong data-start="977" data-end="1008">real-world Docker workflows</strong> including web applications and Docker Compose.</p>
<p data-start="1057" data-end="1152">This journal documents not just <em data-start="1089" data-end="1095">what</em> I did, but <em data-start="1107" data-end="1121">why it works</em> and <em data-start="1126" data-end="1151">how I would do it again</em>.</p>
<hr data-start="1154" data-end="1157">
<h2 data-start="1159" data-end="1206">🌐 Network Configuration on Ubuntu (Netplan)</h2>
<p data-start="1208" data-end="1289">Unlike CentOS or Rocky, Ubuntu Server uses <strong data-start="1251" data-end="1262">Netplan</strong> for network configuration.</p>
<h3 data-start="1291" data-end="1318">Static IP Configuration</h3>
<p data-start="1319" data-end="1362">The network interface was configured using:</p>
<pre class="overflow-visible! px-0!" data-start="1364" data-end="1413"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>/etc/netplan/00-installer-config.yaml
</span></span></code></div></div></pre>
<p data-start="1415" data-end="1437">Example configuration:</p>
<pre class="overflow-visible! px-0!" data-start="1438" data-end="1636"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yaml"><span><span><span class="hljs-attr">network:</span></span><span>
  </span><span><span class="hljs-attr">version:</span></span><span> </span><span><span class="hljs-number">2</span></span><span>
  </span><span><span class="hljs-attr">ethernets:</span></span><span>
    </span><span><span class="hljs-attr">ens160:</span></span><span>
      </span><span><span class="hljs-attr">dhcp4:</span></span><span> </span><span><span class="hljs-literal">no</span></span><span>
      </span><span><span class="hljs-attr">addresses:</span></span><span>
        </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-number">10.0</span></span><span><span class="hljs-number">.5</span></span><span><span class="hljs-number">.12</span></span><span><span class="hljs-string">/24</span></span><span>
      </span><span><span class="hljs-attr">gateway4:</span></span><span> </span><span><span class="hljs-number">10.0</span></span><span><span class="hljs-number">.5</span></span><span><span class="hljs-number">.1</span></span><span>
      </span><span><span class="hljs-attr">nameservers:</span></span><span>
        </span><span><span class="hljs-attr">addresses:</span></span><span>
          </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-number">10.0</span></span><span><span class="hljs-number">.5</span></span><span><span class="hljs-number">.5</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1638" data-end="1679">After editing, changes were applied with:</p>
<pre class="overflow-visible! px-0!" data-start="1680" data-end="1710"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> netplan apply
</span></span></code></div></div></pre>
<h3 data-start="1712" data-end="1741">Hostname and Cloud Config</h3>
<p data-start="1742" data-end="1833">Ubuntu cloud images persist hostname values via <code data-start="1790" data-end="1801">cloud.cfg</code>. To prevent hostname reversion:</p>
<pre class="overflow-visible! px-0!" data-start="1835" data-end="1877"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> nano /etc/cloud/cloud.cfg
</span></span></code></div></div></pre>
<p data-start="1879" data-end="1883">Set:</p>
<pre class="overflow-visible! px-0!" data-start="1884" data-end="1919"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yaml"><span><span><span class="hljs-attr">preserve_hostname:</span></span><span> </span><span><span class="hljs-literal">true</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1921" data-end="1955">Then update system identity files:</p>
<pre class="overflow-visible! px-0!" data-start="1956" data-end="2036"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> hostnamectl set-hostname docker01-yourname
</span><span><span class="hljs-built_in">sudo</span></span><span> nano /etc/hosts
</span></span></code></div></div></pre>
<p data-start="2038" data-end="2051">This ensured:</p>
<ul data-start="2052" data-end="2167">
<li data-start="2052" data-end="2090">
<p data-start="2054" data-end="2090">Hostname resolution works internally</p>
</li>
<li data-start="2091" data-end="2126">
<p data-start="2093" data-end="2126">DNS records match system identity</p>
</li>
<li data-start="2127" data-end="2167">
<p data-start="2129" data-end="2167">SSH access uses hostname instead of IP</p>
</li>
</ul>
<hr data-start="2169" data-end="2172">
<h2 data-start="2174" data-end="2216">👤 Adding a Sudo User (Ubuntu vs Rocky)</h2>
<p data-start="2218" data-end="2289">Ubuntu handles administrative privileges differently than Rocky/CentOS.</p>
<h3 data-start="2291" data-end="2309">Key Difference</h3>
<ul data-start="2310" data-end="2388">
<li data-start="2310" data-end="2345">
<p data-start="2312" data-end="2345"><strong data-start="2312" data-end="2323">Ubuntu:</strong> Uses the <code data-start="2333" data-end="2339">sudo</code> group</p>
</li>
<li data-start="2346" data-end="2388">
<p data-start="2348" data-end="2388"><strong data-start="2348" data-end="2365">Rocky/CentOS:</strong> Uses the <code data-start="2375" data-end="2382">wheel</code> group</p>
</li>
</ul>
<p data-start="2390" data-end="2417">To verify group membership:</p>
<pre class="overflow-visible! px-0!" data-start="2418" data-end="2442"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">id</span></span><span> champuser
</span></span></code></div></div></pre>
<p data-start="2444" data-end="2464">Correct admin setup:</p>
<pre class="overflow-visible! px-0!" data-start="2465" data-end="2508"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> usermod -aG </span><span><span class="hljs-built_in">sudo</span></span><span> champuser
</span></span></code></div></div></pre>
<p data-start="2510" data-end="2549">Root SSH login was disabled, enforcing:</p>
<ul data-start="2550" data-end="2637">
<li data-start="2550" data-end="2569">
<p data-start="2552" data-end="2569">Named user access</p>
</li>
<li data-start="2570" data-end="2606">
<p data-start="2572" data-end="2606">Privilege escalation via <code data-start="2597" data-end="2606">sudo -i</code></p>
</li>
<li data-start="2607" data-end="2637">
<p data-start="2609" data-end="2637">Better auditing and security</p>
</li>
</ul>
<hr data-start="2639" data-end="2642">
<h2 data-start="2644" data-end="2664">🔐 SSH Validation</h2>
<p data-start="2666" data-end="2683">From <code data-start="2671" data-end="2679">mgmt01</code>, I:</p>
<ul data-start="2684" data-end="2787">
<li data-start="2684" data-end="2717">
<p data-start="2686" data-end="2717">Connected via hostname (not IP)</p>
</li>
<li data-start="2718" data-end="2754">
<p data-start="2720" data-end="2754">Elevated privileges with <code data-start="2745" data-end="2754">sudo -i</code></p>
</li>
<li data-start="2755" data-end="2787">
<p data-start="2757" data-end="2787">Verified external connectivity</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="2789" data-end="2819"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>ping champlain.edu
</span></span></code></div></div></pre>
<p data-start="2821" data-end="2876">📸 <em data-start="2824" data-end="2876">Screenshot: SSH session, sudo elevation, ping test</em></p>
<hr data-start="2878" data-end="2881">
<h2 data-start="2883" data-end="2923">🐳 Docker Installation and Validation</h2>
<p data-start="2925" data-end="3012">Docker was installed using the official <strong data-start="2965" data-end="3001">DigitalOcean Ubuntu instructions</strong>, ensuring:</p>
<ul data-start="3013" data-end="3085">
<li data-start="3013" data-end="3035">
<p data-start="3015" data-end="3035">Trusted repositories</p>
</li>
<li data-start="3036" data-end="3057">
<p data-start="3038" data-end="3057">Maintained packages</p>
</li>
<li data-start="3058" data-end="3085">
<p data-start="3060" data-end="3085">Service-level integration</p>
</li>
</ul>
<h3 data-start="3087" data-end="3105">Service Status</h3>
<pre class="overflow-visible! px-0!" data-start="3106" data-end="3141"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>systemctl status docker
</span></span></code></div></div></pre>
<p data-start="3143" data-end="3193">📸 <em data-start="3146" data-end="3193">Screenshot: Docker service active and running</em></p>
<h3 data-start="3195" data-end="3220">Docker Version Access</h3>
<pre class="overflow-visible! px-0!" data-start="3221" data-end="3249"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker --version
</span></span></code></div></div></pre>
<p data-start="3251" data-end="3266">This confirmed:</p>
<ul data-start="3267" data-end="3338">
<li data-start="3267" data-end="3292">
<p data-start="3269" data-end="3292">Docker CLI availability</p>
</li>
<li data-start="3293" data-end="3338">
<p data-start="3295" data-end="3338">Sudo user permission to run Docker commands</p>
</li>
</ul>
<p data-start="3340" data-end="3378">📸 <em data-start="3343" data-end="3378">Screenshot: Docker version output</em></p>
<hr data-start="3380" data-end="3383">
<h2 data-start="3385" data-end="3426">🚀 Docker Hello World — What Happened?</h2>
<pre class="overflow-visible! px-0!" data-start="3428" data-end="3462"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker run hello-world
</span></span></code></div></div></pre>
<p data-start="3464" data-end="3478">What happened:</p>
<ol data-start="3479" data-end="3651">
<li data-start="3479" data-end="3518">
<p data-start="3482" data-end="3518">Docker checked for the image locally</p>
</li>
<li data-start="3519" data-end="3547">
<p data-start="3522" data-end="3547">Pulled it from Docker Hub</p>
</li>
<li data-start="3548" data-end="3580">
<p data-start="3551" data-end="3580">Created a temporary container</p>
</li>
<li data-start="3581" data-end="3608">
<p data-start="3584" data-end="3608">Executed the test binary</p>
</li>
<li data-start="3609" data-end="3626">
<p data-start="3612" data-end="3626">Printed output</p>
</li>
<li data-start="3627" data-end="3651">
<p data-start="3630" data-end="3651">Removed the container</p>
</li>
</ol>
<p data-start="3653" data-end="3668">This validated:</p>
<ul data-start="3669" data-end="3736">
<li data-start="3669" data-end="3688">
<p data-start="3671" data-end="3688">Docker networking</p>
</li>
<li data-start="3689" data-end="3704">
<p data-start="3691" data-end="3704">Image pulling</p>
</li>
<li data-start="3705" data-end="3736">
<p data-start="3707" data-end="3736">Container execution lifecycle</p>
</li>
</ul>
<p data-start="3738" data-end="3773">📸 <em data-start="3741" data-end="3773">Screenshot: hello-world output</em></p>
<hr data-start="3775" data-end="3778">
<h2 data-start="3780" data-end="3813">🧩 Docker Compose Installation</h2>
<p data-start="3815" data-end="3855">Docker Compose was installed separately:</p>
<pre class="overflow-visible! px-0!" data-start="3857" data-end="3893"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>docker-compose --version
</span></span></code></div></div></pre>
<p data-start="3895" data-end="3934">📸 <em data-start="3898" data-end="3934">Screenshot: docker-compose version</em></p>
<p data-start="3936" data-end="4089">Compose enables defining <strong data-start="3961" data-end="3993">multi-container applications</strong> in a single YAML file, which is critical for real deployments (WordPress, databases, services).</p>
<hr data-start="4091" data-end="4094">
<h2 data-start="4096" data-end="4127">🐧 Containers vs Host Kernel</h2>
<p data-start="4129" data-end="4147">Commands executed:</p>
<pre class="overflow-visible! px-0!" data-start="4148" data-end="4219"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>lsb_release -a
</span><span><span class="hljs-built_in">uname</span></span><span> -r
docker run -it ubuntu bash
</span><span><span class="hljs-built_in">uname</span></span><span> -r
</span></span></code></div></div></pre>
<h3 data-start="4221" data-end="4236">Observation</h3>
<ul data-start="4237" data-end="4425">
<li data-start="4237" data-end="4287">
<p data-start="4239" data-end="4287">Container kernel version matched the host kernel</p>
</li>
<li data-start="4288" data-end="4332">
<p data-start="4290" data-end="4332">Containers <strong data-start="4301" data-end="4332">do not run their own kernel</strong></p>
</li>
<li data-start="4333" data-end="4425">
<p data-start="4335" data-end="4380">Containers share the host kernel but isolate:</p>
<ul data-start="4383" data-end="4425">
<li data-start="4383" data-end="4396">
<p data-start="4385" data-end="4396">Filesystems</p>
</li>
<li data-start="4399" data-end="4410">
<p data-start="4401" data-end="4410">Processes</p>
</li>
<li data-start="4413" data-end="4425">
<p data-start="4415" data-end="4425">Networking</p>
</li>
</ul>
</li>
</ul>
<p data-start="4427" data-end="4501">This explains why containers are lightweight compared to virtual machines.</p>
<p data-start="4503" data-end="4537">📸 <em data-start="4506" data-end="4537">Screenshot: kernel comparison</em></p>
<hr data-start="4539" data-end="4542">
<h2 data-start="4544" data-end="4587">🌍 Docker Networking and Port Publishing</h2>
<h3 data-start="4589" data-end="4621">Research: <code data-start="4603" data-end="4621">docker run -d -P</code></h3>
<ul data-start="4623" data-end="4736">
<li data-start="4623" data-end="4666">
<p data-start="4625" data-end="4666"><code data-start="4625" data-end="4629">-d</code> → Run container in <strong data-start="4649" data-end="4666">detached mode</strong></p>
</li>
<li data-start="4667" data-end="4736">
<p data-start="4669" data-end="4736"><code data-start="4669" data-end="4673">-P</code> → Publish all exposed container ports to <strong data-start="4715" data-end="4736">random host ports</strong></p>
</li>
</ul>
<p data-start="4738" data-end="4764">Docker dynamically mapped:</p>
<pre class="overflow-visible! px-0!" data-start="4765" data-end="4803"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Host PortX → </span><span><span class="hljs-attribute">Container</span></span><span> Port </span><span><span class="hljs-number">80</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4805" data-end="4858">Firewall rules were updated to allow the mapped port.</p>
<p data-start="4860" data-end="4930">📸 <em data-start="4863" data-end="4930">Screenshot: browser session accessing Docker web app via hostname</em></p>
<hr data-start="4932" data-end="4935">
<h2 data-start="4937" data-end="4969">🧱 Docker Compose + WordPress</h2>
<p data-start="4971" data-end="5027">Using <code data-start="4977" data-end="4997">docker-compose.yml</code>, WordPress was deployed with:</p>
<ul data-start="5028" data-end="5073">
<li data-start="5028" data-end="5040">
<p data-start="5030" data-end="5040">Web server</p>
</li>
<li data-start="5041" data-end="5054">
<p data-start="5043" data-end="5054">PHP runtime</p>
</li>
<li data-start="5055" data-end="5073">
<p data-start="5057" data-end="5073">Database backend</p>
</li>
</ul>
<p data-start="5075" data-end="5095">Why Compose matters:</p>
<ul data-start="5096" data-end="5173">
<li data-start="5096" data-end="5120">
<p data-start="5098" data-end="5120">Repeatable deployments</p>
</li>
<li data-start="5121" data-end="5148">
<p data-start="5123" data-end="5148">Clear service definitions</p>
</li>
<li data-start="5149" data-end="5173">
<p data-start="5151" data-end="5173">Infrastructure as code</p>
</li>
</ul>
<p data-start="5175" data-end="5204">⚠️ YAML formatting is strict:</p>
<ul data-start="5205" data-end="5284">
<li data-start="5205" data-end="5228">
<p data-start="5207" data-end="5228">Spaces only (no tabs)</p>
</li>
<li data-start="5229" data-end="5248">
<p data-start="5231" data-end="5248">Exact indentation</p>
</li>
<li data-start="5249" data-end="5284">
<p data-start="5251" data-end="5284">Copy/paste preferred for accuracy</p>
</li>
</ul>
<p data-start="5286" data-end="5359">📸 <em data-start="5289" data-end="5359">Screenshot: completed WordPress install referencing SYS-265 and name</em></p>
<hr data-start="5361" data-end="5364">
<h2 data-start="5366" data-end="5403">🛠 Frequently Used Docker Commands</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Command | Purpose
-- | --
docker ps | List running containers
docker ps -a | List all containers
docker images | List local images
docker run | Create and start a container
docker stop | Stop a running container
docker rm | Remove a container
docker rmi | Remove an image
docker-compose up -d | Start services
docker-compose down | Stop and remove services

</div></div>
<p data-start="5831" data-end="5899">These commands form the foundation of everyday container management.</p><!--EndFragment-->
</body>
</html>