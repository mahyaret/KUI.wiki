<p>Header file for communicating with KUKA, trajectory generations, and geometrical transformations.  
<a href="#details">More...</a></p>

<p><a href="functions_8h_source.html">Go to the source code of this file.</a></p>
<table class="memberdecls">
<tr class="heading"><td colspan="2"><h2 class="groupheader"><a name="func-members"></a>
Functions</h2></td></tr>
<tr class="memitem:ae46265a269502643355163365dac2449"><td class="memItemLeft" align="right" valign="top">float *&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#ae46265a269502643355163365dac2449">rot2angle</a> (float *rot)</td></tr>
<tr class="memdesc:ae46265a269502643355163365dac2449"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method obtains Euler angles from the transformation matrix.  <a href="#ae46265a269502643355163365dac2449">More...</a><br /></td></tr>
<tr class="separator:ae46265a269502643355163365dac2449"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a6f7117ba297554f92cd9f74cb92e84db"><td class="memItemLeft" align="right" valign="top">float *&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a6f7117ba297554f92cd9f74cb92e84db">angle2rot</a> (float *angle)</td></tr>
<tr class="memdesc:a6f7117ba297554f92cd9f74cb92e84db"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method constructs the transformation matrix using the Euler angles.  <a href="#a6f7117ba297554f92cd9f74cb92e84db">More...</a><br /></td></tr>
<tr class="separator:a6f7117ba297554f92cd9f74cb92e84db"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:af3e32657c50564111148c55eb12ebebd"><td class="memItemLeft" align="right" valign="top">float&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#af3e32657c50564111148c55eb12ebebd">deg2rad</a> (float deg)</td></tr>
<tr class="memdesc:af3e32657c50564111148c55eb12ebebd"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method converts a float degree value to a float radian value.  <a href="#af3e32657c50564111148c55eb12ebebd">More...</a><br /></td></tr>
<tr class="separator:af3e32657c50564111148c55eb12ebebd"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:aa6e46ff4d5b89c9048b7a8f6250d0f04"><td class="memItemLeft" align="right" valign="top">float&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#aa6e46ff4d5b89c9048b7a8f6250d0f04">rad2deg</a> (float rad)</td></tr>
<tr class="memdesc:aa6e46ff4d5b89c9048b7a8f6250d0f04"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method converts a float radian value to a float degree value.  <a href="#aa6e46ff4d5b89c9048b7a8f6250d0f04">More...</a><br /></td></tr>
<tr class="separator:aa6e46ff4d5b89c9048b7a8f6250d0f04"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a3d57b8fb0f3a13ea988a0c30b4571522"><td class="memItemLeft" align="right" valign="top">float&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a3d57b8fb0f3a13ea988a0c30b4571522">mm2m</a> (float mm)</td></tr>
<tr class="memdesc:a3d57b8fb0f3a13ea988a0c30b4571522"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method converts a float millimeter value to a float meter value.  <a href="#a3d57b8fb0f3a13ea988a0c30b4571522">More...</a><br /></td></tr>
<tr class="separator:a3d57b8fb0f3a13ea988a0c30b4571522"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a93073c2d9503c1f9e89964c3360e98e7"><td class="memItemLeft" align="right" valign="top">float&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a93073c2d9503c1f9e89964c3360e98e7">m2mm</a> (float m)</td></tr>
<tr class="memdesc:a93073c2d9503c1f9e89964c3360e98e7"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method converts a float meter value to a float millimeter value.  <a href="#a93073c2d9503c1f9e89964c3360e98e7">More...</a><br /></td></tr>
<tr class="separator:a93073c2d9503c1f9e89964c3360e98e7"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:aed2fc0981237b5563f61294f51f62d99"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#aed2fc0981237b5563f61294f51f62d99">saveToFile</a> (System::String^ str, System::String ^ Addr)</td></tr>
<tr class="memdesc:aed2fc0981237b5563f61294f51f62d99"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method saves a string in a file.  <a href="#aed2fc0981237b5563f61294f51f62d99">More...</a><br /></td></tr>
<tr class="separator:aed2fc0981237b5563f61294f51f62d99"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:ac568cb4170df2ae0554eabbbe6aaaab9"><td class="memItemLeft" align="right" valign="top">System::String ^&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#ac568cb4170df2ae0554eabbbe6aaaab9">readFromDataGridView</a> (System::Windows::Forms::DataGridView ^ DataView)</td></tr>
<tr class="memdesc:ac568cb4170df2ae0554eabbbe6aaaab9"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method creates a savable line out of a Data Grid View.  <a href="#ac568cb4170df2ae0554eabbbe6aaaab9">More...</a><br /></td></tr>
<tr class="separator:ac568cb4170df2ae0554eabbbe6aaaab9"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:ac86ee5cc88f96ae2536cedb9e151475f"><td class="memItemLeft" align="right" valign="top">System::String ^&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#ac86ee5cc88f96ae2536cedb9e151475f">loadFromFile</a> (System::String ^ Addr, int &amp;count)</td></tr>
<tr class="memdesc:ac86ee5cc88f96ae2536cedb9e151475f"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method loads the string from a file.  <a href="#ac86ee5cc88f96ae2536cedb9e151475f">More...</a><br /></td></tr>
<tr class="separator:ac86ee5cc88f96ae2536cedb9e151475f"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a90ccf1a09b742fe0438aed3ad265cbb2"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a90ccf1a09b742fe0438aed3ad265cbb2">writeToDataGridView</a> (System::Windows::Forms::DataGridView ^ DataView, System::String^ str, System::String^ delimiter)</td></tr>
<tr class="memdesc:a90ccf1a09b742fe0438aed3ad265cbb2"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method writes elements in the System String in the System windows Froms Data Grid View.  <a href="#a90ccf1a09b742fe0438aed3ad265cbb2">More...</a><br /></td></tr>
<tr class="separator:a90ccf1a09b742fe0438aed3ad265cbb2"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a032f13ada0b5152a5a123459408b33da"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a032f13ada0b5152a5a123459408b33da">compoundTrans</a> (float *eeRot, float *toolRot, float *rot)</td></tr>
<tr class="memdesc:a032f13ada0b5152a5a123459408b33da"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method compounds two matrices. rot = eeRot*toolRot;.  <a href="#a032f13ada0b5152a5a123459408b33da">More...</a><br /></td></tr>
<tr class="separator:a032f13ada0b5152a5a123459408b33da"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a36574052e548a5f0c78083b45737e8fa"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a36574052e548a5f0c78083b45737e8fa">rot2angle</a> (float *rot, float *angle)</td></tr>
<tr class="memdesc:a36574052e548a5f0c78083b45737e8fa"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method obtains Euler angles from the transformation matrix.  <a href="#a36574052e548a5f0c78083b45737e8fa">More...</a><br /></td></tr>
<tr class="separator:a36574052e548a5f0c78083b45737e8fa"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:add26c360fe0ab853b51e9a8abe45ec72"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#add26c360fe0ab853b51e9a8abe45ec72">angle2rot</a> (float *angle, float *rot)</td></tr>
<tr class="memdesc:add26c360fe0ab853b51e9a8abe45ec72"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method constructs the transformation matrix using the Euler angles.  <a href="#add26c360fe0ab853b51e9a8abe45ec72">More...</a><br /></td></tr>
<tr class="separator:add26c360fe0ab853b51e9a8abe45ec72"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a33c3036872ed9c97f8d254bc72e3dfd3"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a33c3036872ed9c97f8d254bc72e3dfd3">inverseTrans</a> (float *eeRot, float *toolRot, float *rot)</td></tr>
<tr class="memdesc:a33c3036872ed9c97f8d254bc72e3dfd3"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method constructs the KUKA rotation matrix considering the tool attached to the end-effector.<br />
rToolRot = toolRot(1:3,1:3);<br />
pToolRot = toolRot(1:3, 4);<br />
invToolRot = [transpose(rToolRot), -transpose(rToolRot)*pToolRot;0, 0, 0, 1];<br />
rot = eeRot*invToolRot;.  <a href="#a33c3036872ed9c97f8d254bc72e3dfd3">More...</a><br /></td></tr>
<tr class="separator:a33c3036872ed9c97f8d254bc72e3dfd3"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:af4ab845c383477260890f3bf61f1b055"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#af4ab845c383477260890f3bf61f1b055">disp</a> (float *rot, int row, int col)</td></tr>
<tr class="memdesc:af4ab845c383477260890f3bf61f1b055"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method is an auxiliary function for displaying a matrix.  <a href="#af4ab845c383477260890f3bf61f1b055">More...</a><br /></td></tr>
<tr class="separator:af4ab845c383477260890f3bf61f1b055"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:ab66353cdcf9135930564dad2261b161c"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#ab66353cdcf9135930564dad2261b161c">disp</a> (float *rot, int row, int col, char *name)</td></tr>
<tr class="memdesc:ab66353cdcf9135930564dad2261b161c"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method is an auxiliary function for displaying a matrix as well as its name.  <a href="#ab66353cdcf9135930564dad2261b161c">More...</a><br /></td></tr>
<tr class="separator:ab66353cdcf9135930564dad2261b161c"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:ae7b07baf769dabe22b0214dd440b2e71"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#ae7b07baf769dabe22b0214dd440b2e71">rot2quat</a> (float *rot, float *quat)</td></tr>
<tr class="memdesc:ae7b07baf769dabe22b0214dd440b2e71"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method obtains the quaternions from the transformation matrix.  <a href="#ae7b07baf769dabe22b0214dd440b2e71">More...</a><br /></td></tr>
<tr class="separator:ae7b07baf769dabe22b0214dd440b2e71"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a928537b129d5f1c39b2bb00cc88809ed"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a928537b129d5f1c39b2bb00cc88809ed">quat2rot</a> (float *quat, float *rot)</td></tr>
<tr class="memdesc:a928537b129d5f1c39b2bb00cc88809ed"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method constructs the transformation matrix using the quaternions.  <a href="#a928537b129d5f1c39b2bb00cc88809ed">More...</a><br /></td></tr>
<tr class="separator:a928537b129d5f1c39b2bb00cc88809ed"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a4e1cc86c1e291ad208fb79d7de38e3a5"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a4e1cc86c1e291ad208fb79d7de38e3a5">startLogging</a> (System::ComponentModel::BackgroundWorker^ workerLog, System::Windows::Forms::TextBox^ txtAdr, tFriMsrData &amp;msr, int selection, unsigned int &amp;j, <a class="el" href="structni_vec.html">niVec</a> &amp;recVec, <a class="el" href="structphidgets_vec.html">phidgetsVec</a> &amp;phiVec, float *calibratedPhidgets, <a class="el" href="structati_vec.html">atiVec</a> &amp;atiVector, float *ee)</td></tr>
<tr class="memdesc:a4e1cc86c1e291ad208fb79d7de38e3a5"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method selects desired variable using "selection" and logs their values.  <a href="#a4e1cc86c1e291ad208fb79d7de38e3a5">More...</a><br /></td></tr>
<tr class="separator:a4e1cc86c1e291ad208fb79d7de38e3a5"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:a78c1e8de940aa481b4208e56a45d2b67"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#a78c1e8de940aa481b4208e56a45d2b67">rot2vec</a> (float *rot, float *vec)</td></tr>
<tr class="memdesc:a78c1e8de940aa481b4208e56a45d2b67"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method rearranges the rotation matrix into a new float array to be fed into the trajectory generator. The new arrangement is meant for a better physical meaning of convergence.  <a href="#a78c1e8de940aa481b4208e56a45d2b67">More...</a><br /></td></tr>
<tr class="separator:a78c1e8de940aa481b4208e56a45d2b67"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:aaaef81061947f34ae437195d402f9caa"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#aaaef81061947f34ae437195d402f9caa">vec2rot</a> (float *vec, float *rot)</td></tr>
<tr class="memdesc:aaaef81061947f34ae437195d402f9caa"><td class="mdescLeft">&#160;</td><td class="mdescRight">This method arranges the new vector back to the transformation matrix.  <a href="#aaaef81061947f34ae437195d402f9caa">More...</a><br /></td></tr>
<tr class="separator:aaaef81061947f34ae437195d402f9caa"><td class="memSeparator" colspan="2">&#160;</td></tr>
<tr class="memitem:ab3c8a49398c8534ce0f1cbc38bb17ecb"><td class="memItemLeft" align="right" valign="top">void&#160;</td><td class="memItemRight" valign="bottom"><a class="el" href="functions_8h.html#ab3c8a49398c8534ce0f1cbc38bb17ecb">startFri</a> (System::ComponentModel::BackgroundWorker^ worker, tFriMsrData &amp;msr, tFriCmdData &amp;cmd, friRemote &amp;friInst, bool &amp;trajFlag, unsigned int &amp;j, unsigned int &amp;poseNum, char *kukaWriteCommand, float *tool, float *trg, float &amp;speed, float *cartStiffVals, float *simulinkTrg)</td></tr>
<tr class="memdesc:ab3c8a49398c8534ce0f1cbc38bb17ecb"><td class="mdescLeft">&#160;</td><td class="mdescRight">This is the main method responsible for starting the FRI communications and sending the commands to KUKA and receiving data from KUKA.  <a href="#ab3c8a49398c8534ce0f1cbc38bb17ecb">More...</a><br /></td></tr>
<tr class="separator:ab3c8a49398c8534ce0f1cbc38bb17ecb"><td class="memSeparator" colspan="2">&#160;</td></tr>
</table>
<a name="details" id="details"></a><h2 class="groupheader">Detailed Description</h2>
<div class="textblock"><p>Header file for communicating with KUKA, trajectory generations, and geometrical transformations. </p>
<p>The declarations here are for the functions.cpp</p>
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
<a id="a6f7117ba297554f92cd9f74cb92e84db"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a6f7117ba297554f92cd9f74cb92e84db">&#9670;&nbsp;</a></span>angle2rot() <span class="overload">[1/2]</span></h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">float* angle2rot </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>angle</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method constructs the transformation matrix using the Euler angles. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">angle</td><td>This is the pointer containing the Euler angles.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>A float array of the transformation matrix. </dd></dl>

</div>
</div>
<a id="add26c360fe0ab853b51e9a8abe45ec72"></a>
<h2 class="memtitle"><span class="permalink"><a href="#add26c360fe0ab853b51e9a8abe45ec72">&#9670;&nbsp;</a></span>angle2rot() <span class="overload">[2/2]</span></h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void angle2rot </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>angle</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method constructs the transformation matrix using the Euler angles. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">angle</td><td>This is the pointer containing the Euler angles.</td></tr>
    <tr><td class="paramname">rot</td><td>A float output array of the transformation matrix.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="a032f13ada0b5152a5a123459408b33da"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a032f13ada0b5152a5a123459408b33da">&#9670;&nbsp;</a></span>compoundTrans()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void compoundTrans </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>eeRot</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>toolRot</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method compounds two matrices. rot = eeRot*toolRot;. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">eeRot</td><td>Float array of the left matrix operand.</td></tr>
    <tr><td class="paramname">toolRot</td><td>Float array of the right matrix operand.</td></tr>
    <tr><td class="paramname">rot</td><td>Float output array of the result.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="af3e32657c50564111148c55eb12ebebd"></a>
<h2 class="memtitle"><span class="permalink"><a href="#af3e32657c50564111148c55eb12ebebd">&#9670;&nbsp;</a></span>deg2rad()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">float deg2rad </td>
          <td>(</td>
          <td class="paramtype">float&#160;</td>
          <td class="paramname"><em>deg</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method converts a float degree value to a float radian value. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">deg</td><td>A float degree value.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>A float radian value. </dd></dl>

</div>
</div>
<a id="af4ab845c383477260890f3bf61f1b055"></a>
<h2 class="memtitle"><span class="permalink"><a href="#af4ab845c383477260890f3bf61f1b055">&#9670;&nbsp;</a></span>disp() <span class="overload">[1/2]</span></h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void disp </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">int&#160;</td>
          <td class="paramname"><em>row</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">int&#160;</td>
          <td class="paramname"><em>col</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method is an auxiliary function for displaying a matrix. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">rot</td><td>A float array of the matrix to be displayed.</td></tr>
    <tr><td class="paramname">row</td><td>An integer specifying the number of rows.</td></tr>
    <tr><td class="paramname">col</td><td>An integer specifying the number of columns.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="ab66353cdcf9135930564dad2261b161c"></a>
<h2 class="memtitle"><span class="permalink"><a href="#ab66353cdcf9135930564dad2261b161c">&#9670;&nbsp;</a></span>disp() <span class="overload">[2/2]</span></h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void disp </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">int&#160;</td>
          <td class="paramname"><em>row</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">int&#160;</td>
          <td class="paramname"><em>col</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">char *&#160;</td>
          <td class="paramname"><em>name</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method is an auxiliary function for displaying a matrix as well as its name. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">rot</td><td>A float array of the matrix to be displayed.</td></tr>
    <tr><td class="paramname">row</td><td>An integer specifying the number of rows.</td></tr>
    <tr><td class="paramname">col</td><td>An integer specifying the number of columns</td></tr>
    <tr><td class="paramname">name</td><td>A character array of matrix's name.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="a33c3036872ed9c97f8d254bc72e3dfd3"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a33c3036872ed9c97f8d254bc72e3dfd3">&#9670;&nbsp;</a></span>inverseTrans()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void inverseTrans </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>eeRot</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>toolRot</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method constructs the KUKA rotation matrix considering the tool attached to the end-effector.<br />
rToolRot = toolRot(1:3,1:3);<br />
pToolRot = toolRot(1:3, 4);<br />
invToolRot = [transpose(rToolRot), -transpose(rToolRot)*pToolRot;0, 0, 0, 1];<br />
rot = eeRot*invToolRot;. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">eeRot</td><td>Float array of the KUKA end-effector rotation matrix.</td></tr>
    <tr><td class="paramname">toolRot</td><td>Float array of the Tool rotation matrix.</td></tr>
    <tr><td class="paramname">rot</td><td>Float output array of the rotation matrix to be fed into KUKA.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="ac86ee5cc88f96ae2536cedb9e151475f"></a>
<h2 class="memtitle"><span class="permalink"><a href="#ac86ee5cc88f96ae2536cedb9e151475f">&#9670;&nbsp;</a></span>loadFromFile()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">System::String ^ loadFromFile </td>
          <td>(</td>
          <td class="paramtype">System::String ^&#160;</td>
          <td class="paramname"><em>Addr</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">int &amp;&#160;</td>
          <td class="paramname"><em>count</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method loads the string from a file. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">Addr</td><td>System String of the location of the file.</td></tr>
    <tr><td class="paramname">count</td><td>The integer number of lines loaded from the file.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>System String that is loaded from the file. </dd></dl>

</div>
</div>
<a id="a93073c2d9503c1f9e89964c3360e98e7"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a93073c2d9503c1f9e89964c3360e98e7">&#9670;&nbsp;</a></span>m2mm()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">float m2mm </td>
          <td>(</td>
          <td class="paramtype">float&#160;</td>
          <td class="paramname"><em>m</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method converts a float meter value to a float millimeter value. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">m</td><td>A float meter value.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>A float millimeter value. </dd></dl>

</div>
</div>
<a id="a3d57b8fb0f3a13ea988a0c30b4571522"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a3d57b8fb0f3a13ea988a0c30b4571522">&#9670;&nbsp;</a></span>mm2m()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">float mm2m </td>
          <td>(</td>
          <td class="paramtype">float&#160;</td>
          <td class="paramname"><em>mm</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method converts a float millimeter value to a float meter value. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">mm</td><td>A float millimeter value.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>A float meter value. </dd></dl>

</div>
</div>
<a id="a928537b129d5f1c39b2bb00cc88809ed"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a928537b129d5f1c39b2bb00cc88809ed">&#9670;&nbsp;</a></span>quat2rot()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void quat2rot </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>quat</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method constructs the transformation matrix using the quaternions. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">quat</td><td>This is the pointer containing the quaternions.</td></tr>
    <tr><td class="paramname">rot</td><td>A float output array of the transformation matrix.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="aa6e46ff4d5b89c9048b7a8f6250d0f04"></a>
<h2 class="memtitle"><span class="permalink"><a href="#aa6e46ff4d5b89c9048b7a8f6250d0f04">&#9670;&nbsp;</a></span>rad2deg()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">float rad2deg </td>
          <td>(</td>
          <td class="paramtype">float&#160;</td>
          <td class="paramname"><em>rad</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method converts a float radian value to a float degree value. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">rad</td><td>A float radian value.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>A float degree value. </dd></dl>

</div>
</div>
<a id="ac568cb4170df2ae0554eabbbe6aaaab9"></a>
<h2 class="memtitle"><span class="permalink"><a href="#ac568cb4170df2ae0554eabbbe6aaaab9">&#9670;&nbsp;</a></span>readFromDataGridView()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">System::String readFromDataGridView </td>
          <td>(</td>
          <td class="paramtype">System::Windows::Forms::DataGridView ^&#160;</td>
          <td class="paramname"><em>DataView</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method creates a savable line out of a Data Grid View. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">DataView</td><td>System Windows Forms Data Grid View element.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>A String that can be saved into a file. </dd></dl>

</div>
</div>
<a id="ae46265a269502643355163365dac2449"></a>
<h2 class="memtitle"><span class="permalink"><a href="#ae46265a269502643355163365dac2449">&#9670;&nbsp;</a></span>rot2angle() <span class="overload">[1/2]</span></h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">float* rot2angle </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em></td><td>)</td>
          <td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method obtains Euler angles from the transformation matrix. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">rot</td><td>This is the pointer containing the rotation matrix.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>A float array of the Euler angles. </dd></dl>

</div>
</div>
<a id="a36574052e548a5f0c78083b45737e8fa"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a36574052e548a5f0c78083b45737e8fa">&#9670;&nbsp;</a></span>rot2angle() <span class="overload">[2/2]</span></h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void rot2angle </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>angle</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method obtains Euler angles from the transformation matrix. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">rot</td><td>This is the pointer containing the rotation matrix.</td></tr>
    <tr><td class="paramname">angle</td><td>A float output array of the Euler angles.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="ae7b07baf769dabe22b0214dd440b2e71"></a>
<h2 class="memtitle"><span class="permalink"><a href="#ae7b07baf769dabe22b0214dd440b2e71">&#9670;&nbsp;</a></span>rot2quat()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void rot2quat </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>quat</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method obtains the quaternions from the transformation matrix. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">rot</td><td>A float array of the transformation matrix.</td></tr>
    <tr><td class="paramname">quat</td><td>This is the output pointer containing the quaternions.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="a78c1e8de940aa481b4208e56a45d2b67"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a78c1e8de940aa481b4208e56a45d2b67">&#9670;&nbsp;</a></span>rot2vec()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void rot2vec </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>vec</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method rearranges the rotation matrix into a new float array to be fed into the trajectory generator. The new arrangement is meant for a better physical meaning of convergence. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">rot</td><td>A float array of the transformation matrix.</td></tr>
    <tr><td class="paramname">vec</td><td>A float output array of the new arrangement.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="aed2fc0981237b5563f61294f51f62d99"></a>
<h2 class="memtitle"><span class="permalink"><a href="#aed2fc0981237b5563f61294f51f62d99">&#9670;&nbsp;</a></span>saveToFile()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void saveToFile </td>
          <td>(</td>
          <td class="paramtype">System::String^&#160;</td>
          <td class="paramname"><em>str</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">System::String ^&#160;</td>
          <td class="paramname"><em>Addr</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method saves a string in a file. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">str</td><td>A System String containing the line to be saved into the file.</td></tr>
    <tr><td class="paramname">Addr</td><td>A System String containing the desired address for the file.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="ab3c8a49398c8534ce0f1cbc38bb17ecb"></a>
<h2 class="memtitle"><span class="permalink"><a href="#ab3c8a49398c8534ce0f1cbc38bb17ecb">&#9670;&nbsp;</a></span>startFri()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void startFri </td>
          <td>(</td>
          <td class="paramtype">System::ComponentModel::BackgroundWorker^&#160;</td>
          <td class="paramname"><em>worker</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">tFriMsrData &amp;&#160;</td>
          <td class="paramname"><em>msr</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">tFriCmdData &amp;&#160;</td>
          <td class="paramname"><em>cmd</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">friRemote &amp;&#160;</td>
          <td class="paramname"><em>friInst</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">bool &amp;&#160;</td>
          <td class="paramname"><em>trajFlag</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">unsigned int &amp;&#160;</td>
          <td class="paramname"><em>j</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">unsigned int &amp;&#160;</td>
          <td class="paramname"><em>poseNum</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">char *&#160;</td>
          <td class="paramname"><em>kukaWriteCommand</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>tool</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>trg</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float &amp;&#160;</td>
          <td class="paramname"><em>speed</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>cartStiffVals</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>simulinkTrg</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This is the main method responsible for starting the FRI communications and sending the commands to KUKA and receiving data from KUKA. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">worker</td><td>A seperate System Component Model Background Worker for FRI communications.</td></tr>
    <tr><td class="paramname">msr</td><td>The msr variable containing KUKA parameters.</td></tr>
    <tr><td class="paramname">cmd</td><td>The cmd variable containing KUKA commands.</td></tr>
    <tr><td class="paramname">friInst</td><td>The friInst variable containing KUKA parameters.</td></tr>
    <tr><td class="paramname">trajFlag</td><td>A flag for indicating if KUKA UI is in middle of trajectory planned for a specific pose. If trajFlag is true, it shows that KUKA UI is busy applying a trajectory for reaching to a particular pose.</td></tr>
    <tr><td class="paramname">j</td><td>An index for the pose that currently is being done.</td></tr>
    <tr><td class="paramname">poseNum</td><td>poseNum is the number of Cartesian poses set for KUKA to reach.</td></tr>
    <tr><td class="paramname">kukaWriteCommand</td><td>A string of KUKA command for displaying purposes.</td></tr>
    <tr><td class="paramname">tool</td><td>A float array of the attached tool Euler angles.</td></tr>
    <tr><td class="paramname">trg</td><td>A float array of the attached the target pose Euler angles.</td></tr>
    <tr><td class="paramname">speed</td><td>A float for setting the maximum velocity and acceleration for trajectory generation.</td></tr>
    <tr><td class="paramname">cartStiffVals</td><td>A KUKA parameter for setting the robot stiffness for the Cartesian mode.</td></tr>
    <tr><td class="paramname">simulinkTrg</td><td>A float array of the target joint variables sent from MATLAB Simulink.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="a4e1cc86c1e291ad208fb79d7de38e3a5"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a4e1cc86c1e291ad208fb79d7de38e3a5">&#9670;&nbsp;</a></span>startLogging()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void startLogging </td>
          <td>(</td>
          <td class="paramtype">System::ComponentModel::BackgroundWorker^&#160;</td>
          <td class="paramname"><em>workerLog</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">System::Windows::Forms::TextBox^&#160;</td>
          <td class="paramname"><em>txtAdr</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">tFriMsrData &amp;&#160;</td>
          <td class="paramname"><em>msr</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">int&#160;</td>
          <td class="paramname"><em>selection</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">unsigned int &amp;&#160;</td>
          <td class="paramname"><em>j</em>, </td>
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
          <td class="paramtype"><a class="el" href="structphidgets_vec.html">phidgetsVec</a> &amp;&#160;</td>
          <td class="paramname"><em>phiVec</em>, </td>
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
          <td class="paramtype"><a class="el" href="structati_vec.html">atiVec</a> &amp;&#160;</td>
          <td class="paramname"><em>atiVector</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>ee</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method selects desired variable using "selection" and logs their values. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">workerLog</td><td>A seperate System Component Model Background Worker for logging.</td></tr>
    <tr><td class="paramname">txtAdr</td><td>A String of address for saving the log file.</td></tr>
    <tr><td class="paramname">msr</td><td>The msr variable containing all KUKA parameters.</td></tr>
    <tr><td class="paramname">selection</td><td>An integer variable that is used to perform a bitwise logical AND operation. The bitwise operator performs a bitwise logical AND between this variable and the constant assigned to the desired variable for logging. It takes each corresponding bit for both expressions. The bits in the result are set to 1 if and only if both bits in the input expressions have a value of 1; otherwise, the bit in the result is set to 0. For example, the binary representation of 170 (selection) is 0000 0000 1010 1010. The binary representation of 2 (a constant assigned for representing a variable to be logged or B) is 0000 0000 0000 0010. Performing the bitwise AND operation on these two values produces the binary result 0000 0000 0000 0010, which is decimal 2. <br />
(A &amp; B)<br />
0000 0000 1010 1010<br />
0000 0000 0000 0010<br />
----------------&mdash;<br />
0000 0000 0000 0010<br />
 </td></tr>
    <tr><td class="paramname">j</td><td>An unsigned integer showing the current KUKA pose command number.</td></tr>
    <tr><td class="paramname">recVec</td><td>A vector containing all variables read from NI DAQ.</td></tr>
    <tr><td class="paramname">phiVec</td><td>A vector containing variables read from Phidgets.</td></tr>
    <tr><td class="paramname">calibratedPhidgets</td><td>A float array containing calibrated values for Phidgets data.</td></tr>
    <tr><td class="paramname">atiVector</td><td>A vector containing force/torque data read from ATI controller.</td></tr>
    <tr><td class="paramname">rot</td><td>A float array of the transformation matrix.</td></tr>
    <tr><td class="paramname">ee</td><td>A float array of the transformation matrix with the attached tool considered.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="aaaef81061947f34ae437195d402f9caa"></a>
<h2 class="memtitle"><span class="permalink"><a href="#aaaef81061947f34ae437195d402f9caa">&#9670;&nbsp;</a></span>vec2rot()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void vec2rot </td>
          <td>(</td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>vec</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">float *&#160;</td>
          <td class="paramname"><em>rot</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method arranges the new vector back to the transformation matrix. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">vec</td><td>A float array of the new arrangement.</td></tr>
    <tr><td class="paramname">rot</td><td>A float output array of the transformation matrix.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
<a id="a90ccf1a09b742fe0438aed3ad265cbb2"></a>
<h2 class="memtitle"><span class="permalink"><a href="#a90ccf1a09b742fe0438aed3ad265cbb2">&#9670;&nbsp;</a></span>writeToDataGridView()</h2>

<div class="memitem">
<div class="memproto">
      <table class="memname">
        <tr>
          <td class="memname">void writeToDataGridView </td>
          <td>(</td>
          <td class="paramtype">System::Windows::Forms::DataGridView ^&#160;</td>
          <td class="paramname"><em>DataView</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">System::String^&#160;</td>
          <td class="paramname"><em>str</em>, </td>
        </tr>
        <tr>
          <td class="paramkey"></td>
          <td></td>
          <td class="paramtype">System::String^&#160;</td>
          <td class="paramname"><em>delimiter</em>&#160;</td>
        </tr>
        <tr>
          <td></td>
          <td>)</td>
          <td></td><td></td>
        </tr>
      </table>
</div><div class="memdoc">

<p>This method writes elements in the System String in the System windows Froms Data Grid View. </p>
<dl class="params"><dt>Parameters</dt><dd>
  <table class="params">
    <tr><td class="paramname">DataView</td><td>The name of the System windows Forms Data Grid View.</td></tr>
    <tr><td class="paramname">str</td><td>System string to be parsed and written in the Data Grid View.</td></tr>
    <tr><td class="paramname">delimiter</td><td>System String for distinguishing each element in the string.</td></tr>
  </table>
  </dd>
</dl>
<dl class="section return"><dt>Returns</dt><dd>The output is a void. </dd></dl>

</div>
</div>
</div><!-- contents -->
<!-- start footer part -->
<hr class="footer"/><address class="footer"><small>
Generated by &#160;<a href="http://www.doxygen.org/index.html">
<img class="footer" src="doxygen.png" alt="doxygen"/>
</a> 1.8.13
</small></address>
</body>
</html>
