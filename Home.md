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
<summary><font size=5>2.我的小新pro13 黑苹果要哪个 EFI？</font></summary>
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
    <details>
        <summary><code>Clover</code></summary>
        <dl>
            <dt>config.plist: </dt>
            <dd>
                <pre>
                <code>
                <key>KextsToPatch</key>
                <array>
                    <dict>
                        <key>Comment</key>
                        <string>DVMT for AppleIntelCFLGraphicsFramebuffer﻿ (Credits DalianSky) for 10.15.x</string>
                        <key>Disabled</key>
                        <false/>
                        <key>Find</key>
                        <data>D4KnAwAA</data>
                        <key>InfoPlistPatch</key>
                        <false/>
                        <key>MatchOS</key>
                        <string>10.15,10.15.1,10.15.2,10.15.3</string>
                        <key>Name</key>
                        <string>AppleIntelCFLGraphicsFramebuffer</string>
                        <key>Replace</key>
                        <data>D4IAAAAA</data>
                    </dict>
                    <dict>
                        <key>Comment</key>
                        <string>DVMT for AppleIntelCFLGraphicsFramebuffer﻿ (Credits DalianSky) for 10.15.x</string>
                        <key>Disabled</key>
                        <false/>
                        <key>Find</key>
                        <data>D4KPAwAA</data>
                        <key>InfoPlistPatch</key>
                        <false/>
                        <key>MatchOS</key>
                        <string>10.15.4,10.15.5,10.15.6</string>
                        <key>Name</key>
                        <string>AppleIntelCFLGraphicsFramebuffer</string>
                        <key>Replace</key>
                        <data>D4IAAAAA</data>
                    </dict>
                </array>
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
        <summary><code>OC</code></summary>
        <dl>
            <dt>config.plist: </dt>
            <dd>
                <pre>
                <code>
                <key>Patch</key>
                <array>
                    <dict>	
                        <key>Base</key>	
                        <string></string>	
                        <key>Comment</key>	
                        <string>DVMTpatch-10.15-10.15.1-10.15.2-10.15.3</string>	
                        <key>Count</key>	
                        <integer>0</integer>	
                        <key>Enabled</key>	
                        <true/>	
                        <key>Find</key>	
                        <data>	
                        D4KnAwAA	
                        </data>	
                        <key>Identifier</key>	
                        <string>com.apple.driver.AppleIntelCFLGraphicsFramebuffer</string>	
                        <key>Limit</key>	
                        <integer>0</integer>	
                        <key>Mask</key>	
                        <data>	
                        </data>	
                        <key>MaxKernel</key>	
                        <string>19.3.0</string>	
                        <key>MinKernel</key>	
                        <string></string>	
                        <key>Replace</key>	
                        <data>	
                        D4IAAAAA	
                        </data>	
                        <key>ReplaceMask</key>	
                        <data>	
                        </data>	
                        <key>Skip</key>	
                        <integer>0</integer>	
                    </dict>	
                    <dict>	
                        <key>Base</key>	
                        <string></string>	
                        <key>Comment</key>	
                        <string>DVMTpatch-10.15.4,10.15.5,10.15.6</string>	
                        <key>Count</key>	
                        <integer>0</integer>	
                        <key>Enabled</key>	
                        <true/>	
                        <key>Find</key>	
                        <data>	
                        D4KPAwAA	
                        </data>	
                        <key>Identifier</key>	
                        <string>com.apple.driver.AppleIntelCFLGraphicsFramebuffer</string>	
                        <key>Limit</key>	
                        <integer>0</integer>	
                        <key>Mask</key>	
                        <data>	
                        </data>	
                        <key>MaxKernel</key>	
                        <string>19.6.0</string>	
                        <key>MinKernel</key>	
                        <string>19.4.0</string>	
                        <key>Replace</key>	
                        <data>	
                        D4IAAAAA	
                        </data>	
                        <key>ReplaceMask</key>	
                        <data>	
                        </data>	
                        <key>Skip</key>	
                        <integer>0</integer>	
                    </dict>
                </array>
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
</fieldset>
</details>




