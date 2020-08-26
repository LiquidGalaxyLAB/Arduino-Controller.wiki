## This is the basic function for creating KMLs for browsing on Liquid Galaxy.

This function has an extremely simple operation, just concatenates all the coordinates in a single String, which is sent to the Liquid Galaxy Master.

<pre>
<font color="#00979c">String</font> <font color="#000000">MakeKML</font><font color="#000000">(</font><font color="#00979c">String</font> <font color="#000000">longitude</font><font color="#434f54">,</font> <font color="#00979c">String</font> <font color="#000000">latitude</font><font color="#434f54">,</font> <font color="#00979c">String</font> <font color="#000000">range</font><font color="#000000">)</font>
<font color="#000000">{</font>
 &nbsp;<font color="#000000">CoordOrbit</font><font color="#000000">[</font><font color="#000000">0</font><font color="#000000">]</font> <font color="#434f54">=</font> <font color="#000000">longitude</font><font color="#000000">;</font> &nbsp;
 &nbsp;<font color="#000000">CoordOrbit</font><font color="#000000">[</font><font color="#000000">1</font><font color="#000000">]</font> <font color="#434f54">=</font> <font color="#000000">latitude</font><font color="#000000">;</font> 
 &nbsp;<font color="#000000">CoordOrbit</font><font color="#000000">[</font><font color="#000000">2</font><font color="#000000">]</font><font color="#434f54">=</font> <font color="#000000">range</font><font color="#000000">;</font>
 &nbsp;<font color="#00979c">String</font> <font color="#000000">kml</font> <font color="#434f54">=</font><font color="#005c5f">&#34;flytoview=&lt;LookAt&gt;&lt;longitude&gt;&#34;</font><font color="#000000">;</font>
 &nbsp;<font color="#000000">kml</font> <font color="#434f54">+=</font> <font color="#000000">longitude</font><font color="#000000">;</font>
 &nbsp;<font color="#000000">kml</font> <font color="#434f54">+=</font> <font color="#005c5f">&#34;&lt;&#47;longitude&gt;&lt;latitude&gt;&#34;</font><font color="#000000">;</font>
 &nbsp;<font color="#000000">kml</font> <font color="#434f54">+=</font><font color="#000000">latitude</font> <font color="#000000">;</font>
 &nbsp;<font color="#000000">kml</font> <font color="#434f54">+=</font> <font color="#005c5f">&#34;&lt;&#47;latitude&gt;&lt;range&gt;&#34;</font><font color="#000000">;</font>
 &nbsp;<font color="#000000">kml</font> <font color="#434f54">+=</font> <font color="#000000">range</font><font color="#000000">;</font>
 &nbsp;<font color="#000000">kml</font> <font color="#434f54">+=</font> <font color="#005c5f">&#34;&lt;&#47;range&gt;&lt;&#47;LookAt&gt;&#34;</font><font color="#000000">;</font>
 &nbsp;<font color="#5e6d03">return</font> <font color="#000000">kml</font><font color="#000000">;</font>
<font color="#000000">}</font>

</pre>

The KML is a text file that must be written to /tmp/query.txt on the Liquid Galaxy master PC.
Performing this command Liquid Galaxy will know where to go and will fly to that point, then this file is automatically deleted and the user can send a new KML with new coordinates or actions.

For more information on creating KMLs and their main features click [here](https://developers.google.com/kml/documentation/kml_tut?hl=pt-br)

<pre>
<font color="#00979c">void</font> <font color="#000000">MakeOrbit</font><font color="#000000">(</font><font color="#000000">)</font>
<font color="#000000">{</font>
 &nbsp;<font color="#00979c">String</font> <font color="#000000">kmlOrbit</font> <font color="#434f54">=</font> <font color="#005c5f">&#34;&#34;</font><font color="#000000">;</font>
 &nbsp;&nbsp;<font color="#5e6d03">for</font><font color="#000000">(</font><font color="#00979c">int</font> <font color="#000000">g</font> <font color="#434f54">=</font><font color="#000000">0</font><font color="#000000">;</font> <font color="#000000">g</font><font color="#434f54">&lt;</font><font color="#000000">361</font><font color="#000000">;</font> <font color="#000000">g</font> <font color="#434f54">++</font><font color="#000000">)</font>
 &nbsp;&nbsp;&nbsp;<font color="#000000">{</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">=</font> <font color="#005c5f">&#34;&#34;</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">=</font> <font color="#005c5f">&#34;flytoview=&lt;LookAt&gt;&lt;longitude&gt;&#34;</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">+=</font> <font color="#000000">CoordOrbit</font><font color="#000000">[</font><font color="#000000">0</font><font color="#000000">]</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">+=</font> <font color="#005c5f">&#34;&lt;&#47;longitude&gt;&lt;latitude&gt;&#34;</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">+=</font> <font color="#000000">CoordOrbit</font><font color="#000000">[</font><font color="#000000">1</font><font color="#000000">]</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">+=</font> <font color="#005c5f">&#34;&lt;&#47;latitude&gt;&lt;heading&gt;&#34;</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">+=</font> <font color="#00979c">String</font><font color="#000000">(</font><font color="#000000">g</font><font color="#000000">)</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">+=</font> <font color="#005c5f">&#34;&lt;&#47;heading&gt;&lt;range&gt;&#34;</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">+=</font> <font color="#000000">CoordOrbit</font><font color="#000000">[</font><font color="#000000">2</font><font color="#000000">]</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000">kmlOrbit</font> <font color="#434f54">+=</font> <font color="#005c5f">&#34;&lt;&#47;range&gt;&lt;tilt&gt;40&lt;&#47;tilt&gt;&lt;&#47;LookAt&gt;&#34;</font><font color="#000000">;</font>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#5e6d03">return</font> <font color="#000000">kmlOrbit</font><font color="#000000">;</font>
 &nbsp;&nbsp;<font color="#000000">}</font>
<font color="#000000">}</font>

</pre>

To perform an orbit in a specific location, just pass the coordinates and add the heading reference in the creation of the KML, thus changing the headin value and updating directly with the liquid galaxy, a complete orbit will be performed or it can be moved a few degrees in the camera angle, to the user’s taste.