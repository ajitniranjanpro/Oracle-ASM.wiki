## 1. What is Performance Tuning?

Performance tuning is the process of identifying performance bottlenecks and optimizing the system so that the database works efficiently.

> **Simple definition:**

> Performance tuning is the process of improving database performance by optimizing queries, memory, I/O operations, and database configuration.




<html>
<body>
<!--StartFragment--><div class="relative basis-auto flex-col -mb-(--composer-overlap-px) [--composer-overlap-px:28px] grow flex"><div class="flex flex-col text-sm pb-25"><article class="text-token-text-primary w-full focus:outline-none [--shadow-height:45px] has-data-writing-block:pointer-events-none has-data-writing-block:-mt-(--shadow-height) has-data-writing-block:pt-(--shadow-height) [&amp;:has([data-writing-block])&gt;*]:pointer-events-auto scroll-mt-[calc(var(--header-height)+min(200px,max(70px,20svh)))]" tabindex="-1" dir="auto" data-turn-id="request-WEB:1c13f581-b086-4c0e-93b1-3bc899c0cb5e-1" data-testid="conversation-turn-2" data-scroll-anchor="true" data-turn="assistant"><div class="text-base my-auto mx-auto pb-10 [--thread-content-margin:var(--thread-content-margin-xs,calc(var(--spacing)*4))] @w-sm/main:[--thread-content-margin:var(--thread-content-margin-sm,calc(var(--spacing)*6))] @w-lg/main:[--thread-content-margin:var(--thread-content-margin-lg,calc(var(--spacing)*16))] px-(--thread-content-margin)"><div tabindex="-1" class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col agent-turn"><div class="flex max-w-full flex-col gap-4 grow"><div data-message-author-role="assistant" data-message-id="037c2c34-d3e8-4f84-8444-52816e4970b3" dir="auto" data-message-model-slug="gpt-5-3" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-1"><div class="flex w-full flex-col gap-1 empty:hidden"><div class="markdown prose dark:prose-invert w-full wrap-break-word dark markdown-new-styling"><h2 data-section-id="2peicb" data-start="783" data-end="823">2. Why Performance Tuning is Required</h2>
<p data-start="825" data-end="854">Common problems in databases:</p>
<ul data-start="856" data-end="977">
<li data-section-id="uvk3x" data-start="856" data-end="874">
<p data-start="858" data-end="874">Slow SQL queries</p>
</li>
<li data-section-id="189w9c5" data-start="875" data-end="891">
<p data-start="877" data-end="891">High CPU usage</p>
</li>
<li data-section-id="pkc4l1" data-start="892" data-end="912">
<p data-start="894" data-end="912">Excessive disk I/O</p>
</li>
<li data-section-id="toj4iz" data-start="913" data-end="942">
<p data-start="915" data-end="942">Locking and blocking issues</p>
</li>
<li data-section-id="kk63bf" data-start="943" data-end="961">
<p data-start="945" data-end="961">Memory shortages</p>
</li>
<li data-section-id="1hjtmb8" data-start="962" data-end="977">
<p data-start="964" data-end="977">Poor indexing</p>
</li>
</ul>
<p data-start="979" data-end="994">Without tuning:</p>
<ul data-start="996" data-end="1078">
<li data-section-id="1im2db9" data-start="996" data-end="1022">
<p data-start="998" data-end="1022">Applications become slow</p>
</li>
<li data-section-id="q36yqa" data-start="1023" data-end="1048">
<p data-start="1025" data-end="1048">Users experience delays</p>
</li>
<li data-section-id="1ba4zle" data-start="1049" data-end="1078">
<p data-start="1051" data-end="1078">System resources get wasted</p>
</li>
</ul>
<hr data-start="1080" data-end="1083">
<h2 data-section-id="1cyvy7p" data-start="1085" data-end="1122">3. Key Areas of Performance Tuning</h2>
<p data-start="1124" data-end="1183">Oracle performance tuning mainly focuses on <strong data-start="1168" data-end="1182">five areas</strong>:</p>
<h3 data-section-id="1jp4n0w" data-start="1185" data-end="1209">1️⃣ SQL Query Tuning</h3>
<p data-start="1210" data-end="1264">Most performance issues come from <strong data-start="1244" data-end="1263">bad SQL queries</strong>.</p>
<p data-start="1266" data-end="1275">Examples:</p>
<ul data-start="1276" data-end="1325">
<li data-section-id="ifkvms" data-start="1276" data-end="1293">
<p data-start="1278" data-end="1293">Missing indexes</p>
</li>
<li data-section-id="1eubz2h" data-start="1294" data-end="1312">
<p data-start="1296" data-end="1312">Full table scans</p>
</li>
<li data-section-id="jpe4d7" data-start="1313" data-end="1325">
<p data-start="1315" data-end="1325">Poor joins</p>
</li>
</ul>
<p data-start="1327" data-end="1349">Example problem query:</p>
<pre class="overflow-visible! px-0!" data-start="1351" data-end="1410"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼn">SELECT</span><span> </span><span class="ͼn">*</span><span> </span><span class="ͼn">FROM</span><span> employees </span><span class="ͼn">WHERE</span><span> employee_id </span><span class="ͼn">=</span><span> </span><span class="ͼq">100</span><span>;</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1412" data-end="1483">If no index exists on <code data-start="1434" data-end="1447">employee_id</code>, Oracle scans the <strong data-start="1466" data-end="1482">entire table</strong>.</p>
<p data-start="1485" data-end="1494">Solution:</p>
<pre class="overflow-visible! px-0!" data-start="1496" data-end="1554"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼn">CREATE</span><span> INDEX emp_idx </span><span class="ͼn">ON</span><span> employees(employee_id);</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1556" data-end="1559">
<h3 data-section-id="164m5w6" data-start="1561" data-end="1582">2️⃣ Memory Tuning</h3>
<p data-start="1584" data-end="1614">Oracle uses memory areas like:</p>
<ul data-start="1616" data-end="1678">
<li data-section-id="1dnmfz9" data-start="1616" data-end="1646">
<p data-start="1618" data-end="1646"><strong data-start="1618" data-end="1646">SGA (System Global Area)</strong></p>
</li>
<li data-section-id="1y0n5mf" data-start="1647" data-end="1678">
<p data-start="1649" data-end="1678"><strong data-start="1649" data-end="1678">PGA (Program Global Area)</strong></p>
</li>
</ul>
<p data-start="1680" data-end="1701">Important components:</p>
<ul data-start="1703" data-end="1762">
<li data-section-id="uek4is" data-start="1703" data-end="1717">
<p data-start="1705" data-end="1717">Buffer Cache</p>
</li>
<li data-section-id="1pubbgd" data-start="1718" data-end="1731">
<p data-start="1720" data-end="1731">Shared Pool</p>
</li>
<li data-section-id="17qh06h" data-start="1732" data-end="1744">
<p data-start="1734" data-end="1744">Large Pool</p>
</li>
<li data-section-id="17a9ckw" data-start="1745" data-end="1762">
<p data-start="1747" data-end="1762">Redo Log Buffer</p>
</li>
</ul>
<p data-start="1764" data-end="1822">If memory is not configured properly, queries become slow.</p>
<p data-start="1824" data-end="1843">Example parameters:</p>
<pre class="overflow-visible! px-0!" data-start="1845" data-end="1884"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>SGA_TARGET</span><br><span>PGA_AGGREGATE_TARGET</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1886" data-end="1889">
<h3 data-section-id="9j4u3j" data-start="1891" data-end="1909">3️⃣ I/O Tuning</h3>
<p data-start="1911" data-end="1970">Disk I/O is usually the <strong data-start="1935" data-end="1969">biggest performance bottleneck</strong>.</p>
<p data-start="1972" data-end="1981">Problems:</p>
<ul data-start="1983" data-end="2063">
<li data-section-id="rmzl65" data-start="1983" data-end="2008">
<p data-start="1985" data-end="2008">Datafiles on slow disks</p>
</li>
<li data-section-id="xefg9z" data-start="2009" data-end="2032">
<p data-start="2011" data-end="2032">Too many reads/writes</p>
</li>
<li data-section-id="1gsc4q2" data-start="2033" data-end="2063">
<p data-start="2035" data-end="2063">Poor tablespace distribution</p>
</li>
</ul>
<p data-start="2065" data-end="2075">Solutions:</p>
<ul data-start="2077" data-end="2161">
<li data-section-id="1wazzvp" data-start="2077" data-end="2097">
<p data-start="2079" data-end="2097">Use faster storage</p>
</li>
<li data-section-id="16oovbc" data-start="2098" data-end="2132">
<p data-start="2100" data-end="2132">Separate redo logs and datafiles</p>
</li>
<li data-section-id="1ur2ssx" data-start="2133" data-end="2161">
<p data-start="2135" data-end="2161">Optimize tablespace layout</p>
</li>
</ul>
<hr data-start="2163" data-end="2166">
<h3 data-section-id="33ptz5" data-start="2168" data-end="2201">4️⃣ Database Structure Tuning</h3>
<p data-start="2203" data-end="2217">This includes:</p>
<ul data-start="2219" data-end="2288">
<li data-section-id="ct6knr" data-start="2219" data-end="2239">
<p data-start="2221" data-end="2239">Index optimization</p>
</li>
<li data-section-id="143qn0n" data-start="2240" data-end="2261">
<p data-start="2242" data-end="2261">Partitioning tables</p>
</li>
<li data-section-id="1uk1akq" data-start="2262" data-end="2288">
<p data-start="2264" data-end="2288">Proper tablespace design</p>
</li>
</ul>
<p data-start="2290" data-end="2298">Example:</p>
<p data-start="2300" data-end="2341">Large tables should use <strong data-start="2324" data-end="2340">partitioning</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="2343" data-end="2439"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>Sales Table</span><br><span>   |</span><br><span>   |---- 2023 Partition</span><br><span>   |---- 2024 Partition</span><br><span>   |---- 2025 Partition</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="2441" data-end="2473">This improves query performance.</p>
<hr data-start="2475" data-end="2478">
<h3 data-section-id="zt12ne" data-start="2480" data-end="2507">5️⃣ Wait Event Analysis</h3>
<p data-start="2509" data-end="2558">Oracle sessions sometimes <strong data-start="2535" data-end="2557">wait for resources</strong>.</p>
<p data-start="2560" data-end="2573">Common waits:</p>
<ul data-start="2575" data-end="2669">
<li data-section-id="clrchf" data-start="2575" data-end="2602">
<p data-start="2577" data-end="2602"><code data-start="2577" data-end="2602">db file sequential read</code></p>
</li>
<li data-section-id="gb8m4d" data-start="2603" data-end="2629">
<p data-start="2605" data-end="2629"><code data-start="2605" data-end="2629">db file scattered read</code></p>
</li>
<li data-section-id="zdco4t" data-start="2630" data-end="2647">
<p data-start="2632" data-end="2647"><code data-start="2632" data-end="2647">log file sync</code></p>
</li>
<li data-section-id="xlckel" data-start="2648" data-end="2669">
<p data-start="2650" data-end="2669"><code data-start="2650" data-end="2669">buffer busy waits</code></p>
</li>
</ul>
<p data-start="2671" data-end="2702">DBAs analyze wait events using:</p>
<pre class="overflow-visible! px-0!" data-start="2704" data-end="2743"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>AWR Report</span><br><span>ASH Report</span><br><span>Statspack</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2745" data-end="2748">
<h2 data-section-id="h0djtx" data-start="2750" data-end="2786">4. Performance Tuning Methodology</h2>
<p data-start="2788" data-end="2814">A typical tuning approach:</p>
<h3 data-section-id="1cng5c9" data-start="2816" data-end="2848">Step 1: Identify the Problem</h3>
<p data-start="2849" data-end="2887">Check slow queries or system slowdown.</p>
<p data-start="2889" data-end="2895">Tools:</p>
<pre class="overflow-visible! px-0!" data-start="2896" data-end="2937"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>AWR Report</span><br><span>ASH Report</span><br><span>SQL Monitor</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2939" data-end="2942">
<h3 data-section-id="16s736v" data-start="2944" data-end="2975">Step 2: Find the Bottleneck</h3>
<p data-start="2977" data-end="2998">Possible bottlenecks:</p>
<ul data-start="3000" data-end="3047">
<li data-section-id="1o4e26" data-start="3000" data-end="3005">
<p data-start="3002" data-end="3005">CPU</p>
</li>
<li data-section-id="1ti1j0p" data-start="3006" data-end="3014">
<p data-start="3008" data-end="3014">Memory</p>
</li>
<li data-section-id="14n7t5g" data-start="3015" data-end="3025">
<p data-start="3017" data-end="3025">Disk I/O</p>
</li>
<li data-section-id="ehat12" data-start="3026" data-end="3035">
<p data-start="3028" data-end="3035">Network</p>
</li>
<li data-section-id="dfmt9o" data-start="3036" data-end="3047">
<p data-start="3038" data-end="3047">SQL query</p>
</li>
</ul>
<hr data-start="3049" data-end="3052">
<h3 data-section-id="1xjfmly" data-start="3054" data-end="3092">Step 3: Analyze SQL Execution Plan</h3>
<p data-start="3094" data-end="3098">Use:</p>
<pre class="overflow-visible! px-0!" data-start="3100" data-end="3194"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>EXPLAIN PLAN </span><span class="ͼn">FOR</span><br><span class="ͼn">SELECT</span><span> </span><span class="ͼn">*</span><span> </span><span class="ͼn">FROM</span><span> employees;</span><br><br><span class="ͼn">SELECT</span><span> </span><span class="ͼn">*</span><span> </span><span class="ͼn">FROM</span><span> </span><span class="ͼn">TABLE</span><span>(DBMS_XPLAN.DISPLAY);</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="3196" data-end="3237">This shows how Oracle executes the query.</p>
<hr data-start="3239" data-end="3242">
<h3 data-section-id="uo6dmn" data-start="3244" data-end="3275">Step 4: Optimize the System</h3>
<p data-start="3277" data-end="3294">Possible actions:</p>
<ul data-start="3296" data-end="3381">
<li data-section-id="p1bqys" data-start="3296" data-end="3312">
<p data-start="3298" data-end="3312">Create indexes</p>
</li>
<li data-section-id="3bgz2k" data-start="3313" data-end="3326">
<p data-start="3315" data-end="3326">Rewrite SQL</p>
</li>
<li data-section-id="om7hm5" data-start="3327" data-end="3344">
<p data-start="3329" data-end="3344">Increase memory</p>
</li>
<li data-section-id="1fqs50r" data-start="3345" data-end="3363">
<p data-start="3347" data-end="3363">Add partitioning</p>
</li>
<li data-section-id="1qpenq0" data-start="3364" data-end="3381">
<p data-start="3366" data-end="3381">Tune parameters</p>
</li>
</ul>
<hr data-start="3383" data-end="3386">
<h3 data-section-id="1me3o4v" data-start="3388" data-end="3419">Step 5: Monitor Performance</h3>
<p data-start="3421" data-end="3442">Use monitoring tools:</p>
<pre class="overflow-visible! px-0!" data-start="3444" data-end="3487"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>Enterprise Manager</span><br><span>AWR</span><br><span>ASH</span><br><span>V$ views</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="3489" data-end="3497">Example:</p>
<pre class="overflow-visible! px-0!" data-start="3499" data-end="3585"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼn">SELECT</span><span> </span><span class="ͼn">*</span><span> </span><span class="ͼn">FROM</span><span> V$</span><span class="ͼn">SESSION</span><span>;</span><br><span class="ͼn">SELECT</span><span> </span><span class="ͼn">*</span><span> </span><span class="ͼn">FROM</span><span> V$</span><span class="ͼn">SQL</span><span>;</span><br><span class="ͼn">SELECT</span><span> </span><span class="ͼn">*</span><span> </span><span class="ͼn">FROM</span><span> V$SYSTEM_EVENT;</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3587" data-end="3590">
<h2 data-section-id="5nbxjo" data-start="3592" data-end="3629">5. Oracle Performance Tuning Tools</h2>
<p data-start="3631" data-end="3656">Important tools for DBAs:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Tool | Purpose
-- | --
AWR Report | System performance snapshot
ASH Report | Active session analysis
SQL Trace | SQL execution tracking
TKPROF | Trace analysis
EXPLAIN PLAN | SQL execution plan
ADDM | Automatic diagnostic

</div></div>
<hr data-start="3916" data-end="3919">
<h2 data-section-id="6fviy8" data-start="3921" data-end="3958">6. Example Performance Tuning Flow</h2>
<pre class="overflow-visible! px-0!" data-start="3960" data-end="4094"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>User Query</span><br><span>    ↓</span><br><span>SQL Execution</span><br><span>    ↓</span><br><span>Oracle Optimizer</span><br><span>    ↓</span><br><span>Execution Plan</span><br><span>    ↓</span><br><span>Disk / Memory Access</span><br><span>    ↓</span><br><span>Performance Result</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="4096" data-end="4142">If performance is slow → DBA tunes the system.</p>
<hr data-start="4144" data-end="4147">
<h2 data-section-id="1nxmio7" data-start="4149" data-end="4188">7. Golden Rule of Performance Tuning</h2>
<p data-start="4190" data-end="4246"><strong data-start="4190" data-end="4246">80–90% performance issues come from bad SQL queries.</strong></p>
<p data-start="4248" data-end="4303">So always tune <strong data-start="4263" data-end="4276">SQL first</strong>, then database parameters.</p>
<hr data-start="4305" data-end="4308">
<p data-start="4310" data-end="4342">✅ <strong data-start="4312" data-end="4342">Short Interview Definition</strong></p>
<blockquote data-start="4344" data-end="4567">
<p data-start="4346" data-end="4567">Performance tuning is the process of identifying and resolving performance bottlenecks in a database by optimizing SQL queries, memory usage, indexing, and system resources to improve overall response time and throughput.</p>
</blockquote>
<hr data-start="4569" data-end="4572">
<p data-start="4574" data-end="4691">If you want, I can also explain <strong data-start="4606" data-end="4680">Oracle Performance Tuning Architecture (very important for interviews)</strong> including:</p>
<ul data-start="4693" data-end="4770">
<li data-section-id="nl49x8" data-start="4693" data-end="4708">
<p data-start="4695" data-end="4708">Wait Events</p>
</li>
<li data-section-id="1bdfmoi" data-start="4709" data-end="4723">
<p data-start="4711" data-end="4723">Time Model</p>
</li>
<li data-section-id="33bqwz" data-start="4724" data-end="4737">
<p data-start="4726" data-end="4737">Optimizer</p>
</li>
<li data-section-id="1q6dp8p" data-start="4738" data-end="4756">
<p data-start="4740" data-end="4756">Execution Plan</p>
</li>
<li data-section-id="15at09l" data-start="4757" data-end="4770">
<p data-start="4759" data-end="4770">AWR / ASH</p>
</li>
</ul>
<p data-start="4772" data-end="4823" data-is-last-node="" data-is-only-node="">with a <strong data-start="4779" data-end="4823" data-is-last-node="">simple diagram that interviewers expect.</strong></p></div></div></div></div><div class="z-0 flex min-h-[46px] justify-start"></div><div class="mt-3 w-full empty:hidden"><div class="text-center"></div></div></div></div></article></div><div aria-hidden="true" data-edge="true" class="pointer-events-none h-px w-px absolute bottom-0"></div></div><div id="thread-bottom-container" class="sticky bottom-0 group/thread-bottom-container relative isolate z-10 w-full basis-auto has-data-has-thread-error:pt-2 has-data-has-thread-error:[box-shadow:var(--sharp-edge-bottom-shadow)] md:border-transparent md:pt-0 dark:border-white/20 md:dark:border-transparent print:hidden content-fade single-line flex flex-col"><div class="relative h-0"><div><button class="cursor-pointer absolute z-30 rounded-full bg-clip-padding border text-token-text-secondary border-token-border-default end-1/2 translate-x-1/2 bg-token-main-surface-primary w-8 h-8 flex items-center justify-center print:hidden bottom-[calc(100%+6*var(--spacing)+var(--thread-scroll-to-bottom-banner-offset,0px))]"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" class="icon text-token-text-primary"><use href="/cdn/assets/sprites-core-il7yfj1b.svg#ac89a7" fill="currentColor"></use></svg></button></div></div><div id="thread-bottom"><div><div class="text-base mx-auto [--thread-content-margin:var(--thread-content-margin-xs,calc(var(--spacing)*4))] @w-sm/main:[--thread-content-margin:var(--thread-content-margin-sm,calc(var(--spacing)*6))] @w-lg/main:[--thread-content-margin:var(--thread-content-margin-lg,calc(var(--spacing)*16))] px-(--thread-content-margin)"><div class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 mb-[var(--thread-component-gap,1rem)]"><div class="flex justify-center empty:hidden"></div><div class="pointer-events-auto relative z-1 flex h-(--composer-container-height,100%) max-w-full flex-(--composer-container-flex,1) flex-col"><grammarly-extension data-grammarly-shadow-root="true" class="dnXmp"></grammarly-extension><grammarly-extension data-grammarly-shadow-root="true" class="dnXmp"></grammarly-extension><div class="absolute start-0 end-0 bottom-full z-20"></div><form class="group/composer w-full" data-type="unified-composer"><div class="hidden"><input multiple="" tabindex="-1" type="file"></div><div class=""><div class="bg-token-bg-primary corner-superellipse/1.1 cursor-text overflow-clip bg-clip-padding p-2.5 contain-inline-size motion-safe:transition-colors motion-safe:duration-200 motion-safe:ease-in-out dark:bg-[#303030] grid grid-cols-[auto_1fr_auto] [grid-template-areas:'header_header_header'_'leading_primary_trailing'_'._footer_.'] group-data-expanded/composer:[grid-template-areas:'header_header_header'_'primary_primary_primary'_'leading_footer_trailing'] shadow-short-composer" data-composer-surface="true"><div class="-my-2.5 flex min-h-14 items-center overflow-x-hidden px-1.5 [grid-area:primary] group-data-expanded/composer:mb-0 group-data-expanded/composer:px-2.5"><div class="wcDTda_prosemirror-parent text-token-text-primary max-h-[max(30svh,5rem)] max-h-52 min-h-[var(--deep-research-composer-extra-height,unset)] flex-1 overflow-auto [scrollbar-width:thin] default-browser vertical-scroll-fade-mask"><textarea class="wcDTda_fallbackTextarea" name="prompt-textarea" placeholder="Ask anything" data-virtualkeyboard="true"></textarea><div contenteditable="true" translate="no" class="ProseMirror" id="prompt-textarea" data-virtualkeyboard="true" role="textbox" aria-multiline="true" spellcheck="false"></div></div></div></div></div></form></div></div></div></div></div></div><!--EndFragment-->
</body>
</html>