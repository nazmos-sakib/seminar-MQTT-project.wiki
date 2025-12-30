<p>Each rule follows this structure:</p>
<pre>
<code class="whitespace-pre! language-text"><span><span>user &lt;username&gt;
topic &lt;read|write|readwrite&gt; &lt;topic&gt;
</span></span>
</code></pre>
<ul data-start="1544" data-end="1712">
    <li data-start="1544" data-end="1610">
        <p data-start="1546" data-end="1610"><code data-start="1546" data-end="1552">user</code> → MQTT username (created earlier with <code data-start="1591" data-end="1609">mosquitto_passwd</code>)</p>
    </li>
    <li data-start="1611" data-end="1648">
        <p data-start="1613" data-end="1648"><code data-start="1613" data-end="1625">topic read</code> → client can subscribe</p>
    </li>
    <li data-start="1649" data-end="1685">
        <p data-start="1651" data-end="1685"><code data-start="1651" data-end="1664">topic write</code> → client can publish</p>
    </li>
    <li data-start="1686" data-end="1712">
        <p data-start="1688" data-end="1712"><code data-start="1688" data-end="1705">topic readwrite</code> → both</p>
    </li>
</ul> 

***

### Explanation of Each User Block  

<h4 data-start="1762" data-end="1808">1 <code data-start="1770" data-end="1788">sensor_machine01</code> (ESP32 Sensor Node)</h4>
<pre>
<code class="language-text"><span><span>user sensor_machine01
topic write factory/machine01/telemetry
topic write factory/machine01/alerts
topic write factory/machine01/status
</span></span></code></div></div></pre>
<p data-start="1959" data-end="1979"><strong data-start="1959" data-end="1979">What this means:</strong></p>
<ul data-start="1980" data-end="2100">
    <li data-start="1980" data-end="2018">
        <p data-start="1982" data-end="2018">This ESP32 can <strong data-start="1997" data-end="2018">only publish data</strong></p>
    </li>
    <li data-start="2019" data-end="2052">
        <p data-start="2021" data-end="2052">It cannot subscribe to anything</p>
    </li>
    <li data-start="2053" data-end="2100">
        <p data-start="2055" data-end="2100">It is restricted to <strong data-start="2075" data-end="2100">machine01 topics only</strong></p>
    </li>
</ul>
<p data-start="2102" data-end="2120"><strong data-start="2102" data-end="2120">Typical usage:</strong></p>
<ul data-start="2121" data-end="2246">
    <li data-start="2121" data-end="2175">
        <p data-start="2123" data-end="2175"><code data-start="2123" data-end="2134">telemetry</code> → temperature, smoke level, flame status</p>
    </li>
    <li data-start="2176" data-end="2205">
        <p data-start="2178" data-end="2205"><code data-start="2178" data-end="2186">alerts</code> → emergency events</p>
    </li>
    <li data-start="2206" data-end="2246">
        <p data-start="2208" data-end="2246"><code data-start="2208" data-end="2216">status</code> → online/offline, health info</p>
    </li>
</ul>
<p data-start="2248" data-end="2269"><strong data-start="2248" data-end="2269">Security benefit:</strong></p>
<ul data-start="2270" data-end="2350">
    <li data-start="2270" data-end="2308">
        <p data-start="2272" data-end="2308">This sensor <strong data-start="2284" data-end="2308">cannot read commands</strong></p>
    </li>
    <li data-start="2309" data-end="2350">
        <p data-start="2311" data-end="2350">It cannot interfere with other machines</p>
    </li>
</ul>
<hr data-start="2352" data-end="2355">

<h4 data-start="2357" data-end="2412">2 <code data-start="2365" data-end="2382">relay_machine01</code> (Actuator / Relay Controller)</h4>
<pre data-start="2414" data-end="2559"><code class="whitespace-pre! language-text"><span><span>user relay_machine01
topic read  factory/machine01/alerts
topic read  factory/machine01/commands
topic write factory/machine01/status
</span></span></code></pre>
<p data-start="2561" data-end="2581"><strong data-start="2561" data-end="2581">What this means:</strong></p>
<ul data-start="2582" data-end="2709">
    <li data-start="2582" data-end="2626">
        <p data-start="2584" data-end="2626">Can <strong data-start="2588" data-end="2603">read alerts</strong> (e.g., flame detected)</p>
    </li>
    <li data-start="2627" data-end="2670">
        <p data-start="2629" data-end="2670">Can <strong data-start="2633" data-end="2650">read commands</strong> (turn relay ON/OFF)</p>
    </li>
    <li data-start="2671" data-end="2709">
        <p data-start="2673" data-end="2709">Can <strong data-start="2677" data-end="2695">publish status</strong> (relay state)</p>
    </li>
</ul>
<p data-start="2711" data-end="2729"><strong data-start="2711" data-end="2729">Typical usage:</strong></p>
<ul data-start="2730" data-end="2807">
    <li data-start="2730" data-end="2766">
        <p data-start="2732" data-end="2766">ESP32 relay subscribes to commands</p>
    </li>
    <li data-start="2767" data-end="2807">
        <p data-start="2769" data-end="2807">Publishes confirmation or health state</p>
    </li>
</ul>
<h4 data-start="2814" data-end="2879">3 <code data-start="2822" data-end="2834">controller</code> (Central Control / Dashboard / Logic Engine)</h4>
<pre data-start="2881" data-end="3026"> <code class="whitespace-pre! language-text"><span><span>
user controller
topic read factory/+/telemetry
topic read factory/+/alerts
topic read factory/+/status
topic write factory/+/commands
</span></span></code> </pre>
<p data-start="3028" data-end="3060">This is a <strong data-start="3038" data-end="3059">privileged client</strong>.</p>
<h4 data-start="3062" data-end="3082">What <code data-start="3072" data-end="3075">+</code> means:</h4>
<ul data-start="3083" data-end="3229">
    <li data-start="3083" data-end="3119">
        <p data-start="3085" data-end="3119"><code data-start="3085" data-end="3088">+</code> is a <strong data-start="3094" data-end="3119">single-level wildcard</strong></p>
    </li>
    <li data-start="3120" data-end="3229">
        <p data-start="3122" data-end="3152"><code data-start="3122" data-end="3143">factory/+/telemetry</code> matches:</p>
        <ul data-start="3155" data-end="3229">
            <li data-start="3155" data-end="3186">
                <p data-start="3157" data-end="3186"><code data-start="3157" data-end="3186">factory/machine01/telemetry</code></p>
            </li>
            <li data-start="3189" data-end="3220">
                <p data-start="3191" data-end="3220"><code data-start="3191" data-end="3220">factory/machine02/telemetry</code></p>
            </li>
            <li data-start="3223" data-end="3229">
                <p data-start="3225" data-end="3229">etc.</p>
            </li>
        </ul>
    </li>
</ul>
<p data-start="3231" data-end="3263"><strong data-start="3231" data-end="3263">What this controller can do:</strong></p>
<ul data-start="3264" data-end="3373">
    <li data-start="3264" data-end="3302">
        <p data-start="3266" data-end="3302">Read telemetry from <strong data-start="3286" data-end="3302">all machines</strong></p>
    </li>
    <li data-start="3303" data-end="3338">
        <p data-start="3305" data-end="3338">Read alerts from <strong data-start="3322" data-end="3338">all machines</strong></p>
    </li>
    <li data-start="3339" data-end="3373">
        <p data-start="3341" data-end="3373">Send commands to <strong data-start="3358" data-end="3373">any machine</strong></p>
    </li>
</ul>
<p data-start="3375" data-end="3393"><strong data-start="3375" data-end="3393">Typical usage:</strong></p>
<ul data-start="3394" data-end="3466">
    <li data-start="3394" data-end="3416">
        <p data-start="3396" data-end="3416">Raspberry Pi service</p>
    </li>
    <li data-start="3417" data-end="3431">
        <p data-start="3419" data-end="3431">SCADA system</p>
    </li>
    <li data-start="3432" data-end="3447">
        <p data-start="3434" data-end="3447">Web dashboard</p>
    </li>
    <li data-start="3448" data-end="3466">
        <p data-start="3450" data-end="3466">Automation logic</p>
    </li>
</ul>
<hr data-start="3468" data-end="3471">
<h2 data-start="3473" data-end="3508">Topic Hierarchy Visualization</h2>
<p data-start="3510" data-end="3552">Your topic structure follows this pattern:</p>
<pre data-start="3554" data-end="3688"> code class="whitespace-pre! language-text"><span><span>factory/
 ├── machine01/
 │   ├── telemetry
 │   ├── alerts
 │   ├── status
 │   └── commands
 ├── machine02/
 │   └── ...
</span></span></code> </pre>
<p data-start="3690" data-end="3748">ACLs enforce <strong data-start="3703" data-end="3734">who can access which branch</strong> of this tree.</p>
<hr data-start="3750" data-end="3753">
<h2 data-start="3755" data-end="3804">Tell Mosquitto to Use the ACL File</h2>
<p data-start="3806" data-end="3852">Add this line to your Mosquitto configuration:</p>
<pre data-start="3854" data-end="3893"><code class="whitespace-pre! language-text"><span><span>acl_file /etc/mosquitto/acl
</span></span></code></pre>
<h3 data-start="3895" data-end="3915">Where to put it:</h3>
<p data-start="3916" data-end="3927">Usually in:</p>
<pre data-start="3928" data-end="3979"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> nano /etc/mosquitto/mosquitto.conf
</span></span></code></pre>
<p data-start="3980" data-end="3982">or</p>
<pre class="overflow-visible! px-0!" data-start="3983" data-end="4040"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> nano /etc/mosquitto/conf.d/security.conf
</span></span></code></pre>
<hr data-start="4042" data-end="4045">
<h2 data-start="4047" data-end="4070">Restart Mosquitto</h2>
<p data-start="4072" data-end="4109">After saving the ACL file and config:</p>
<pre class="overflow-visible! px-0!" data-start="4111" data-end="4155"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> systemctl restart mosquitto
</span></span></code></pre>
<p data-start="4157" data-end="4174">Check for errors:</p>
<pre class="overflow-visible! px-0!" data-start="4175" data-end="4218"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> systemctl status mosquitto
</span></span></code></pre>
<hr data-start="4220" data-end="4223">
<h2 data-start="4225" data-end="4261">How to Verify ACLs Are Working</h2>
<h3 data-start="4263" data-end="4280">Example test:</h3>
<pre class="overflow-visible! px-0!" data-start="4281" data-end="4381"><code class="whitespace-pre! language-bash"><span><span>mosquitto_pub -u sensor_machine01 -P password \
-t factory/machine02/telemetry -m </span><span><span class="hljs-string">"test"</span></span><span>
</span></span></code></pre>
<p data-start="4383" data-end="4390">Result:</p>
<ul data-start="4391" data-end="4471">
    <li data-start="4391" data-end="4433">
        <p data-start="4393" data-end="4433"><strong data-start="4393" data-end="4433">Connection refused or not authorized</strong></p>
    </li>
    <li data-start="4434" data-end="4471">
        <p data-start="4436" data-end="4471">This confirms ACL enforcement works</p>
    </li>
</ul>
<hr data-start="4473" data-end="4476">
<h2 data-start="4478" data-end="4498">10. Key Takeaways</h2>
<ul data-start="4500" data-end="4709">
    <li data-start="4500" data-end="4552">
        <p data-start="4502" data-end="4552"><strong data-start="4502" data-end="4524">ACLs are mandatory</strong> for secure MQTT deployments</p>
    </li>
    <li data-start="4553" data-end="4604">
        <p data-start="4555" data-end="4604">Each device gets <strong data-start="4572" data-end="4604">minimum required permissions</strong></p>
    </li>
    <li data-start="4605" data-end="4653">
        <p data-start="4607" data-end="4653">Topic isolation prevents accidents and attacks</p>
    </li>
    <li data-start="4654" data-end="4709">
        <p data-start="4656" data-end="4709">Mosquitto enforces ACLs automatically once configured</p>
    </li>
</ul>