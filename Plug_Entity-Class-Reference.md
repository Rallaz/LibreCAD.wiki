# Plug_Entity Class Reference
### Wrapper for acces entities from plugins.  
<a href="#details">More...</a></p>

<p><code>#include &lt;document_interface.h</a>&gt;</code></p>

<table class="memberdecls">
<tr><td colspan="2"><h2>Public Member Functions</h2></td></tr>
<tr><td>virtual</td><td><a href="#a7186c81063debb130e4eb2a6819f66ec">~Plug_Entity</a> ()</td></tr>
<tr><td>virtual void</td><td><a href="#a3e2acf80beecc81e0e7596bf782b869a">getData</a> (QHash&lt; int, QVariant &gt; *data)=0</td></tr>
<tr><td></td><td>Obtain the entity data.  <a href="#a3e2acf80beecc81e0e7596bf782b869a"></a><br/></td></tr>
<tr><td>virtual void</td><td><a href="#a83b1ec84b81854d4fb8099d95930397b">move</a> (QPointF offset)=0</td></tr>
<tr><td></td><td>Move the entity.<br/></td></tr>
<tr><td>virtual void</td><td><a href="#a2a4a27a59029c7c43f6ee7750db1d4af">rotate</a> (QPointF center, double angle)=0</td></tr>
<tr><td></td><td>rotate the entity.<br/></td></tr>
<tr><td>virtual void</td><td><a href="#a93f8d76ad98f7f5b0f24f111681c31a4">scale</a> (QPointF center, QPointF factor)=0</td></tr>
<tr><td></td><td>Scale the entity.<br/></td></tr>
</table>
<hr/><a name="details"></a><h2>Detailed Description</h2>
<div class="textblock"><p>Wrapper for acces entities from plugins. </p>
<p>Wrapper class for create, acces and modify entities from plugins. 
<p>TODO: terminate acces function -&gt; <a href="#a3e2acf80beecc81e0e7596bf782b869a" title="Obtain the entity data.">getData()</a> </p>
<p>implementation of modify function -&gt; modData() </p>
<p>implementation of create function -&gt; createData() </p>
<dl class="author"><dt><b>Author:</b></dt><dd>Rallaz </dd></dl>

<p>Definition at line 112 of file document_interface.h</p>
</div><hr/><h2>Constructor &amp; Destructor Documentation</h2>
<a name="a7186c81063debb130e4eb2a6819f66ec"></a>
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

<p>Definition at line 115 of file document_interface.h</p>
</div>
</div>

<hr/><h2>Member Function Documentation</h2>
<a name="a3e2acf80beecc81e0e7596bf782b869a"></a>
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

<hr>
<a name="a83b1ec84b81854d4fb8099d95930397b"></a>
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
<hr>
<a name="a2a4a27a59029c7c43f6ee7750db1d4af"></a>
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
<hr>
<a name="a93f8d76ad98f7f5b0f24f111681c31a4"></a>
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


<hr><small>Generated on Wed Jun 1 2011 18:49:24 for LibreCAD by 
<a href="http://www.doxygen.org/index.html">doxygen</a> 1.7.4 </small><
