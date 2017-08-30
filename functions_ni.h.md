

<p>Header file for communicating with National Instruments DAQ.  
<a href="#details">More...</a></p>
<table class="memberdecls">
<tr class="heading"><td colspan="2"><h2 class="groupheader"><a name="func-members"></a>
Functions</h2></td></tr>
<tr class="memitem:ae63e6bd65901d0f5a72ba16a6f7da039"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_ni_8h.html#ae63e6bd65901d0f5a72ba16a6f7da039">stratNi</a> (System::ComponentModel::BackgroundWorker^ workerNi, <a class="el" href="structni_vec.html">niVec</a> &amp;recVec, <a class="el" href="structni_vec.html">niVec</a> &amp;command, TaskHandle &amp;tsk, float *feedbackForce, float *NiPID, bool &amp;trajFlag)</td></tr>
<tr class="memdesc:ae63e6bd65901d0f5a72ba16a6f7da039"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method is the constant running of the following cycle:<br />
-reading the values<br />
.  <a href="#ae63e6bd65901d0f5a72ba16a6f7da039">More...</a><br /></td></tr>
<tr class="separator:ae63e6bd65901d0f5a72ba16a6f7da039"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:ae49eaf0c352f7b10254850cc26914c2b"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_ni_8h.html#ae49eaf0c352f7b10254850cc26914c2b">kill</a> (TaskHandle &amp;tsk)</td></tr>
<tr class="memdesc:ae49eaf0c352f7b10254850cc26914c2b"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method stops NI DAQ Real-Time Task.  <a href="#ae49eaf0c352f7b10254850cc26914c2b">More...</a><br /></td></tr>
<tr class="separator:ae49eaf0c352f7b10254850cc26914c2b"><td class="memSeparator" colspan="2">&#160;</td></tr>
</table>
<a name="details" id="details"></a><h2 class="groupheader">Detailed Description</h2>
<div class="textblock"><p>Header file for communicating with National Instruments DAQ. </p>
<p>The declarations for the <a class="el" href="functions_ni_8cpp.html" title="Implementation file for communicating with the National instrument Data Acquisition Device...">functionsNi.cpp</a></p>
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
<a id="ae49eaf0c352f7b10254850cc26914c2b"></a>
<h2 class="memtitle"><span class="permalink"><a href="#ae49eaf0c352f7b10254850cc26914c2b">&#9670;&nbsp;</a></span>kill()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void kill </td>
          <td>(</td>
          <td class="paramtype">TaskHandle &amp;&#160;</td>
          <td class="paramname"><em>tsk</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method stops NI DAQ Real-Time Task. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">tsk</td><td>The NI Task ID.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="ae63e6bd65901d0f5a72ba16a6f7da039"></a>
<h2 class="memtitle"><span class="permalink"><a href="#ae63e6bd65901d0f5a72ba16a6f7da039">&#9670;&nbsp;</a></span>stratNi()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void stratNi </td>
          <td>(</td>
          <td class="paramtype">System::ComponentModel::BackgroundWorker^&#160;</td>
          <td class="paramname"><em>workerNi</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype"><a class="el" href="structni_vec.html">niVec</a> &amp;&#160;</td>
          <td class="paramname"><em>recVec</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype"><a class="el" href="structni_vec.html">niVec</a> &amp;&#160;</td>
          <td class="paramname"><em>command</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">TaskHandle &amp;&#160;</td>
          <td class="paramname"><em>tsk</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>feedbackForce</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>NiPID</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">bool &amp;&#160;</td>
          <td class="paramname"><em>trajFlag</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method is the constant running of the following cycle:<br />
-reading the values<br />
. </p>
<ul>
<li>producing PID control signal<br />
</li>
<li>sending the commands</li>
</ul>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">workerNi</td><td>A seperate System Component Model Background Worker for NI DAQ communications.</td></tr>
    <tr><td class="paramname">recVec</td><td>A vector containing all read signals.</td></tr>
    <tr><td class="paramname">command</td><td>A vector containing all command signals.</td></tr>
    <tr><td class="paramname">tsk</td><td>The real-time NI DAQ task.</td></tr>
    <tr><td class="paramname">feedbackForce</td><td>A float for the force that is being fed back from the Phidgets loadcells.</td></tr>
    <tr><td class="paramname">NiPID</td><td>PID parameters.</td></tr>
    <tr><td class="paramname">trajFlag</td><td>A flag for indicating if KUKA UI is in middle of trajectory planned for a specific pose. If trajFlag is true, it shows that KUKA UI is busy applying a trajectory for reaching to a particular pose. This flag is for making sure that the PID controller reached a low error.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>


