
<p>Header file for communicating with ATI force/torque sensor controllers.  
<a href="#details">More...</a></p>
<table class="memberdecls">
<tr class="heading"><td colspan="2"><h2 class="groupheader"><a name="func-members"></a>
Functions</h2></td></tr>
<tr class="memitem:a3ab7e78262ee34fb3ed95ade3bd5bcfb"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="#a3ab7e78262ee34fb3ed95ade3bd5bcfb">runAtiSensor</a> (System::ComponentModel::BackgroundWorker^ workerAtiSensor, <a class="el" href="structati_vec.html">atiVec</a> &amp;atiVector, int cport_nr)</td></tr>
<tr class="memdesc:a3ab7e78262ee34fb3ed95ade3bd5bcfb"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method read the sensor connected via ATI controller.  <a href="#a3ab7e78262ee34fb3ed95ade3bd5bcfb">More...</a><br /></td></tr>
<tr class="separator:a3ab7e78262ee34fb3ed95ade3bd5bcfb"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a1eb117ab2c917734bd1b69e76db77305"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="#a1eb117ab2c917734bd1b69e76db77305">killAti</a> (int cport_nr)</td></tr>
<tr class="memdesc:a1eb117ab2c917734bd1b69e76db77305"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method closes the serial port.  <a href="#a1eb117ab2c917734bd1b69e76db77305">More...</a><br /></td></tr>
<tr class="separator:a1eb117ab2c917734bd1b69e76db77305"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a0ac01392e26390e74295e950069437fd"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="#a0ac01392e26390e74295e950069437fd">atiBias</a> (int cport_nr)</td></tr>
<tr class="memdesc:a0ac01392e26390e74295e950069437fd"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method biases the sensor using the ATI controller.  <a href="#a0ac01392e26390e74295e950069437fd">More...</a><br /></td></tr>
<tr class="separator:a0ac01392e26390e74295e950069437fd"><td class="memSeparator" colspan="2">&#160;</td></tr>
</table>
<a name="details" id="details"></a><h2 class="groupheader">Detailed Description</h2>
<div class="textblock"><p>Header file for communicating with ATI force/torque sensor controllers. </p>
<p>The declarations here are for the <a class="el" href="functions_ati_8cpp.html" title="Implementation file for communicating with ATI Force/Torque Sensor Controller. ">functionsAti.cpp</a></p>
<dl class="section date"><dt>Date</dt><dd>July 2017</dd></dl>
<dl class="section version"><dt>Version</dt><dd>0.1</dd></dl>
<dl class="section author"><dt>Author</dt><dd>Mahyar Abdeetedal, <a href="#" onclick="location.href='mai'+'lto:'+'mah'+'ya'+'r.e'+'te'+'dal'+'@i'+'clo'+'ud'+'.co'+'m'; return false;">mahya<span style="display: none;">.nosp@m.</span>r.et<span style="display: none;">.nosp@m.</span>edal@<span style="display: none;">.nosp@m.</span>iclo<span style="display: none;">.nosp@m.</span>ud.co<span style="display: none;">.nosp@m.</span>m</a> <br />
 </dd></dl>
<dl class="section copyright"><dt>Copyright</dt><dd>Copyright (C) 2016 - 2017 Mahyar Abdeetedal <br />
<br />
<b>GNU Lesser General Public License</b> <br />
<br />
This file is part of the KUKA-UI. <br />
<br />
The KUKA-UI is free software: you can redistribute it and/or modify it under the terms of the GNU Lesser General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. <br />
<br />
The KUKA-UI is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Lesser General Public License for more details. <br />
<br />
You should have received a copy of the GNU Lesser General Public License along with the KUKA-UI. If not, see <a href="http://www.gnu.org/licenses/">http://www.gnu.org/licenses/</a>. </dd></dl>
</div><h2 class="groupheader">Function Documentation</h2>
<a id="a0ac01392e26390e74295e950069437fd"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a0ac01392e26390e74295e950069437fd">&#9670;&nbsp;</a></span>atiBias()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void atiBias </td>
          <td>(</td>
          <td class="paramtype">int&#160;</td>
          <td class="paramname"><em>cport_nr</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method biases the sensor using the ATI controller. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">cport_nr</td><td>The serial port for communicating with ATI controller.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="a1eb117ab2c917734bd1b69e76db77305"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a1eb117ab2c917734bd1b69e76db77305">&#9670;&nbsp;</a></span>killAti()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void killAti </td>
          <td>(</td>
          <td class="paramtype">int&#160;</td>
          <td class="paramname"><em>cport_nr</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method closes the serial port. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">cport_nr</td><td>The opened serial port to be closed.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="a3ab7e78262ee34fb3ed95ade3bd5bcfb"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a3ab7e78262ee34fb3ed95ade3bd5bcfb">&#9670;&nbsp;</a></span>runAtiSensor()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void runAtiSensor </td>
          <td>(</td>
          <td class="paramtype">System::ComponentModel::BackgroundWorker^&#160;</td>
          <td class="paramname"><em>workerAtiSensor</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype"><a class="el" href="structati_vec.html">atiVec</a> &amp;&#160;</td>
          <td class="paramname"><em>atiVector</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">int&#160;</td>
          <td class="paramname"><em>cport_nr</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method read the sensor connected via ATI controller. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">workerAtiSensor</td><td>A seperate System Component Model Background Worker for ATI controller communications.</td></tr>
    <tr><td class="paramname">atiVector</td><td>A vecor containing the data from force/torque sensor.</td></tr>
    <tr><td class="paramname">cport_nr</td><td>The serial port for communicating with ATI controller.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

