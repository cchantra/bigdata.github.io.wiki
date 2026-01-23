<h1 data-start="235" data-end="269">Spark Cluster Setup (Multi-Node)</h1>
<p data-start="271" data-end="400">This guide summarizes how to install and configure a <strong data-start="324" data-end="359">multi-node Apache Spark cluster</strong> (1 master + 1 or more workers) on Linux.</p>
<p data-start="402" data-end="423"><strong data-start="402" data-end="423">Source references</strong></p>
<ul data-start="424" data-end="725">
<li data-start="424" data-end="511">
<p data-start="426" data-end="511">DataFlair: <a data-start="437" data-end="511" rel="noopener" target="_new" class="decorated-link" href="https://data-flair.training/blogs/install-apache-spark-multi-node-cluster/">https://data-flair.training/blogs/install-apache-spark-multi-node-cluster/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-ihvgg3b1.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="512" data-end="621">
<p data-start="514" data-end="621">LinkedIn ref: <a data-start="528" data-end="621" rel="noopener" target="_new" class="decorated-link" href="https://www.linkedin.com/pulse/how-setup-install-apache-spark-311-cluster-ubuntu-shrivastava/">https://www.linkedin.com/pulse/how-setup-install-apache-spark-311-cluster-ubuntu-shrivastava/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-ihvgg3b1.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="622" data-end="725">
<p data-start="624" data-end="725">Spark example: <a data-start="639" data-end="725" rel="noopener" target="_new" class="decorated-link" href="https://notebook.community/mohanprasath/BigDataExercises/week4/Spark%20Cluster%20Setup">https://notebook.community/mohanprasath/BigDataExercises/week4/Spark%20Cluster%20Setup<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-ihvgg3b1.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<hr data-start="727" data-end="730">
<h2 data-start="732" data-end="747">Architecture</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Role | Hostname | Example IP
-- | -- | --
Master | server1 | IP1
Worker | server2 | IP2

</div></div>
<hr data-start="871" data-end="874">
<h2 data-start="876" data-end="892">Prerequisites</h2>
<h3 data-start="894" data-end="937">1. Edit <code data-start="906" data-end="918">/etc/hosts</code> (on <strong data-start="923" data-end="936">all nodes</strong>)</h3>
<pre class="overflow-visible! px-0!" data-start="939" data-end="1000"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>IP1   server1   # master
IP2   server2   # worker
</span></span></code></div></div></pre>
<hr data-start="1002" data-end="1005">
<h2 data-start="1007" data-end="1040">Spark Installation (All Nodes)</h2>
<h3 data-start="1042" data-end="1073">2. Install Java (OpenJDK 8)</h3>
<pre class="overflow-visible! px-0!" data-start="1075" data-end="1147"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> apt update
</span><span><span class="hljs-built_in">sudo</span></span><span> apt install openjdk-8-jdk openjdk-8-jre
</span></span></code></div></div></pre>
<h3 data-start="1149" data-end="1180">3. (Optional) Install Scala</h3>
<pre class="overflow-visible! px-0!" data-start="1182" data-end="1216"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> apt install scala
</span></span></code></div></div></pre>
<h3 data-start="1218" data-end="1246">4. Download Apache Spark</h3>
<p data-start="1248" data-end="1280">Choose <strong data-start="1255" data-end="1262">one</strong> of the following:</p>
<pre class="overflow-visible! px-0!" data-start="1282" data-end="1510"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>https://archive.apache.org/dist/spark/spark-3.3.1/spark-3.3.1-bin-hadoop3.tgz
 
https://dlcdn.apache.org/spark/spark-3.4.1/spark-3.4.1-bin-hadoop3.tgz
</span></span></code></div></div></pre>
<h3 data-start="1512" data-end="1537">5. Extract and rename</h3>
<pre class="overflow-visible! px-0!" data-start="1539" data-end="1613"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>tar -xvzf spark-*-bin-hadoop3.tgz
</span><span><span class="hljs-built_in">mv</span></span><span> spark-*-bin-hadoop3 spark
</span></span></code></div></div></pre>
<hr data-start="1615" data-end="1618">
<h2 data-start="1620" data-end="1648">Master Node Configuration</h2>
<h3 data-start="1650" data-end="1698">6. Update <code data-start="1664" data-end="1673">.bashrc</code> (example user: <code data-start="1689" data-end="1697">hadoop</code>)</h3>
<pre class="overflow-visible! px-0!" data-start="1700" data-end="2042"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">export</span></span><span> JAVA_HOME=</span><span><span class="hljs-string">"<span class="hljs-subst">$(jrunscript -e 'java.lang.System.out.println(java.lang.System.getProperty(<span class="hljs-string">"java.home"</span></span></span></span><span>));')"
</span><span><span class="hljs-built_in">export</span></span><span> PATH=</span><span><span class="hljs-variable">$PATH</span></span><span>:</span><span><span class="hljs-variable">$JAVA_HOME</span></span><span>/bin:</span><span><span class="hljs-variable">$JAVA_HOME</span></span><span>/jre/bin
</span><span><span class="hljs-built_in">export</span></span><span> CLASSPATH=./

</span><span><span class="hljs-built_in">export</span></span><span> SPARK_HOME=/home/hadoop/spark
</span><span><span class="hljs-built_in">export</span></span><span> PATH=</span><span><span class="hljs-variable">$PATH</span></span><span>:</span><span><span class="hljs-variable">$SPARK_HOME</span></span><span>/bin

</span><span><span class="hljs-built_in">export</span></span><span> SPARK_MASTER_HOST=</span><span><span class="hljs-string">'&lt;Master-IP&gt;'</span></span><span>
</span><span><span class="hljs-built_in">export</span></span><span> SPARK_MASTER_WEBUI_PORT=8080
</span></span></code></div></div></pre>
<p data-start="2044" data-end="2051">Reload:</p>
<pre class="overflow-visible! px-0!" data-start="2052" data-end="2080"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">source</span></span><span> ~/.bashrc
</span></span></code></div></div></pre>
<hr data-start="2082" data-end="2085">
<h3 data-start="2087" data-end="2121">7. Copy Spark config templates</h3>
<pre class="overflow-visible! px-0!" data-start="2123" data-end="2220"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> </span><span><span class="hljs-variable">$SPARK_HOME</span></span><span>/conf
</span><span><span class="hljs-built_in">cp</span></span><span> spark-env.sh.template spark-env.sh
</span><span><span class="hljs-built_in">cp</span></span><span> workers.template workers
</span></span></code></div></div></pre>
<hr data-start="2222" data-end="2225">
<h3 data-start="2227" data-end="2253">8. Edit <code data-start="2239" data-end="2253">spark-env.sh</code></h3>
<pre class="overflow-visible! px-0!" data-start="2255" data-end="2405"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">export</span></span><span> JAVA_HOME=</span><span><span class="hljs-string">"<span class="hljs-subst">$(jrunscript -e 'java.lang.System.out.println(java.lang.System.getProperty(<span class="hljs-string">"java.home"</span></span></span></span><span>));')"
</span><span><span class="hljs-built_in">export</span></span><span> SPARK_WORKER_CORES=4
</span></span></code></div></div></pre>
<hr data-start="2407" data-end="2410">
<h3 data-start="2412" data-end="2433">9. Edit <code data-start="2424" data-end="2433">workers</code></h3>
<p data-start="2435" data-end="2477">Add worker hostname <strong data-start="2455" data-end="2476">after <code data-start="2463" data-end="2474">localhost</code></strong>:</p>
<pre class="overflow-visible! px-0!" data-start="2479" data-end="2498"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>server2
</span></span></code></div></div></pre>
<hr data-start="2500" data-end="2503">
<h2 data-start="2505" data-end="2541">Worker (Slave) Node Configuration</h2>
<h3 data-start="2543" data-end="2577">10. Update <code data-start="2558" data-end="2567">.bashrc</code> on worker</h3>
<pre class="overflow-visible! px-0!" data-start="2579" data-end="2697"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">export</span></span><span> SPARK_LOCAL_IP=10.3.135.xxx
</span><span><span class="hljs-built_in">export</span></span><span> SPARK_MASTER_IP=10.3.135.xxx
</span><span><span class="hljs-built_in">export</span></span><span> SPARK_MASTER_WEBUI_PORT=8080
</span></span></code></div></div></pre>
<p data-start="2699" data-end="2706">Reload:</p>
<pre class="overflow-visible! px-0!" data-start="2707" data-end="2735"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">source</span></span><span> ~/.bashrc
</span></span></code></div></div></pre>
<hr data-start="2737" data-end="2740">
<h2 data-start="2742" data-end="2768">Start the Spark Cluster</h2>
<h3 data-start="2770" data-end="2803">11. Start cluster (on master)</h3>
<pre class="overflow-visible! px-0!" data-start="2805" data-end="2849"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> </span><span><span class="hljs-variable">$SPARK_HOME</span></span><span>
sbin/start-all.sh
</span></span></code></div></div></pre>

<img width="645" height="51" alt="Screen Shot 2569-01-23 at 13 37 10" src="https://github.com/user-attachments/assets/0a33e737-d3b9-45de-acf7-83329a1da0b9" />

<hr data-start="2851" data-end="2854">
<h3 data-start="2856" data-end="2880">12. Verify processes</h3>
<p data-start="2882" data-end="2892"><strong data-start="2882" data-end="2892">Master</strong></p>
<pre class="overflow-visible! px-0!" data-start="2893" data-end="2908"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>jps
</span></span></code></div></div></pre>
 
<img width="355" height="109" alt="Screen Shot 2569-01-23 at 13 36 51" src="https://github.com/user-attachments/assets/11ef58ae-baad-4d5f-ae44-17ca1476a89f" />


<p data-start="2910" data-end="2920"><strong data-start="2910" data-end="2920">Worker</strong></p>
<pre class="overflow-visible! px-0!" data-start="2921" data-end="2936"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>jps
</span></span></code></div></div></pre>

 

<img width="339" height="118" alt="Screen Shot 2569-01-23 at 13 36 58" src="https://github.com/user-attachments/assets/15ab1084-8ddd-478e-912c-92ed1b240ceb" />



<p data-start="2938" data-end="2953">You should see:</p>
<ul data-start="2954" data-end="2997">
<li data-start="2954" data-end="2975">
<p data-start="2956" data-end="2975"><code data-start="2956" data-end="2964">Master</code> on server1</p>
</li>
<li data-start="2976" data-end="2997">
<p data-start="2978" data-end="2997"><code data-start="2978" data-end="2986">Worker</code> on server2</p>
</li>
</ul>
<hr data-start="2999" data-end="3002">
<h2 data-start="3004" data-end="3019">Spark Web UI</h2>
<h3 data-start="3021" data-end="3052">13. Open firewall on master</h3>
<pre class="overflow-visible! px-0!" data-start="3054" data-end="3089"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> ufw allow 8080/tcp
</span></span></code></div></div></pre>
<h3 data-start="3091" data-end="3112">14. Access Web UI</h3>
<p data-start="3114" data-end="3152"><strong data-start="3114" data-end="3152">Option A: SSH tunnel (recommended)</strong></p>
<pre class="overflow-visible! px-0!" data-start="3154" data-end="3215"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>ssh -L 8080:10.3.135.xxx:8080 hadoop@10.3.135.xxx
</span></span></code></div></div></pre>
<p data-start="3217" data-end="3230">Open browser:</p>
<pre class="overflow-visible! px-0!" data-start="3231" data-end="3260"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>http:</span><span><span class="hljs-comment">//localhost:8080</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3262" data-end="3282"><strong data-start="3262" data-end="3282">Option B: Direct</strong></p>
<pre class="overflow-visible! px-0!" data-start="3283" data-end="3315"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>http:</span><span><span class="hljs-comment">//10.3.135.xxx:8080</span></span><span>
</span></span></code></div></div></pre>
<blockquote data-start="3317" data-end="3426">
<p data-start="3319" data-end="3426">⚠️ If <code data-start="3325" data-end="3334">workers</code> contains duplicated entries (e.g. <code data-start="3369" data-end="3378">server2</code> twice), multiple workers will appear in the UI.</p>
</blockquote>
<hr data-start="3428" data-end="3431">
<h2 data-start="3433" data-end="3478">Preparation for Coding (PySpark + Jupyter)</h2>
<h3 data-start="3480" data-end="3500">15. Install pip3</h3>
<pre class="overflow-visible! px-0!" data-start="3502" data-end="3542"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> apt install python3-pip
</span></span></code></div></div></pre>
<h3 data-start="3544" data-end="3570">16. Install JupyterLab</h3>
<pre class="overflow-visible! px-0!" data-start="3572" data-end="3614"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip3 install jupyterlab --user
</span></span></code></div></div></pre>
<hr data-start="3616" data-end="3619">
<h2 data-start="3621" data-end="3656">(Optional) Jupyter Configuration</h2>
<h3 data-start="3658" data-end="3681">17. Generate config</h3>
<pre class="overflow-visible! px-0!" data-start="3683" data-end="3727"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>jupyter server --generate-config
</span></span></code></div></div></pre>
<h3 data-start="3729" data-end="3768">18. Edit <code data-start="3742" data-end="3768">jupyter_server_config.py</code></h3>
<p data-start="3770" data-end="3808">Example (passwordless, remote access):</p>
<pre class="overflow-visible! px-0!" data-start="3810" data-end="4008"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>c.NotebookApp.token = </span><span><span class="hljs-string">''</span></span><span>
c.NotebookApp.password = </span><span><span class="hljs-string">u''</span></span><span>
c.NotebookApp.open_browser = </span><span><span class="hljs-literal">False</span></span><span>
c.NotebookApp.port = </span><span><span class="hljs-number">8887</span></span><span>
c.NotebookApp.ip = </span><span><span class="hljs-string">'0.0.0.0'</span></span><span>
c.NotebookApp.allow_remote_access = </span><span><span class="hljs-literal">True</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4010" data-end="4079">Docs: <a data-start="4016" data-end="4079" rel="noopener" target="_new" class="decorated-link" href="https://docs.jupyter.org/en/latest/use/jupyter-directories.html">https://docs.jupyter.org/en/latest/use/jupyter-directories.html<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-ihvgg3b1.svg#304883" fill="currentColor"></use></svg></span></a></p>
<hr data-start="4081" data-end="4084">
<h2 data-start="4086" data-end="4124">Run Jupyter as a Service (Optional)</h2>
<h3 data-start="4126" data-end="4153">19. Create service file</h3>
<pre class="overflow-visible! px-0!" data-start="4155" data-end="4210"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> vi /etc/systemd/system/Jupyter.service
</span></span></code></div></div></pre>
<pre class="overflow-visible! px-0!" data-start="4212" data-end="4423"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[Unit]</span></span><span>
</span><span><span class="hljs-attr">Description</span></span><span>=JupyterLab

</span><span><span class="hljs-section">[Service]</span></span><span>
</span><span><span class="hljs-attr">Type</span></span><span>=simple
</span><span><span class="hljs-attr">User</span></span><span>=hadoop
</span><span><span class="hljs-attr">Group</span></span><span>=hadoop
</span><span><span class="hljs-attr">WorkingDirectory</span></span><span>=/home/hadoop
</span><span><span class="hljs-attr">ExecStart</span></span><span>=jupyter-lab
</span><span><span class="hljs-attr">Restart</span></span><span>=</span><span><span class="hljs-literal">on</span></span><span>-failure
</span><span><span class="hljs-attr">RestartSec</span></span><span>=</span><span><span class="hljs-number">5</span></span><span>s

</span><span><span class="hljs-section">[Install]</span></span><span>
</span><span><span class="hljs-attr">WantedBy</span></span><span>=multi-user.target
</span></span></code></div></div></pre>
<h3 data-start="4425" data-end="4449">20. Enable and start</h3>
<pre class="overflow-visible! px-0!" data-start="4451" data-end="4575"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> systemctl </span><span><span class="hljs-built_in">enable</span></span><span> Jupyter.service
</span><span><span class="hljs-built_in">sudo</span></span><span> systemctl start Jupyter.service
</span><span><span class="hljs-built_in">sudo</span></span><span> systemctl status Jupyter.service
</span></span></code></div></div></pre>
<h3 data-start="4577" data-end="4603">21. Allow Jupyter port</h3>
<pre class="overflow-visible! px-0!" data-start="4605" data-end="4640"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> ufw allow 8887/tcp
</span></span></code></div></div></pre>

 

Run jupyter on master.
Try to run the code example
Note at “setMaster()” to set to run on this  cluster

<img width="670" height="207" alt="Screen Shot 2569-01-23 at 13 44 41" src="https://github.com/user-attachments/assets/5a96d9bd-1171-4d65-9e69-364c320d59cc" />

(Ref: https://notebook.community/mohanprasath/BigDataExercises/week4/Spark%20Cluster%20Setup)
<img width="616" height="371" alt="Screen Shot 2569-01-23 at 13 48 26" src="https://github.com/user-attachments/assets/25487599-473f-4375-9f20-da379f15375b" />


<hr data-start="4642" data-end="4645">
<h2 data-start="4647" data-end="4686">Run Spark Job from Jupyter (Example)</h2>
<h3 data-start="4688" data-end="4728">22. PySpark Example (Pi Calculation)</h3>
<pre class="overflow-visible! px-0!" data-start="4730" data-end="5256"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> random </span><span><span class="hljs-keyword">import</span></span><span> random
</span><span><span class="hljs-keyword">from</span></span><span> operator </span><span><span class="hljs-keyword">import</span></span><span> add
</span><span><span class="hljs-keyword">from</span></span><span> pyspark.sql </span><span><span class="hljs-keyword">import</span></span><span> SparkSession

spark = SparkSession.builder \
    .appName(</span><span><span class="hljs-string">"pi"</span></span><span>) \
    .master(</span><span><span class="hljs-string">"spark://server1:7077"</span></span><span>) \
    .getOrCreate()

partitions = </span><span><span class="hljs-number">100000</span></span><span>
n = </span><span><span class="hljs-number">100000</span></span><span> * partitions

</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">f</span></span><span>(</span><span><span class="hljs-params">_</span></span><span>):
    x = random() * </span><span><span class="hljs-number">2</span></span><span> - </span><span><span class="hljs-number">1</span></span><span>
    y = random() * </span><span><span class="hljs-number">2</span></span><span> - </span><span><span class="hljs-number">1</span></span><span>
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-number">1</span></span><span> </span><span><span class="hljs-keyword">if</span></span><span> x**</span><span><span class="hljs-number">2</span></span><span> + y**</span><span><span class="hljs-number">2</span></span><span> &lt;= </span><span><span class="hljs-number">1</span></span><span> </span><span><span class="hljs-keyword">else</span></span><span> </span><span><span class="hljs-number">0</span></span><span>

count = spark.sparkContext \
    .parallelize(</span><span><span class="hljs-built_in">range</span></span><span>(</span><span><span class="hljs-number">1</span></span><span>, n + </span><span><span class="hljs-number">1</span></span><span>), partitions) \
    .</span><span><span class="hljs-built_in">map</span></span><span>(f) \
    .reduce(add)

</span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Pi is roughly %f"</span></span><span> % (</span><span><span class="hljs-number">4.0</span></span><span> * count / n))
spark.stop()
</span></span></code></div></div></pre>

<img width="687" height="446" alt="Screen Shot 2569-01-23 at 13 50 11" src="https://github.com/user-attachments/assets/b4a27d37-7918-4e83-9c96-d8e59ef7513c" />

<hr data-start="5258" data-end="5261">
<h2 data-start="5263" data-end="5278">Verification</h2>
<ul data-start="5280" data-end="5399">
<li data-start="5280" data-end="5323">
<p data-start="5282" data-end="5323">Check <strong data-start="5288" data-end="5304">Spark Web UI</strong> → Jobs / Executors</p>
</li>



<img width="685" height="326" alt="Screen Shot 2569-01-23 at 13 50 16" src="https://github.com/user-attachments/assets/9b32aeec-b4ed-4cd8-be07-ac491182ceff" />

<li data-start="5324" data-end="5370">
<p data-start="5326" data-end="5370">Confirm tasks are distributed across workers</p>
</li>
<li data-start="5371" data-end="5399">
<p data-start="5373" data-end="5399">Observe CPU &amp; memory usage</p>
</li>
</ul>
<hr data-start="5401" data-end="5404">
<h2 data-start="5406" data-end="5425">Next Exploration</h2>
<p data-start="5427" data-end="5439">Try varying:</p>
<ul data-start="5440" data-end="5513">
<li data-start="5440" data-end="5463">
<p data-start="5442" data-end="5463">Number of <strong data-start="5452" data-end="5463">workers</strong></p>
</li>
<li data-start="5464" data-end="5486">
<p data-start="5466" data-end="5486"><code data-start="5466" data-end="5486">SPARK_WORKER_CORES</code></p>
</li>
<li data-start="5487" data-end="5513">
<p data-start="5489" data-end="5513">Number of <strong data-start="5499" data-end="5513">partitions</strong></p>
</li>
</ul>
<p data-start="5515" data-end="5577">👉 Observe how execution time and resource utilization change.</p>