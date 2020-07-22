# 适用：联想⼩新 2019 PRO13 、 2019 PRO13S 、 2020 PRO13

<details>
<summary><font size=5>1.我的小新pro13 能“黑”苹果吗</font></summary>
<fieldset>
    <legend><font size=3x>目前支持的机型</font></legend>
    <dl>
        <dt>小新Pro13 2019 Intel版(PRO13 i5 i7)</dt>
    </dl>
    <dl>
        <dt>小新Pro13 2019 Intel版(PRO13S)</dt>
    </dl>
    <dl>
        <dt>小新Pro13 2020 Intel版(PRO13 i5 i7)</dt>
    </dl>
    <dl>
        <dt>小新Pro13 2020 Intel版(PRO13S)</dt>
    </dl>
</fieldset>
<fieldset>
    <legend><font size=3x>目前不支持的机型</font></legend>
    <dl>
        <dt>小新Pro13 2020锐龙版(R5-4600U)</dt>
    </dl>
    <dl>
        <dt>小新Pro13 2020锐龙版(R7-4800U)</dt>
    </dl>
</fieldset>
</details>

<br>

<details>
<summary><font size=5>2.我的小新pro13 黑苹果要用哪个 EFI？</font></summary>
<p>目前 <code>EFI</code>的选择主要与 <font color=red>CPUID</font> 、<font color=red>DVMT</font> 有关</p>
<fieldset>
    <legend><font size=3x>查看本机CPUID</font></legend>
    <details>
        <summary>A.<code>Windows</code> 下</summary>
        <dl>
            <dt><code>Windows</code> 下 <code>CMD</code> 输入查看 <code>CPUID</code>:</dt>
            <dd>
                <code>wmic cpu get processorid</code>
            </dd>
        </dl>
    </details>
    <details>
        <summary>B.<code>macOS</code> 下</summary>
        <dl>
            <dt><code>macOS</code> 下 打开软件 使用 <code>Hackintool.app</code><a href="https://github.com/headkaze/Hackintool/releases/latest/download/Hackintool.zip" _target="blank">(下载地址)</a> -> <code>工具</code>，点击底部图标列<code>第一个</code>(鼠标悬浮图标上面提示<code>从AppleIntelInfo中获取</code>)，输入密码:</dt>
            <dd>
                找到<code>Processor Signature</code>右边👉即可
                <img src="./images/macOS_CPUID.png">
            </dd>
        </dl>
    </details>
    <details>
        <summary>C.i5 和 i7 的<code>CPUID</code></summary>
        <dl>
            <dt>i5 和 i7 的CPUID</dt>
            <dd>
                <p>i5：<code>BFEBFBFF000806EC(0x0806EC)</code></p>
                <p>i7：<code>BFEBFBFF000A0660(0x0A0660)</code></p> 
                <p>PS: i5显示 <code>0x0A0660</code> 当<code>i7</code>的处理</p>  
            </dd>
        </dl>
    </details>
    <details>
        <summary>D.部分特殊的 i5 和 i7 的<code>处理</code></summary>
        <dl>
            <dt>部分特殊的 i5 和 i7 的处理</dt>
            <dd>
                <details>
                    <summary><code>Clover</code></summary>
                    <dl>
                        <dt>config.plist: </dt>
                        <dd>   
                            <p><code>KernelAndKextPatches/FakeCPUID：0x0806EB</code></p>
                            <img src="./images/clover_cpuid.png">
                            或者
                            <img src="./images/clover_cpuid_1.png">
                        </dd>
                    </dl>
                </details>
                <details>
                    <summary><code>OC</code></summary>
                    <dl>
                        <dt>config.plist: </dt>
                        <dd>
                            <p>
                                <code>Kernel/Emulate/Cpuid1Data：EC060800 00000000 00000000 00000000 </code>
                            </p>
                            <p>
                                <code>Kernel/Emulate/Cpuid1Mask：FFFFFFFF 00000000 00000000 00000000 </code>
                            </p>
                            <img src="./images/oc_cpuid_0.png">
                            或
                            <img src="./images/oc_cpuid_1.png">
                            或
                            <img src="./images/oc_cpuid_2.png">
                            或
                            <img src="./images/oc_cpuid_3.png">
                        </dd>
                    </dl>
                </details>  
            </dd>
        </dl>
    </details>
</fieldset>
<br>
<fieldset>
    <legend><font size=3x>DVMT 补丁</font></legend>
    <details open="open">
    <dl>
        以下OC、Clover 仅支持macOS版本到15.6，即15.0～15.6；<br>测试版BIOS修改不分macOS 版本
    </dl>
    </details>
    <details>
        <summary>E.<code>Clover</code></summary>
        <dl>
            <dt>config.plist: </dt>
            <dd>
                <pre>
<code>
&lt;key&gt;KextsToPatch&lt;key&gt;
&lt;array&gt;
    &lt;dict&gt;
        &lt;key&gt;Comment&lt;key&gt;
        &lt;string&gt;DVMT for AppleIntelCFLGraphicsFramebuffer﻿ (Credits DalianSky) for 10.15.x&lt;string&gt;
        &lt;key&gt;Disabled&lt;key&gt;
        &lt;false&gt;
        &lt;key&gt;Find&lt;key&gt;
        &lt;data&gt;D4KnAwAA&lt;data&gt;
        &lt;key&gt;InfoPlistPatch&lt;key&gt;
        &lt;false&gt;
        &lt;key&gt;MatchOS&lt;key&gt;
        &lt;string&gt;10.15,10.15.1,10.15.2,10.15.3&lt;string&gt;
        &lt;key&gt;Name&lt;key&gt;
        &lt;string&gt;AppleIntelCFLGraphicsFramebuffer&lt;string&gt;
        &lt;key&gt;Replace&lt;key&gt;
        &lt;data&gt;D4IAAAAA&lt;data&gt;
    &lt;dict&gt;
    &lt;dict&gt;
        &lt;key&gt;Comment&lt;key&gt;
        &lt;string&gt;DVMT for AppleIntelCFLGraphicsFramebuffer﻿ (Credits DalianSky) for 10.15.x&lt;string&gt;
        &lt;key&gt;Disabled&lt;key&gt;
        &lt;false&gt;
        &lt;key&gt;Find&lt;key&gt;
        &lt;data&gt;D4KPAwAA&lt;data&gt;
        &lt;key&gt;InfoPlistPatch&lt;key&gt;
        &lt;false&gt;
        &lt;key&gt;MatchOS&lt;key&gt;
        &lt;string&gt;10.15.4,10.15.5,10.15.6&lt;string&gt;
        &lt;key&gt;Name&lt;key&gt;
        &lt;string&gt;AppleIntelCFLGraphicsFramebuffer&lt;string&gt;
        &lt;key&gt;Replace&lt;key&gt;
        &lt;data&gt;D4IAAAAA&lt;data&gt;
    &lt;dict&gt;
&lt;array&gt;
</code>
                </pre>
                <p>
                    <img src="./images/Clover_DVMT_PATCH_0.png">
                    或
                    <img src="./images/Clover_DVMT_PATCH_1.png">
                </p>
            </dd>
        </dl>
    </details>
    <details>
        <summary>F.<code>OC</code></summary>
        <dl>
            <dt>config.plist: </dt>
            <dd>
                <pre>
<code>
&lt;key&gt;Patch&lt;key&gt;
&lt;array&gt;
    &lt;dict&gt;	
        &lt;key&gt;Base&lt;key&gt;	
        &lt;string&gt;&lt;string&gt;	
        &lt;key&gt;Comment&lt;key&gt;	
        &lt;string&gt;DVMTpatch-10.15-10.15.1-10.15.2-10.15.3&lt;string&gt;	
        &lt;key&gt;Count&lt;key&gt;	
        &lt;integer&gt;0&lt;integer&gt;	
        &lt;key&gt;Enabled&lt;key&gt;	
        &lt;true&gt;	
        &lt;key&gt;Find&lt;key&gt;	
        &lt;data&gt;	
        D4KnAwAA	
        &lt;data&gt;	
        &lt;key&gt;Identifier&lt;key&gt;	
        &lt;string&gt;com.apple.driver.AppleIntelCFLGraphicsFramebuffer&lt;string&gt;	
        &lt;key&gt;Limit&lt;key&gt;	
        &lt;integer&gt;0&lt;integer&gt;	
        &lt;key&gt;Mask&lt;key&gt;	
        &lt;data&gt;	
        &lt;data&gt;	
        &lt;key&gt;MaxKernel&lt;key&gt;	
        &lt;string&gt;19.3.0&lt;string&gt;	
        &lt;key&gt;MinKernel&lt;key&gt;	
        &lt;string&gt;&lt;string&gt;	
        &lt;key&gt;Replace&lt;key&gt;	
        &lt;data&gt;	
        D4IAAAAA	
        &lt;data&gt;	
        &lt;key&gt;ReplaceMask&lt;key&gt;	
        &lt;data&gt;	
        &lt;data&gt;	
        &lt;key&gt;Skip&lt;key&gt;	
        &lt;integer&gt;0&lt;integer&gt;	
    &lt;dict&gt;	
    &lt;dict&gt;	
        &lt;key&gt;Base&lt;key&gt;	
        &lt;string&gt;&lt;string&gt;	
        &lt;key&gt;Comment&lt;key&gt;	
        &lt;string&gt;DVMTpatch-10.15.4,10.15.5,10.15.6&lt;string&gt;	
        &lt;key&gt;Count&lt;key&gt;	
        &lt;integer&gt;0&lt;integer&gt;	
        &lt;key&gt;Enabled&lt;key&gt;	
        &lt;true&gt;	
        &lt;key&gt;Find&lt;key&gt;	
        &lt;data&gt;	
        D4KPAwAA	
        &lt;data&gt;	
        &lt;key&gt;Identifier&lt;key&gt;	
        &lt;string&gt;com.apple.driver.AppleIntelCFLGraphicsFramebuffer&lt;string&gt;	
        &lt;key&gt;Limit&lt;key&gt;	
        &lt;integer&gt;0&lt;integer&gt;	
        &lt;key&gt;Mask&lt;key&gt;	
        &lt;data&gt;	
        &lt;data&gt;	
        &lt;key&gt;MaxKernel&lt;key&gt;	
        &lt;string&gt;19.6.0&lt;string&gt;	
        &lt;key&gt;MinKernel&lt;key&gt;	
        &lt;string&gt;19.4.0&lt;string&gt;	
        &lt;key&gt;Replace&lt;key&gt;	
        &lt;data&gt;	
        D4IAAAAA	
        &lt;data&gt;	
        &lt;key&gt;ReplaceMask&lt;key&gt;	
        &lt;data&gt;	
        &lt;data&gt;	
        &lt;key&gt;Skip&lt;key&gt;	
        &lt;integer&gt;0&lt;integer&gt;	
    &lt;dict&gt;
&lt;array&gt;
</code>
                </pre>
                <p>
                    <img src="./images/OC_DVMT_PATCH_0.png">
                    或
                    <img src="./images/OC_DVMT_PATCH_1.png">
                </p>
            </dd>
        </dl>
    </details>
    <details>
        <summary>G.<code>测试版 BIOS</code></summary>
        <dl>
            <dt><h2>申明：刷测试版BIOS，出现任何后果，后果自负</h2></dt>
            <dd>
                 下载地址，以及 来源说明：
                 <p><a href="https://github.com/daliansky/XiaoXinPro-13-hackintosh/releases/tag/v2.1.3" _target="blank">测试版 BIOS 下载地址 ( CLCN32WW.DPC10.rar
)</a></p>
                 <p><a href="https://weibo.com/1715518577/J6F70jS9l" _target="blank">来源1 https://weibo.com/1715518577/J6F70jS9l (需要登陆微博)</a><br>
                 <a href="http://t.cn/A6L4v5jg" _target="blank">来源2 http://t.cn/A6L4v5jg</a></p>
                 <p><h2>解锁 DVMT 、 CFG 【或参考@Donald 《修改DVMT Pre-Allocated数值⽅法》】:</h2></p>

<p>DVMT =64M；位置：Advanced -> System Agent -> Graphics Configura -> DVMT PreAllocated</p>
<p>CFG =disable；位置：Advanced -> Power Performanc -> CPU Power Manage -> CPU
Lock Configura</p>
            </dd>
        </dl>
    </detaiils>
</fieldset>
</details>




