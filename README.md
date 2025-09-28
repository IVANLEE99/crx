<div id="preview-only-preview-wrapper" class="md-editor-preview-wrapper"><div id="preview-only-preview" class="md-editor-preview default-theme md-editor-scrn"><p data-line="0">根据您提供的搜索结果，以下是关于 <strong>Chrome 扩展程序开发</strong> 的核心指南和资源整合（已标注参考来源）：</p>
<hr data-line="2">
<h3 data-line="4" id="🔧 一、官方入门教程（必读）">🔧 一、官方入门教程（必读）</h3>
<p data-line="5"><strong>参考来源</strong>：<a href="https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world?hl=zh-cn" target="_blank">Chrome for Developers - Hello World 扩展</a><br>
<strong>核心步骤</strong>：</p>
<ol data-line="7">
<li data-line="7"><strong>创建基础文件</strong>：
<ul data-line="8">
<li data-line="8"><code>manifest.json</code>（扩展配置文件）</li>
<li data-line="9"><code>popup.html</code> + <code>popup.js</code>（弹出页逻辑）</li>
</ul>

        <div data-line="10" class="md-editor-code">
          <div class="md-editor-code-head">
            <div class="md-editor-code-flag"><span></span><span></span><span></span></div>
            <div class="md-editor-code-action">
              <span class="md-editor-code-lang">json</span>
              <span class="md-editor-copy-button" data-tips="Copy">Copy</span>
              
            </div>
          </div>
          <pre><code class="language-json" language="json"><span class="md-editor-code-block"><span class="hljs-comment">// manifest.json 示例 (Manifest V3)</span>
<span class="hljs-punctuation">{</span>
  <span class="hljs-attr">"name"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"Hello World"</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"version"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"1.0"</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"manifest_version"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">3</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"action"</span><span class="hljs-punctuation">:</span> <span class="hljs-punctuation">{</span>
    <span class="hljs-attr">"default_popup"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"popup.html"</span>
  <span class="hljs-punctuation">}</span>
<span class="hljs-punctuation">}</span></span><span rn-wrapper="" aria-hidden="true"><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span></span></code></pre>

        </div>
      </li>
<li data-line="21"><strong>本地加载扩展</strong>：
<ul data-line="22">
<li data-line="22">访问 <code>chrome://extensions</code> → 开启 <strong>开发者模式</strong> → <strong>加载已解压的扩展程序</strong> → 选择项目文件夹。</li>
</ul>
</li>
<li data-line="23"><strong>调试</strong>：
<ul data-line="24">
<li data-line="24">点击扩展图标打开弹出页 → 右键 → <strong>检查</strong>，使用开发者工具调试。</li>
</ul>
</li>
</ol>
<hr data-line="26">
<h3 data-line="28" id="⚡ 二、进阶开发指南">⚡ 二、进阶开发指南</h3>
<h4 data-line="29" id="1. Manifest V3 新特性">1. <strong>Manifest V3 新特性</strong></h4>
<p data-line="30"><strong>参考来源</strong>：<a href="https://developer.chrome.com/docs/extensions?hl=zh-cn" target="_blank">Chrome 扩展程序文档</a></p>
<ul data-line="31">
<li data-line="31"><strong>Service Worker 替代后台脚本</strong>（更省资源）</li>
<li data-line="32"><strong>禁用远程代码</strong>（提升安全性）</li>
<li data-line="33">声明式网络请求 API（取代 <code>chrome.webRequest</code>）</li>
</ul>
<h4 data-line="35" id="2. 常用功能实现">2. <strong>常用功能实现</strong></h4>
<p data-line="36"><strong>参考来源</strong>：<a href="https://www.cnblogs.com/liuxianan/p/chrome-plugin-develop.html" target="_blank">博客园《Chrome插件开发全攻略》</a></p>
<table data-line="37">
<thead data-line="37">
<tr data-line="37">
<th>功能</th>
<th>关键 API</th>
</tr>
</thead>
<tbody data-line="39">
<tr data-line="39">
<td>浏览器右键菜单</td>
<td><code>chrome.contextMenus</code></td>
</tr>
<tr data-line="40">
<td>后台定时任务</td>
<td><code>chrome.alarms</code></td>
</tr>
<tr data-line="41">
<td>跨域请求</td>
<td>在 <code>manifest.json</code> 中声明 <code>"host_permissions"</code></td>
</tr>
<tr data-line="42">
<td>数据存储</td>
<td><code>chrome.storage</code>（替代 <code>localStorage</code>）</td>
</tr>
</tbody>
</table>
<h4 data-line="44" id="3. 企业级开发">3. <strong>企业级开发</strong></h4>
<p data-line="45"><strong>参考来源</strong>：<a href="https://support.google.com/chrome/a/answer/2714278?hl=zh-Hans" target="_blank">Chrome Enterprise 帮助文档</a></p>
<ul data-line="46">
<li data-line="46"><strong>私有扩展分发</strong>：通过 GPO 或 MDM 推送给企业内部用户。</li>
<li data-line="47"><strong>自动更新策略</strong>：使用 <code>update_url</code> 字段托管私有扩展包。</li>
</ul>
<hr data-line="49">
<h3 data-line="51" id="🚀 三、实战资源推荐">🚀 三、实战资源推荐</h3>
<ol data-line="52">
<li data-line="52">
<p data-line="52"><strong>GitHub 示例项目</strong></p>
<ul data-line="53">
<li data-line="53"><a href="https://github.com/sxei/chrome-plugin-demo" target="_blank">sxei/chrome-plugin-demo</a>：配套《Chrome插件开发全攻略》的完整 Demo（含消息通信、标签页操作等案例）。</li>
</ul>

        <div data-line="54" class="md-editor-code">
          <div class="md-editor-code-head">
            <div class="md-editor-code-flag"><span></span><span></span><span></span></div>
            <div class="md-editor-code-action">
              <span class="md-editor-code-lang">bash</span>
              <span class="md-editor-copy-button" data-tips="Copy">Copy</span>
              
            </div>
          </div>
          <pre><code class="language-bash" language="bash"><span class="md-editor-code-block">git <span class="hljs-built_in">clone</span> https://github.com/sxei/chrome-plugin-demo.git</span><span rn-wrapper="" aria-hidden="true"><span></span></span></code></pre>

        </div>
      </li>
<li data-line="58">
<p data-line="58"><strong>调试技巧</strong></p>
<ul data-line="59">
<li data-line="59">查看扩展日志：访问 <code>chrome://extensions</code> → 点击扩展的 <strong>“背景页”</strong> 链接。</li>
<li data-line="60">内容脚本调试：在网页上右键 → <strong>检查</strong> → Sources → 选择扩展脚本。</li>
</ul>
</li>
<li data-line="62">
<p data-line="62"><strong>发布流程</strong></p>
<ul data-line="63">
<li data-line="63">打包为 <code>.zip</code> 文件 → 登录 <a href="https://chrome.google.com/webstore/devconsole" target="_blank">Chrome Web Store 开发者面板</a> 提交。</li>
<li data-line="64">需支付 <strong>$5 开发者注册费</strong>（一次性）。</li>
</ul>
</li>
</ol>
<hr data-line="66">
<h3 data-line="68" id="⚠️ 四、注意事项">⚠️ 四、注意事项</h3>
<ol data-line="69">
<li data-line="69"><strong>Manifest V3 强制要求</strong>：2023 年起新扩展必须使用 V3 规范（<a href="https://developer.chrome.com/docs/extensions/mv3/mv3-migration/" target="_blank">迁移指南</a>）。</li>
<li data-line="70"><strong>权限最小化原则</strong>：在 <code>manifest.json</code> 中仅声明必要权限（如 <code>"permissions": ["tabs"]</code>）。</li>
<li data-line="71"><strong>安全策略</strong>：禁止 <code>eval()</code> 等不安全操作，需在 <code>"content_security_policy"</code> 中配置。</li>
</ol>
<hr data-line="73">
<h3 data-line="75" id="📚 五、扩展学习">📚 五、扩展学习</h3>
<ul data-line="76">
<li data-line="76"><strong>中文社区</strong>：<a href="https://segmentfault.com/a/1190000042851130" target="_blank">思否 - Chrome Extension v3 开发指南</a>（含 MV3 新 API 详解）。</li>
<li data-line="77"><strong>官方案例库</strong>：<a href="https://github.com/GoogleChrome/chrome-extensions-samples" target="_blank">Chrome Extensions Samples</a>（200+ 官方示例）。</li>
</ul>
<blockquote data-line="79">
<p data-line="79">提示：开发时建议使用 <strong>Chrome 开发者频道版本</strong>（<a href="https://www.google.com/chrome/dev/" target="_blank">下载链接</a>）提前适配新特性。</p>
</blockquote>
<p data-line="81">如需进一步探讨具体功能实现，请随时告知您的开发场景！ 🚀</p>
</div></div>