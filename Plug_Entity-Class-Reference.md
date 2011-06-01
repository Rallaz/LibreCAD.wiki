<div class="header">
  <div class="summary">
<a href="#pub-methods">Public Member Functions</a>  </div>
  <div class="headertitle">
<div class="title">Plug_Entity Class Reference</div>  </div>
</div>
<div class="contents">
<!-- doxytag: class="Plug_Entity" -->
<p>Wrapper for acces entities from plugins.  
 <a href="../../d8/d02/class_plug___entity.html#details">More...</a></p>

<p><code>#include &lt;<a class="el" href="../../de/da9/document__interface_8h_source.html">document_interface.h</a>&gt;</code></p>

<p><a href="../../d9/d71/class_plug___entity-members.html">List of all members.</a></p>
<table class="memberdecls">
<tr><td colspan="2"><h2><a name="pub-methods"></a>
Public Member Functions</h2></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/d02/class_plug___entity.html#a7186c81063debb130e4eb2a6819f66ec">~Plug_Entity</a> ()</td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/d02/class_plug___entity.html#a3e2acf80beecc81e0e7596bf782b869a">getData</a> (QHash&lt; int, QVariant &gt; *data)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Obtain the entity data.  <a href="#a3e2acf80beecc81e0e7596bf782b869a"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/d02/class_plug___entity.html#a83b1ec84b81854d4fb8099d95930397b">move</a> (QPointF offset)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Move the entity.  <a href="#a83b1ec84b81854d4fb8099d95930397b"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/d02/class_plug___entity.html#a2a4a27a59029c7c43f6ee7750db1d4af">rotate</a> (QPointF center, double angle)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">rotate the entity.  <a href="#a2a4a27a59029c7c43f6ee7750db1d4af"></a><br/></td></tr>
<tr><td class="memItemLeft" align="right" valign="top">virtual void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="../../d8/d02/class_plug___entity.html#a93f8d76ad98f7f5b0f24f111681c31a4">scale</a> (QPointF center, QPointF factor)=0</td></tr>
<tr><td class="mdescLeft">&#160;</td><td class="mdescRight">Scale the entity.  <a href="#a93f8d76ad98f7f5b0f24f111681c31a4"></a><br/></td></tr>
</table>
<hr/><a name="details" id="details"></a><h2>Detailed Description</h2>
<div class="textblock"><p>Wrapper for acces entities from plugins. </p>
<p>Wrapper class for create, acces and modify entities from plugins. TODO: terminate acces function -&gt; <a class="el" href="../../d8/d02/class_plug___entity.html#a3e2acf80beecc81e0e7596bf782b869a" title="Obtain the entity data.">getData()</a> implementation of modify function -&gt; modData() implementation of create function -&gt; createData() </p>
<dl class="author"><dt><b>Author:</b></dt><dd>Rallaz </dd></dl>

<p>Definition at line <a class="el" href="../../de/da9/document__interface_8h_source.html#l00112">112</a> of file <a class="el" href="../../de/da9/document__interface_8h_source.html">document_interface.h</a>.</p>
</div><hr/><h2>Constructor &amp; Destructor Documentation</h2>
<a class="anchor" id="a7186c81063debb130e4eb2a6819f66ec"></a><!-- doxytag: member="Plug_Entity::~Plug_Entity" ref="a7186c81063debb130e4eb2a6819f66ec" args="()" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual Plug_Entity::~Plug_Entity </td>
          <td>(</td>
          <td class="paramname"></td><td>)</td>
          <td><code> [inline, virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Definition at line <a class="el" href="../../de/da9/document__interface_8h_source.html#l00115">115</a> of file <a class="el" href="../../de/da9/document__interface_8h_source.html">document_interface.h</a>.</p>

</div>
</div>
<hr/><h2>Member Function Documentation</h2>
<a class="anchor" id="a3e2acf80beecc81e0e7596bf782b869a"></a><!-- doxytag: member="Plug_Entity::getData" ref="a3e2acf80beecc81e0e7596bf782b869a" args="(QHash&lt; int, QVariant &gt; *data)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual void Plug_Entity::getData </td>
          <td>(</td>
          <td class="paramtype">QHash&lt; int, QVariant &gt; *&#160;</td>
          <td class="paramname"><em>data</em></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Obtain the entity data. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">data</td><td>pointer to a QHash&lt;int, QVariant&gt; to store the entity data. </td></tr>
  </table>
  </dd>
</dl>

</div>
</div>
<a class="anchor" id="a83b1ec84b81854d4fb8099d95930397b"></a><!-- doxytag: member="Plug_Entity::move" ref="a83b1ec84b81854d4fb8099d95930397b" args="(QPointF offset)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual void Plug_Entity::move </td>
          <td>(</td>
          <td class="paramtype">QPointF&#160;</td>
          <td class="paramname"><em>offset</em></td><td>)</td>
          <td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Move the entity. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">offset</td><td>move the entity by the given QPointF. </td></tr>
  </table>
  </dd>
</dl>

</div>
</div>
<a class="anchor" id="a2a4a27a59029c7c43f6ee7750db1d4af"></a><!-- doxytag: member="Plug_Entity::rotate" ref="a2a4a27a59029c7c43f6ee7750db1d4af" args="(QPointF center, double angle)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual void Plug_Entity::rotate </td>
          <td>(</td>
          <td class="paramtype">QPointF&#160;</td>
          <td class="paramname"><em>center</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">double&#160;</td>
          <td class="paramname"><em>angle</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>rotate the entity. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">center</td><td>center of rotation. </td></tr>
    <tr><td class="paramname">angle</td><td>angle to rotate. </td></tr>
  </table>
  </dd>
</dl>

</div>
</div>
<a class="anchor" id="a93f8d76ad98f7f5b0f24f111681c31a4"></a><!-- doxytag: member="Plug_Entity::scale" ref="a93f8d76ad98f7f5b0f24f111681c31a4" args="(QPointF center, QPointF factor)=0" -->
<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">virtual void Plug_Entity::scale </td>
          <td>(</td>
          <td class="paramtype">QPointF&#160;</td>
          <td class="paramname"><em>center</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">QPointF&#160;</td>
          <td class="paramname"><em>factor</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td><code> [pure virtual]</code></td>
        </tr>
      </table>
</div>
<div class="memdoc">

<p>Scale the entity. </p>
<dl><dt><b>Parameters:</b></dt><dd>
  <table class="params">
    <tr><td class="paramname">center</td><td>base point for scale. </td></tr>
    <tr><td class="paramname">factor</td><td>scale factor. </td></tr>
  </table>
  </dd>
</dl>

</div>
</div>
<hr/>The documentation for this class was generated from the following file:<ul>
<li>src/plugins/document_interface.h</li>
</ul>
</div>


<hr class="footer"/><address class="footer"><small>Generated on Wed Jun 1 2011 18:49:24 for LibreCAD by&#160;
<a href="http://www.doxygen.org/index.html">doxygen</a> 1.7.4 </small></address>
