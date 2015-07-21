<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: PromisePool</h1>
<section>
<header>
<h2>
PromisePool
</h2>
<div class="class-description"><p>A resource pooling class with a promise-based API.</p></div>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="PromisePool"><span class="type-signature"></span>new PromisePool<span class="signature">(opts)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Constructs a new pool with the provided factory options.</p>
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
<td class="name"><code>opts</code></td>
<td class="type">
<span class="param-type"><a href="PromisePool.Factory.html">PromisePool.Factory</a></span>
</td>
<td class="description last"><p>The connection factory which specifies the functionality for the pool.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L16">lineno 16</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Namespaces</h3>
<dl>
<dt><a href="namespaces.html#PromisePool.Factory"><a href="PromisePool.Factory.html">Factory</a></a></dt>
<dd></dd>
</dl>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="availableLength"><span class="type-signature">&lt;readonly> </span>availableLength<span class="type-signature"> :number</span></h4>
</dt>
<dd>
<div class="description">
<p>The number of available (e.g. idle) resources in the pool.</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L576">lineno 576</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="length"><span class="type-signature">&lt;readonly> </span>length<span class="type-signature"> :number</span></h4>
</dt>
<dd>
<div class="description">
<p>The total number of resources in the pool.</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L554">lineno 554</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="max"><span class="type-signature">&lt;readonly> </span>max<span class="type-signature"> :number</span></h4>
</dt>
<dd>
<div class="description">
<p>The maximum number of resources this pool will create.</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L598">lineno 598</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="min"><span class="type-signature">&lt;readonly> </span>min<span class="type-signature"> :number</span></h4>
</dt>
<dd>
<div class="description">
<p>The minimum number of resources the pool will keep at any given time.</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L609">lineno 609</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="name"><span class="type-signature">&lt;readonly> </span>name<span class="type-signature"> :string</span></h4>
</dt>
<dd>
<div class="description">
<p>The name of the pool, as provided in the factory.</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">string</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L565">lineno 565</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="waitingClientLength"><span class="type-signature">&lt;readonly> </span>waitingClientLength<span class="type-signature"> :number</span></h4>
</dt>
<dd>
<div class="description">
<p>The number of clients currently waiting for a resource to become available/be created.</p>
</div>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">number</span>
</li>
</ul>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L587">lineno 587</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="_createResource"><span class="type-signature">&lt;private, static> </span>_createResource<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Constructs a new resource.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L214">lineno 214</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_ensureMinimum"><span class="type-signature">&lt;private, static> </span>_ensureMinimum<span class="signature">()</span><span class="type-signature"> &rarr; {Promise}</span></h4>
</dt>
<dd>
<div class="description">
<p>Constructs more resources to bring the current count up to the minimum specified in the factory.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L193">lineno 193</a>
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
<h4 class="name" id="_logger"><span class="type-signature">&lt;private, static> </span>_logger<span class="signature">(str)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L181">lineno 181</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_objFilter"><span class="type-signature">&lt;private, static> </span>_objFilter<span class="signature">(obj, eql)</span><span class="type-signature"> &rarr; {function}</span></h4>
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
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L347">lineno 347</a>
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
<h4 class="name" id="_removeIdle"><span class="type-signature">&lt;private, static> </span>_removeIdle<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Checks and removes the available (idle) clients that have timed out.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L232">lineno 232</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="_scheduleRemoveIdle"><span class="type-signature">&lt;private, static> </span>_scheduleRemoveIdle<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Schedule removal of idle items in the pool.</p>
<p>Only one removal at a time can be scheduled.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L279">lineno 279</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="acquire"><span class="type-signature"></span>acquire<span class="signature">(callback, priority)</span><span class="type-signature"> &rarr; {Promise.&lt;*>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Request a new client. The callback will be called with a client when one becomes available.</p>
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
<td class="name"><code>callback</code></td>
<td class="type">
<span class="param-type"><a href="PromisePool.html#AcquireCallback">PromisePool.AcquireCallback</a></span>
</td>
<td class="description last"><p>Callback function to be called after the acquire is successful. The function will receive the
acquired item as the first parameter.</p></td>
</tr>
<tr>
<td class="name"><code>priority</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>Optional. Integer between 0 and (priorityRange - 1). Specifies the priority of the caller if
there are no available resources. Lower numbers mean higher priority.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L368">lineno 368</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>A promise for the results of the acquire callback.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise.&lt;*></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="destroy"><span class="type-signature"></span>destroy<span class="signature">(obj)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Request the client to be destroyed. The factory's destroy handler
will also be called.</p>
<p>This should be called within an acquire() block as an alternative to release().</p>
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
<td class="description last"><p>The acquired item to be destoyed.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L444">lineno 444</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="destroyAllNow"><span class="type-signature"></span>destroyAllNow<span class="signature">()</span><span class="type-signature"> &rarr; {Promise}</span></h4>
</dt>
<dd>
<div class="description">
<p>Forcibly destroys all clients regardless of timeout.</p>
<p>Intended to be invoked as part of a drain. Does not prevent the creation of new clients as a
result of subsequent calls to acquire.</p>
<p>Note that if <code>factory.min &gt; 0</code> and the pool is not draining, the pool will destroy all idle
resources in the pool, but replace them with newly created resources up to the specified
<code>factory.min</code> value. If this is not desired, set <code>factory.min</code> to zero before calling
<code>PromisePool#destroyAllNow()</code>.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L513">lineno 513</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>A promise to have all objects in the pool destroyed.</p>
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
<h4 class="name" id="drain"><span class="type-signature"></span>drain<span class="signature">()</span><span class="type-signature"> &rarr; {Promise}</span></h4>
</dt>
<dd>
<div class="description">
<p>Disallow any new requests and let the request backlog dissapate.</p>
<p>After all clients have finished, the pool will then destroy all pooled resources.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L464">lineno 464</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>A promise to let all clients finish and destroy all pooled objects.</p>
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
<h4 class="name" id="pooled"><span class="type-signature"></span>pooled<span class="signature">(decorated, priority)</span><span class="type-signature"> &rarr; {function}</span></h4>
</dt>
<dd>
<div class="description">
<p>Decorates a function to use a acquired client from the object pool when called.</p>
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
<td class="name"><code>decorated</code></td>
<td class="type">
<span class="param-type"><a href="PromisePool.html#AcquireCallback">PromisePool.AcquireCallback</a></span>
</td>
<td class="description last"><p>The decorated function, accepting a client as the first argument and returning a promise.</p></td>
</tr>
<tr>
<td class="name"><code>priority</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>Optional. Integer between 0 and (priorityRange - 1). Specifies the priority of the caller if
there are no available resources. Lower numbers mean higher priority.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L541">lineno 541</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>A function wrapping <code>decorated</code> by first acquiring a client.</p>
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
<h4 class="name" id="release"><span class="type-signature"></span>release<span class="signature">(obj)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Return the client to the pool, in case it is no longer required.</p>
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
<td class="description last"><p>The acquired object to be put back to the pool.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L405">lineno 405</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Type Definitions</h3>
<dl>
<dt>
<h4 class="name" id="AcquireCallback"><span class="type-signature"></span>AcquireCallback<span class="signature">(client)</span><span class="type-signature"> &rarr; {Promise.&lt;*>}</span></h4>
</dt>
<dd>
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
<td class="name"><code>client</code></td>
<td class="type">
<span class="param-type">PromisePool.Client</span>
</td>
<td class="description last"><p>A newly acquired client from the pool.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js">lib/PromisePool.js</a>
<span>, </span>
<a href="https://github.com/NatalieWolfe/node-promise-pool/blob/master/lib/PromisePool.js#L63">lineno 63</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>A promise for whatever result the callback wants to send out.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Promise.&lt;*></span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>