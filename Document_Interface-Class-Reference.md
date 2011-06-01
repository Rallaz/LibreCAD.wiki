# Document_Interface Class Reference
Interface for comunicate plugins.  
 <a href="#details">More...</a></p>

<p><code>#include &lt;document_interface.h&gt;</code></p>


<p></p>
<table class="memberdecls">
<tr><td colspan="2"><h2><a name="pub-methods"></a>
Public Member Functions</h2></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/dfe/class_document___interface.html#a5271204a559cfbac4a021977485a0008">~Document_Interface</a> ()</td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/dfe/class_document___interface.html#a6bb098fc42f043f221dd572d52c921dd">addPoint</a> (QPointF *start)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Add point entity to current document.  <a href="#a6bb098fc42f043f221dd572d52c921dd"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/dfe/class_document___interface.html#a238743575832ff89cc55fa107251010c">addLine</a> (QPointF *start, QPointF *end)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Add line entity to current document.  <a href="#a238743575832ff89cc55fa107251010c"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/dfe/class_document___interface.html#acd46b66d8b4322106e37a1a370866d11">addText</a> (QString txt, QString sty, QPointF *start, double height, double angle, <a class="el" href="../../d4/dd1/namespace_d_p_i.html#aff764974d212ea591a12087534048a98">DPI::HAlign</a> ha, <a class="el" href="../../d4/dd1/namespace_d_p_i.html#af95dfb0901b75c780d58a416ac763c3b">DPI::VAlign</a> va)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Add text entity to current document.  <a href="#acd46b66d8b4322106e37a1a370866d11"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/dfe/class_document___interface.html#a32cb7bf0798d060e3ed06dcfe470303c">setLayer</a> (QString name)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Set the current layer in current document.  <a href="#a32cb7bf0798d060e3ed06dcfe470303c"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual QString&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/dfe/class_document___interface.html#a74ec266e1a3b9c354e0812d34d62ac99">getCurrentLayer</a> ()=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Get the current layer in current document.  <a href="#a74ec266e1a3b9c354e0812d34d62ac99"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual bool&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/dfe/class_document___interface.html#accafc3c2812bbe033a6b8d073ad4e08e">getPoint</a> (QPointF *point, const QString &amp;mesage=&quot;&quot;, QPointF *base=0)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Gets a point.  <a href="#accafc3c2812bbe033a6b8d073ad4e08e"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual <a class="el" href="../../d8/d02/class_plug___entity.html">Plug_Entity</a> *&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/dfe/class_document___interface.html#a7308de4c648f7d50f16b80409a96e219">getEnt</a> (const QString &amp;mesage=&quot;&quot;)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Select a entity.  <a href="#a7308de4c648f7d50f16b80409a96e219"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual QList&lt; <a class="el" href="../../d8/d02/class_plug___entity.html">Plug_Entity</a> * &gt;&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/dfe/class_document___interface.html#a98f11873900dcf95f64dad6325d70a9b">getSelect</a> (const QString &amp;mesage=&quot;&quot;)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Gets a entities selection.  <a href="#a98f11873900dcf95f64dad6325d70a9b"></a><br/></td></tr>
</table>
<hr/><a name="details" id="details"></a><h2>Detailed Description</h2>
<div class="textblock"><p>Interface for comunicate plugins. </p>
<p>Class for comunicate plugins with document (drawing). TODO: implementation of addCircle, addLine etc. implementation of getSelSingle change <a class="el" href="../../d8/dfe/class_document___interface.html#a98f11873900dcf95f64dad6325d70a9b" title="Gets a entities selection.">getSelect()</a> to receive a QList pointer and return bool memory assignation and cleanup in plugin </p>
<dl class="author"><dt><b>Author:</b></dt><dd>Rallaz </dd></dl>

<p>Definition at line <a class="el" href="../../de/da9/document__interface_8h_source.html#l00151">151</a> of file <a class="el" href="../../de/da9/document__interface_8h_source.html">document_interface.h</a>.</p>
</div><hr/><h2>Constructor &amp; Destructor Documentation</h2>
<a class="anchor" id="a5271204a559cfbac4a021977485a0008"></a><!-- doxytag: member="Document_Interface::~Document_Interface" ref="a5271204a559cfbac4a021977485a0008" args="()" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual Document_Interface::~Document_Interface </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td><code> [inline, virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Definition at line <a class="el" href="../../de/da9/document__interface_8h_source.html#l00154">154</a> of file <a class="el" href="../../de/da9/document__interface_8h_source.html">document_interface.h</a>.</p>

</div>
</div>
<hr/><h2>Member Function Documentation</h2>
<a class="anchor" id="a238743575832ff89cc55fa107251010c"></a><!-- doxytag: member="Document_Interface::addLine" ref="a238743575832ff89cc55fa107251010c" args="(QPointF *start, QPointF *end)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual void Document_Interface::addLine </td>
          <td>(</td>
          <td class="paramtype">QPointF *&#160;</td>
          <td class="paramname"><em>start</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">QPointF *&#160;</td>
          <td class="paramname"><em>end</em>&#160;</td>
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

<p>Implemented in <a class="el" href="../../d4/df6/class_doc__plugin__interface.html#af4b152bcceadeaab6742888a15d5e0d3">Doc_plugin_interface</a>.</p>

</div>
</div>
<a class="anchor" id="a6bb098fc42f043f221dd572d52c921dd"></a><!-- doxytag: member="Document_Interface::addPoint" ref="a6bb098fc42f043f221dd572d52c921dd" args="(QPointF *start)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual void Document_Interface::addPoint </td>
          <td>(</td>
          <td class="paramtype">QPointF *&#160;</td>
          <td class="paramname"><em>start</em></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Add point entity to current document. </p>
<p>Add point entity to current document with current attributes. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">start</td><td>point coordinate. </td></tr>
  </table>
  </dd>
</dl>

<p>Implemented in <a class="el" href="../../d4/df6/class_doc__plugin__interface.html#ac852974e3aeab9b965c78b017ea429b1">Doc_plugin_interface</a>.</p>

</div>
</div>
<a class="anchor" id="acd46b66d8b4322106e37a1a370866d11"></a><!-- doxytag: member="Document_Interface::addText" ref="acd46b66d8b4322106e37a1a370866d11" args="(QString txt, QString sty, QPointF *start, double height, double angle, DPI::HAlign ha, DPI::VAlign va)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual void Document_Interface::addText </td>
          <td>(</td>
          <td class="paramtype">QString&#160;</td>
          <td class="paramname"><em>txt</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">QString&#160;</td>
          <td class="paramname"><em>sty</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">QPointF *&#160;</td>
          <td class="paramname"><em>start</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">double&#160;</td>
          <td class="paramname"><em>height</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">double&#160;</td>
          <td class="paramname"><em>angle</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype"><a class="el" href="../../d4/dd1/namespace_d_p_i.html#aff764974d212ea591a12087534048a98">DPI::HAlign</a>&#160;</td>
          <td class="paramname"><em>ha</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype"><a class="el" href="../../d4/dd1/namespace_d_p_i.html#af95dfb0901b75c780d58a416ac763c3b">DPI::VAlign</a>&#160;</td>
          <td class="paramname"><em>va</em>&#160;</td>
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
    <tr><td class="paramname">txt</td><td>a QString with text content </td></tr>
    <tr><td class="paramname">sty</td><td>a QString with text style name </td></tr>
    <tr><td class="paramname">start</td><td>insertion point coordinate </td></tr>
    <tr><td class="paramname">height</td><td>height of text </td></tr>
    <tr><td class="paramname">angle</td><td>rotation angle of text </td></tr>
    <tr><td class="paramname">ha</td><td>horizontal alignement of text </td></tr>
    <tr><td class="paramname">va</td><td>vertical alignement of text </td></tr>
  </table>
  </dd>
</dl>

<p>Implemented in <a class="el" href="../../d4/df6/class_doc__plugin__interface.html#aa77a84d221543bed5b6ac267bd630132">Doc_plugin_interface</a>.</p>

</div>
</div>
<a class="anchor" id="a74ec266e1a3b9c354e0812d34d62ac99"></a><!-- doxytag: member="Document_Interface::getCurrentLayer" ref="a74ec266e1a3b9c354e0812d34d62ac99" args="()=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual QString Document_Interface::getCurrentLayer </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Get the current layer in current document. </p>
<p>Get the current layer in current document. </p>
<dl class="return"><dt><b>Returns:</b></dt><dd>The name of the current layer. </dd></dl>

<p>Implemented in <a class="el" href="../../d4/df6/class_doc__plugin__interface.html#a0a04bd2de92ccb38293179b43e316fdb">Doc_plugin_interface</a>.</p>

</div>
</div>
<a class="anchor" id="a7308de4c648f7d50f16b80409a96e219"></a><!-- doxytag: member="Document_Interface::getEnt" ref="a7308de4c648f7d50f16b80409a96e219" args="(const QString &amp;mesage=&quot;&quot;)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual <a class="el" href="../../d8/d02/class_plug___entity.html">Plug_Entity</a>* Document_Interface::getEnt </td>
          <td>(</td>
          <td class="paramtype">const QString &amp;&#160;</td>
          <td class="paramname"><em>mesage</em> = <code>&quot;&quot;</code></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Select a entity. </p>
<p>Prompt message or a default message to the user asking for a sigle selection. You can delete the <a class="el" href="../../d8/d02/class_plug___entity.html" title="Wrapper for acces entities from plugins.">Plug_Entity</a> wen no more needed. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">mesage</td><td>an optional QString with prompt message. </td></tr>
  </table>
  </dd>
</dl>
<dl class="return"><dt><b>Returns:</b></dt><dd>a <a class="el" href="../../d8/d02/class_plug___entity.html" title="Wrapper for acces entities from plugins.">Plug_Entity</a> handle the selected entity or NULL. </dd></dl>

<p>Implemented in <a class="el" href="../../d4/df6/class_doc__plugin__interface.html#a99b59fe345fa16466fa55183e0b32a04">Doc_plugin_interface</a>.</p>

</div>
</div>
<a class="anchor" id="accafc3c2812bbe033a6b8d073ad4e08e"></a><!-- doxytag: member="Document_Interface::getPoint" ref="accafc3c2812bbe033a6b8d073ad4e08e" args="(QPointF *point, const QString &amp;mesage=&quot;&quot;, QPointF *base=0)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual bool Document_Interface::getPoint </td>
          <td>(</td>
          <td class="paramtype">QPointF *&#160;</td>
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

<p>Implemented in <a class="el" href="../../d4/df6/class_doc__plugin__interface.html#a3d9ea0ef32825e0030cf38e327140a1b">Doc_plugin_interface</a>.</p>

</div>
</div>
<a class="anchor" id="a98f11873900dcf95f64dad6325d70a9b"></a><!-- doxytag: member="Document_Interface::getSelect" ref="a98f11873900dcf95f64dad6325d70a9b" args="(const QString &amp;mesage=&quot;&quot;)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual QList&lt;<a class="el" href="../../d8/d02/class_plug___entity.html">Plug_Entity</a> *&gt; Document_Interface::getSelect </td>
          <td>(</td>
          <td class="paramtype">const QString &amp;&#160;</td>
          <td class="paramname"><em>mesage</em> = <code>&quot;&quot;</code></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Gets a entities selection. </p>
<p>Prompt message or an default message to the user asking for a selection. You can delete all, the <a class="el" href="../../d8/d02/class_plug___entity.html" title="Wrapper for acces entities from plugins.">Plug_Entity</a> and the returned QList wen no more needed. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">mesage</td><td>an optional QString with prompt message. </td></tr>
  </table>
  </dd>
</dl>
<dl class="return"><dt><b>Returns:</b></dt><dd>a QList of poiters to <a class="el" href="../../d8/d02/class_plug___entity.html" title="Wrapper for acces entities from plugins.">Plug_Entity</a> handled the selected entites or an empty QList. </dd></dl>

<p>Implemented in <a class="el" href="../../d4/df6/class_doc__plugin__interface.html#aaed642ad60c2ece20f818ec81b08120d">Doc_plugin_interface</a>.</p>

</div>
</div>
<a class="anchor" id="a32cb7bf0798d060e3ed06dcfe470303c"></a><!-- doxytag: member="Document_Interface::setLayer" ref="a32cb7bf0798d060e3ed06dcfe470303c" args="(QString name)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual void Document_Interface::setLayer </td>
          <td>(</td>
          <td class="paramtype">QString&#160;</td>
          <td class="paramname"><em>name</em></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Set the current layer in current document. </p>
<p>Set the current layer in current document, if not exist create it. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">name</td><td>a QString with the name of the layer. </td></tr>
  </table>
  </dd>
</dl>

<p>Implemented in <a class="el" href="../../d4/df6/class_doc__plugin__interface.html#ac4626840b1a927457f36f9645ea31829">Doc_plugin_interface</a>.</p>

</div>
</div>
<hr/>The documentation for this class was generated from the following file:<ul>
<li>src/plugins/document_interface.h</li>
</ul>
</div>



<hr class="footer"/><address class="footer"><small>Generated on Wed Jun 1 2011 18:49:24 for LibreCAD by&#160;
<a href="http://www.doxygen.org/index.html">doxygen</a> 1.7.4 </small></address>