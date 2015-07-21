<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Global</h1>
<section>
<header>
<h2>
</h2>
</header>
<article>
<div class="container-overview">
<dl class="details">
</dl>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="_createResource"><span class="type-signature">&lt;private> </span>_createResource<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Constructs a new resource.</p>
</div>
<h5>This:</h5>
<ul><li><a href="PromisePool.html">PromisePool</a></li></ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js">PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js#L213">lineno 213</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_dispense"><span class="type-signature">&lt;private> </span>_dispense<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Try to get a new client to work, and clean up pool unused (idle) items.</p>
</div>
<h5>This:</h5>
<ul><li><a href="PromisePool.html">PromisePool</a></li></ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js">PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js#L296">lineno 296</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_ensureMinimum"><span class="type-signature">&lt;private> </span>_ensureMinimum<span class="signature">()</span><span class="type-signature"> &rarr; {Promise}</span></h4>
</dt>
<dd>
<div class="description">
<p>Constructs more resources to bring the current count up to the minimum specified in the factory.</p>
</div>
<h5>This:</h5>
<ul><li><a href="PromisePool.html">PromisePool</a></li></ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js">PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js#L192">lineno 192</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>A promise to create all the resources needed.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_logger"><span class="type-signature">&lt;private> </span>_logger<span class="signature">(str)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Default logging method, just logs to <code>console.log</code>.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>str</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js">PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js#L180">lineno 180</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_objFilter"><span class="type-signature">&lt;private> </span>_objFilter<span class="signature">(obj, eql)</span><span class="type-signature"> &rarr; {function}</span></h4>
</dt>
<dd>
<div class="description">
<p>Creates a filter usable for finding a client in the available clients list.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>obj</code></td>
<td class="type">
<span class="param-type">PromisePool.Client</span>
</td>
<td class="description last"><p>The client to filter the list for.</p></td>
</tr>
<tr>
<td class="name"><code>eql</code></td>
<td class="type">
<span class="param-type">bool</span>
</td>
<td class="description last"><p>Indicates if the test should be for equality (<code>===</code>) or not (<code>!==</code>).</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js">PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js#L345">lineno 345</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>A function which can be used for array filtering methods.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">function</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_removeIdle"><span class="type-signature">&lt;private> </span>_removeIdle<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Checks and removes the available (idle) clients that have timed out.</p>
</div>
<h5>This:</h5>
<ul><li><a href="PromisePool.html">PromisePool</a></li></ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js">PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js#L231">lineno 231</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_scheduleRemoveIdle"><span class="type-signature">&lt;private> </span>_scheduleRemoveIdle<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Schedule removal of idle items in the pool.</p>
<p>Only one removal at a time can be scheduled.</p>
</div>
<h5>This:</h5>
<ul><li><a href="PromisePool.html">PromisePool</a></li></ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js">PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/PromisePool.js#L278">lineno 278</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>