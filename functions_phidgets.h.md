
<p>Header file for communicating with Phidgets.  
<a href="#details">More...</a></p>
<table class="memberdecls">
<tr class="heading"><td colspan="2"><h2 class="groupheader"><a name="func-members"></a>
Functions</h2></td></tr>
<tr class="memitem:adda55f257620c6b6b20605226bdb86b5"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="#adda55f257620c6b6b20605226bdb86b5">runPhidgets</a> (System::ComponentModel::BackgroundWorker^ workerPhidgets, float *calMatrix, float *calibratedPhidgets, CPhidgetBridgeHandle &amp;bridge, <a class="el" href="structphidgets_vec.html">phidgetsVec</a> &amp;phiVec)</td></tr>
<tr class="memdesc:adda55f257620c6b6b20605226bdb86b5"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method reads data from Phidgets.  <a href="#adda55f257620c6b6b20605226bdb86b5">More...</a><br /></td></tr>
<tr class="separator:adda55f257620c6b6b20605226bdb86b5"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a67059f0cffeb4f02d905b7b8203bd909"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="#a67059f0cffeb4f02d905b7b8203bd909">killPhidgets</a> (CPhidgetBridgeHandle &amp;bridge)</td></tr>
<tr class="memdesc:a67059f0cffeb4f02d905b7b8203bd909"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method stops the Phidgets.  <a href="#a67059f0cffeb4f02d905b7b8203bd909">More...</a><br /></td></tr>
<tr class="separator:a67059f0cffeb4f02d905b7b8203bd909"><td class="memSeparator" colspan="2">&#160;</td></tr>
</table>
<a name="details" id="details"></a><h2 class="groupheader">Detailed Description</h2>
<div class="textblock"><p>Header file for communicating with Phidgets. </p>
<p>The declarations here are for the <a class="el" href="functions_phidgets_8cpp.html" title="Implementation file for communicating with Phidgets. ">functionsPhidgets.cpp</a></p>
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
<a id="a67059f0cffeb4f02d905b7b8203bd909"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a67059f0cffeb4f02d905b7b8203bd909">&#9670;&nbsp;</a></span>killPhidgets()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void killPhidgets </td>
          <td>(</td>
          <td class="paramtype">CPhidgetBridgeHandle &amp;&#160;</td>
          <td class="paramname"><em>bridge</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method stops the Phidgets. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">bridge</td><td>The Phidget Bridge ID.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="adda55f257620c6b6b20605226bdb86b5"></a>
<h2 class="memtitle"><span class="permalink"><a href="#adda55f257620c6b6b20605226bdb86b5">&#9670;&nbsp;</a></span>runPhidgets()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void runPhidgets </td>
          <td>(</td>
          <td class="paramtype">System::ComponentModel::BackgroundWorker^&#160;</td>
          <td class="paramname"><em>workerPhidgets</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>calMatrix</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>calibratedPhidgets</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">CPhidgetBridgeHandle &amp;&#160;</td>
          <td class="paramname"><em>bridge</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype"><a class="el" href="structphidgets_vec.html">phidgetsVec</a> &amp;&#160;</td>
          <td class="paramname"><em>phiVec</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method reads data from Phidgets. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">workerPhidgets</td><td>A seperate System Component Model Background Worker for Phidgets communications.</td></tr>
    <tr><td class="paramname">calMatrix</td><td>The matrix of Calibration for each bridge input.</td></tr>
    <tr><td class="paramname">calibratedPhidgets</td><td>The calibrated data read from Phidgets.</td></tr>
    <tr><td class="paramname">bridge</td><td>The Phidget Bridge ID.</td></tr>
    <tr><td class="paramname">phiVec</td><td>The vector of raw data read from Phidgets.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

