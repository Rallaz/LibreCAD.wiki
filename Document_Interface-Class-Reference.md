# Document_Interface Class Reference
### Interface for comunicate plugins.  
 <a href="#details">More...</a></p>

<p><code>#include &lt;document_interface.h&gt;</code></p>

<table>
<tr><td colspan="2"><h2>Public Member Functions</h2></td></tr>
<tr><td width="25%">virtual</td><td> <a href="#a5271204a559cfbac4a021977485a0008">~Document_Interface</a> ()</td></tr>
<tr><td>virtual void</td><td><a href="#a6bb098fc42f043f221dd572d52c921dd">addPoint</a> (QPointF *start)=0</td></tr>
<tr><td></td><td>Add point entity to current document.</td></tr>
<tr><td>virtual void</td><td><a href="#a238743575832ff89cc55fa107251010c">addLine</a> (QPointF *start, QPointF *end)=0</td></tr>
<tr><td></td><td>Add line entity to current document.</td></tr>
<tr><td>virtual void</td><td><a href="#acd46b66d8b4322106e37a1a370866d11">addText</a> (QString txt, QString sty, QPointF *start, double height, double angle, DPI::HAlign ha, DPI::VAlign va)=0</td></tr>
<tr><td></td><td>Add text entity to current document.</td></tr>
<tr><td>virtual void</td><td><a href="#a32cb7bf0798d060e3ed06dcfe470303c">setLayer</a> (QString name)=0</td></tr>
<tr><td></td><td>Set the current layer in current document.</td></tr>
<tr><td>virtual QString</td><td><a href="#a74ec266e1a3b9c354e0812d34d62ac99">getCurrentLayer</a> ()=0</td></tr>
<tr><td></td><td>Get the current layer in current document.</td></tr>
<tr><td>virtual bool</td><td><a href="#accafc3c2812bbe033a6b8d073ad4e08e">getPoint</a> (QPointF *point, const QString &amp;mesage=&quot;&quot;, QPointF *base=0)=0</td></tr>
<tr><td></td><td>Gets a point.  <a href="#accafc3c2812bbe033a6b8d073ad4e08e"></a></td></tr>
<tr><td>virtual <a href="Plug_Entity-Class-Reference">Plug_Entity</a> *</td><td><a href="#a7308de4c648f7d50f16b80409a96e219">getEnt</a> (const QString &amp;mesage=&quot;&quot;)=0</td></tr>
<tr><td></td><td>Select a entity.</td></tr>
<tr><td>virtual QList&lt; <a href="Plug_Entity-Class-Reference">Plug_Entity</a> * &gt;</td><td><a href="#a98f11873900dcf95f64dad6325d70a9b">getSelect</a> (const QString &amp;mesage=&quot;&quot;)=0</td></tr>
<tr><td></td><td>Gets a entities selection.</td></tr>
</table>

<hr/><a name="details" id="details"></a><h2>Detailed Description</h2>
<div class="textblock"><p>Interface for comunicate plugins. </p>
<p>Class for comunicate plugins with document (drawing).</p>

<p>TODO:</p>

<p>implementation of addCircle, addLine etc.</p>

<p>change <a href="#a98f11873900dcf95f64dad6325d70a9b" title="Gets a entities selection.">getSelect()</a> to receive a QList pointer and return bool, memory assignation and cleanup in plugin </p>
<dl><dt><b>Author:</b></dt><dd>Rallaz </dd></dl>

</div><hr/><h2>Constructor &amp; Destructor Documentation</h2>
<a name="a5271204a559cfbac4a021977485a0008"></a>
<div class="memitem">
<div class="memproto">
      <table>
        <tr>
          <td>virtual Document_Interface::~Document_Interface </td>
          <td>(</td>
          <td></td><td>)</td>
          <td><code> [inline, virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Definition at line 154</a> of file document_interface.h</p>

</div>
</div>
<hr/><h2>Member Function Documentation</h2>
<a name="a238743575832ff89cc55fa107251010c"></a>
<div class="memitem">
<div class="memproto">
      <table>
        <tr>
          <td>virtual void Document_Interface::addLine </td>
          <td>(</td>
          <td>QPointF *&#160;</td>
          <td><em>start</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td>QPointF *&#160;</td>
          <td><em>end</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Add line entity to current document. </p>
<p>Add line entity to current document with current attributes. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">start</td><td>start point coordinate. </td></tr>
    <tr><td class="paramname">end</td><td>end point coordinate. </td></tr>
  </table>
  </dd>
</dl>

<p>Implemented in Doc_plugin_interface</p>
</div>
</div>
<hr/>
<a name="a6bb098fc42f043f221dd572d52c921dd"></a>
<div class="memitem">
<div class="memproto">
      <table>
        <tr>
          <td>virtual void Document_Interface::addPoint </td>
          <td>(</td>
          <td>QPointF *&#160;</td>
          <td><em>start</em></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Add point entity to current document. </p>
<p>Add point entity to current document with current attributes. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td>start</td><td>point coordinate. </td></tr>
  </table>
  </dd>
</dl>

<p>Implemented in Doc_plugin_interface</p>
</div>
</div>
<hr/>
<a name="acd46b66d8b4322106e37a1a370866d11"></a>
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td>virtual void Document_Interface::addText </td>
          <td>(</td>
          <td>QString&#160;</td>
          <td><em>txt</em>, </td>
        </tr>
        <tr>
          <td></td>
          <td></td>
          <td>QString</td>
          <td><em>sty</em>, </td>
        </tr>
        <tr>
          <td></td>
          <td></td>
          <td>QPointF *</td>
          <td><em>start</em>, </td>
        </tr>
        <tr>
          <td></td>
          <td></td>
          <td>double</td>
          <td><em>height</em>, </td>
        </tr>
        <tr>
          <td></td>
          <td></td>
          <td>double</td>
          <td><em>angle</em>, </td>
        </tr>
        <tr>
          <td></td>
          <td></td>
          <td><DPI::HAlign</td>
          <td><em>ha</em>, </td>
        </tr>
        <tr>
          <td></td>
          <td></td>
          <td>DPI::VAlign</td>
          <td><em>va</em></td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Add text entity to current document. </p>
<p>Add text entity to current document with current attributes </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td>txt</td><td>a QString with text content </td></tr>
    <tr><td>sty</td><td>a QString with text style name </td></tr>
    <tr><td>start</td><td>insertion point coordinate </td></tr>
    <tr><td>height</td><td>height of text </td></tr>
    <tr><td>angle</td><td>rotation angle of text </td></tr>
    <tr><td>ha</td><td>horizontal alignement of text </td></tr>
    <tr><td>va</td><td>vertical alignement of text </td></tr>
  </table>
  </dd>
</dl>

<p>Implemented in Doc_plugin_interface</p>
</div>
</div>
<hr/>
<a class="anchor" id="a74ec266e1a3b9c354e0812d34d62ac99"></a>
<div class="memitem">
<div class="memproto">
      <table>
        <tr>
          <td>virtual QString Document_Interface::getCurrentLayer </td>
          <td>(</td>
          <td></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Get the current layer in current document. </p>
<p>Get the current layer in current document. </p>
<dl class="return"><dt><b>Returns:</b></dt><dd>The name of the current layer. </dd></dl>

<p>Implemented in Doc_plugin_interface</p>
</div>
</div>
<hr/>
<a name="a7308de4c648f7d50f16b80409a96e219"></a>
<div class="memitem">
<div class="memproto">
      <table>
        <tr>
          <td class="memname">virtual <a  href="Plug_Entity-Class-Reference.html">Plug_Entity</a>* Document_Interface::getEnt </td>
          <td>(</td>
          <td>const QString &amp;</td>
          <td><em>mesage</em> = <code>&quot;&quot;</code></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Select a entity. </p>
<p>Prompt message or a default message to the user asking for a sigle selection. You can delete the <a href="Plug_Entity-Class-Reference.html" title="Wrapper for acces entities from plugins.">Plug_Entity</a> wen no more needed. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">mesage</td><td>an optional QString with prompt message. </td></tr>
  </table>
  </dd>
</dl>
<dl class="return"><dt><b>Returns:</b></dt><dd>a <a href="Plug_Entity-Class-Reference.html" title="Wrapper for acces entities from plugins.">Plug_Entity</a> handle the selected entity or NULL. </dd></dl>

<p>Implemented in Doc_plugin_interface</p>
</div>
</div>
<hr/>
<a name="accafc3c2812bbe033a6b8d073ad4e08e"></a>
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual bool Document_Interface::getPoint </td>
          <td>(</td>
          <td class="paramtype">QPointF *</td>
          <td class="paramname"><em>point</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">const QString &amp;&#160;</td>
          <td class="paramname"><em>mesage</em> = <code>&quot;&quot;</code>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">QPointF *&#160;</td>
          <td class="paramname"><em>base</em> = <code>0</code>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Gets a point. </p>
<p>Prompt message or an default message to the user asking for a point. If base is present draw a line from base to cursor position. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">point</td><td>a pointer to QPointF to store the obtained point. </td></tr>
    <tr><td class="paramname">mesage</td><td>an optional QString with prompt message. </td></tr>
    <tr><td class="paramname">base</td><td>visual helper point, if present. </td></tr>
  </table>
  </dd>
</dl>
<dl class="return"><dt><b>Returns:</b></dt><dd>true if succes. </dd>
<dd>
false if fail, i.e. user cancel. </dd></dl>

<p>Implemented in Doc_plugin_interface</p>
</div>
</div>
<hr/>
<a name="a98f11873900dcf95f64dad6325d70a9b"></a>
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td>virtual QList&lt;<a href="Plug_Entity-Class-Reference.html">Plug_Entity</a> *&gt; Document_Interface::getSelect </td>
          <td>(</td>
          <td class="paramtype">const QString &amp;&#160;</td>
          <td class="paramname"><em>mesage</em> = <code>&quot;&quot;</code></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Gets a entities selection. </p>
<p>Prompt message or an default message to the user asking for a selection. You can delete all, the <a href="Plug_Entity-Class-Reference.html" title="Wrapper for acces entities from plugins.">Plug_Entity</a> and the returned QList wen no more needed. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td>mesage</td><td>an optional QString with prompt message. </td></tr>
  </table>
  </dd>
</dl>
<dl class="return"><dt><b>Returns:</b></dt><dd>a QList of poiters to <a href="Plug_Entity-Class-Reference.html" title="Wrapper for acces entities from plugins.">Plug_Entity</a> handled the selected entites or an empty QList. </dd></dl>

<p>Implemented in Doc_plugin_interface</p>
</div>
</div>
<hr/>
<a class="anchor" id="a32cb7bf0798d060e3ed06dcfe470303c"></a>
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td>virtual void Document_Interface::setLayer </td>
          <td>(</td>
          <td>QString&#160;</td>
          <td><em>name</em></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Set the current layer in current document. </p>
<p>Set the current layer in current document, if not exist create it. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td>name</td><td>a QString with the name of the layer. </td></tr>
  </table>
  </dd>
</dl>

<p>Implemented in Doc_plugin_interface</p>
</div>
</div>

<hr/>The documentation for this class was generated from the following file:<ul>
<li>src/plugins/document_interface.h</li>
</ul>
</div>



<hr class="footer"/><address class="footer"><small>Generated on Wed Jun 1 2011 18:49:24 for LibreCAD by&#160;
<a href="http://www.doxygen.org/index.html">doxygen</a> 1.7.4 </small></address>