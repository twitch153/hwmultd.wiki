<div name="index">
<p><a name="__index__"></a></p>

<ul>

	<li><a href="#name">NAME</a></li>
	<li><a href="#synopsis">SYNOPSIS</a></li>
	<li><a href="#description">DESCRIPTION</a></li>
	<li><a href="#options">OPTIONS</a></li>
	<li><a href="#signals">SIGNALS</a></li>
	<li><a href="#files">FILES</a></li>
	<ul>

		<li><a href="#main_configuration_file_options">MAIN CONFIGURATION FILE OPTIONS</a></li>
	</ul>

	<li><a href="#bugs">BUGS</a></li>
	<li><a href="#author">AUTHOR</a></li>
</ul>

<hr name="index" />
</div>

<p>
</p>
<h1><a name="name">NAME</a></h1>
<p><strong>hwmultd</strong> - multicast hardware information, or respond to mutlicasted
hardware information</p>
<p>
</p>
<hr />
<h1><a name="synopsis">SYNOPSIS</a></h1>
<p><strong>hwmultd</strong> [-h] [-v] [-c <em class="file">config</em> ]</p>
<p>
</p>
<hr />
<h1><a name="description">DESCRIPTION</a></h1>
<p><strong>hwmultd</strong> operates in one of two modes (or both).  As a server,
<strong>hwmultd</strong> monitors hardware information and multicasts it so that
other computers in the same multicast group can act accordingly.  As a
client, <strong>hwmultd</strong> listens to multicasted hardware information and acts
accordingly.  For example, one box (the server) can multicast entropy
while others listening (the clients) can add it to their own entropy
pools.</p>
<p>
</p>
<hr />
<h1><a name="options">OPTIONS</a></h1>
<dl>
<dt><strong><a name="no_option" class="item"><strong>no option</strong></a></strong></dt>

<dd>
<p>This is the normal mode of operation.  <strong>hwmultd</strong> reads its
configuration file, drops root privileges, opens its log and
pid file and forks into the background as a daemon.</p>
</dd>
<dt><strong><a name="c_config" class="item"><strong>-c config</strong></a></strong></dt>

<dd>
<p>Use an alternate configuration file instead of the default
<em class="file">/etc/hwmultd/hwmultd.conf</em>.</p>
</dd>
<dt><strong><a name="h" class="item"><strong>-h</strong></a></strong></dt>

<dd>
<p>Do not fork into the background.  Print out information about
command line options and exit.</p>
</dd>
<dt><strong><a name="v" class="item"><strong>-v</strong></a></strong></dt>

<dd>
<p>Do not fork into the background.  Print out version information
and exit.</p>
</dd>
</dl>
<p>
</p>
<hr />
<h1><a name="signals">SIGNALS</a></h1>
<p><strong>hwmultd</strong> responds to three signals <em class="file">SIGTERM</em>, <em class="file">SIGHUP</em> and
<em class="file">SIGUSR1</em>.  All others blockable signals are masked.</p>
<dl>
<dt><strong><a name="sigterm" class="item"><em class="file">SIGTERM</em></a></strong></dt>

<dd>
<p>Exit cleanly.  Close all sockets, file descriptors and
unlink the pid file.</p>
</dd>
<dt><strong><a name="sighup" class="item"><em class="file">SIGHUP</em></a></strong></dt>

<dd>
<p>Reread the configuration file(s) and, depending on what mode
<strong>hwmultd</strong> is running in, restart the multicast client, server
or both.</p>
</dd>
<dt><strong><a name="sigusr1" class="item"><em class="file">SIGUSR1</em></a></strong></dt>

<dd>
<p>Reset the plugin hardware.  Depending on how the plugin works
with its hardware, this signal will instruct it to close and
reopen the hardware device.  This is useful in case the hardware
has gotten into a bad state.</p>
</dd>
</dl>
<p>
</p>
<hr />
<h1><a name="files">FILES</a></h1>
<dl>
<dt><strong><a name="etc_hwmultd_hmultd_conf" class="item"><em class="file">/etc/hwmultd/hmultd.conf</em></a></strong></dt>

<dd>
<p>The daemon's main configuration file.  Each line is interpreted as
case sensitive, white space delimited, <strong>key</strong> <strong>value</strong> pairs.  Malformed
lines are ignored.  Anything after an octothorpe '#' is also ignored.
A missing <strong>key</strong> <strong>value</strong>'s is interpreted as &quot;use the default value&quot;.</p>
</dd>
<dt><strong><a name="etc_hwmultd_plugin_mode_conf" class="item"><em class="file">/etc/hwmultd/plugin_mode.conf</em></a></strong></dt>

<dd>
<p>Per plugin configuration file(s).  Its format is the same as that of
the main configuration file.  The filename <em>plugin_mode.conf</em>
must correspond to the filename <em>plugin_molde.so</em> of the plugin that
consumes it.</p>
</dd>
<dt><strong><a name="usr_lib_hwmultd" class="item"><em class="file">/usr/lib/hwmultd/</em></a></strong></dt>

<dd>
<p>The directory where <strong>hwmultd</strong> searches for its plugins.  Plugin
names have the form <em>plugin_mode.so</em> where <em>plugin</em> is the name,
and <em>mode</em> is either <em>hw</em> for server mode (ie. read hardware and
multicast), or <em>cl</em> for client mode (ie. read multicated information
and act accordingly).</p>
<p>The number of plugins is growing.  Current plugins are</p>
<dl>
<dt><strong><a name="entropy_hw_so" class="item"><strong>entropy_hw.so</strong></a></strong></dt>

<dd>
<p>This server plugin reads some entropy device, by default
<em class="file">/dev/urandom</em>, and multicasts random data.  It is
configured by <strong>entropy_hw.conf</strong> which takes two options,
<strong>Device</strong> which specifies the device, and <strong>Bytes</strong> which
specifies the number of bytes to read per cycle.  See
the <strong>Timing</strong> option in <strong>MAIN CONFIGURATION FILE OPTIONS</strong>
below.</p>
</dd>
<dt><strong><a name="entropy_cl_so" class="item"><strong>entropy_cl.so</strong></a></strong></dt>

<dd>
<p>This client plugin accepts multicasted random data, as
provided by <strong>entropy_hw.so</strong>, and adds it to the local
entropy pool using <strong>ioctl</strong>() on the device specified by
the <strong>Device</strong> option in <strong>entropy_cl.conf</strong>.  Since <strong>hwmultd</strong>
drops privileges on startup, it must be configured to run with
sufficient privileges to execute <strong>ioctl</strong>(..., RNDADDENTROPY, ...).
Usually means root privileges.  See the <strong>User</strong> option
in <strong>MAIN CONFIGURATION FILE OPTIONS</strong> below.</p>
</dd>
<dt><strong><a name="example_hw_so" class="item"><strong>example_hw.so</strong></a></strong></dt>

<dd>
<p>This is an example server plugin which multicasts the
message set by the <strong>Message</strong> option in <strong>example_hw.conf</strong>.</p>
</dd>
<dt><strong><a name="example_cl_so" class="item"><strong>example_cl.so</strong></a></strong></dt>

<dd>
<p>This is an example client plugin which receives a
multicasted message but does nothing with it.  It logs a
string set by the <strong>Message</strong> option in <strong>example_cl.conf</strong>.</p>
</dd>
<dt><strong><a name="null_hw_so" class="item"><strong>null_hw.so</strong></a></strong></dt>

<dd>
<p>This is the &quot;do nothing&quot; hardware plugin.  It simulates
a device which always successfully (re)opens and closes,
and returns a null string when read.</p>
</dd>
<dt><strong><a name="null_cl_so" class="item"><strong>null_cl.so</strong></a></strong></dt>

<dd>
<p>This is the &quot;do nothing&quot; client plugin.  It receives
a multicated message and returns a null string as its
result.  It always successfully (re)opens and closes.</p>
</dd>
<dt><strong><a name="script_hw_so" class="item"><strong>script_hw.so</strong></a></strong></dt>

<dd>
<p>This server plugin runs a script specified by the <strong>Script</strong>
option in <strong>script_hw.conf</strong>.  <strong>hwmultd</strong> searches for the
script in the directory <em class="file">/etc/hwmultd/scripts/</em>.  The
script should query some hardware device or perform some
other task and return a string which is multicasted.</p>
</dd>
<dt><strong><a name="script_cl_so" class="item"><strong>script_cl.so</strong></a></strong></dt>

<dd>
<p>This client plugin runs a script specified by the <strong>Script</strong>
option in <strong>script_cl.conf</strong>.  <strong>hwmultd</strong> searches for the
script in the directory <em class="file">/etc/hwmultd/scripts/</em>.  Any
received message is passed to the script as a paramter for
processing.  Whatever string is returned by the script on
exit is logged.</p>
</dd>
<dt><strong><a name="temp_hw_so" class="item"><strong>temp_hw.so</strong></a></strong></dt>

<dd>
<p>This server plugin queries a USB to serial converter device
specified by the <strong>Device</strong> option in <strong>temp_hw.conf</strong>.  Typically
these devices show up as <em class="file">/dev/ttyUSB0</em>.  It queries the
device using the Temperature @lert (TM) protocol and multicasts
the temperature in Celsius.</p>
</dd>
<dt><strong><a name="time_hw_so" class="item"><strong>time_hw.so</strong></a></strong></dt>

<dd>
<p>This server plugin multicasts the localtime on the server in
human readable format, [%d/%b/%Y:%X %z].  See <code>date(1)</code> format
details.</p>
</dd>
</dl>
</dd>
<dt><strong><a name="etc_hwmultd_scripts" class="item"><em class="file">/etc/hwmultd/scripts/</em></a></strong></dt>

<dd>
<p>The directory where scripts used by the <strong>script_hw.so</strong> and
<strong>script_cl.so</strong> plugins are stored.  Currently, <strong>hwmultd</strong>
ships with several sample scripts.  In particular, shutdown.sh
is useful as a client script in conjunction with a server running
<strong>temp_hw.so</strong>.</p>
</dd>
</dl>
<p>
</p>
<h2><a name="main_configuration_file_options">MAIN CONFIGURATION FILE OPTIONS</a></h2>
<p>The following is a list of options recognized by the main configuration
file, <strong>/etc/hwmultd/hwmultd.conf</strong>.</p>
<dl>
<dt><strong><a name="debug" class="item"><strong>Debug</strong></a></strong></dt>

<dd>
<p>The level of logging informtion.  Four levels are recognized, numbered
0 through 3.  A Debug level of 0 is most terse, logging only <strong>CRITICAL</strong>
errors which necessarily lead to a shutdown of <strong>hwmultd</strong>.  A level of 1 
logs important <strong>ERROR</strong> which do not necessarily cause a shutdown, but
seriously hamper its function.  A level of 2 logs <strong>INFORMATION</strong> which
specifies the current state of the system.  This is the default level.
Finally, a level of 3 is most verbose and logs details which are useful
to <strong>DEBUG</strong> the system.  Logging at a given level includes all the lower
levels.</p>
</dd>
<dt><strong><a name="multicastip" class="item"><strong>MulticastIP</strong></a></strong></dt>

<dd>
<p>The multicast address.  This arbitrarily defaults to 239.252.67.151, but
any address in the Organization-Local Scope, 239.0.0.0-239.255.255.255,
will do.  See <a href="http://www.ietf.org/rfc/rfc2365.txt" class="rfc">RFC2365</a>.</p>
</dd>
<dt><strong><a name="port" class="item"><strong>Port</strong></a></strong></dt>

<dd>
<p>The multicast port.  This defaults to 8000.</p>
</dd>
<dt><strong><a name="server" class="item"><strong>Server</strong></a></strong></dt>

<dd>
<p>This is the mode in which <strong>hwmultd</strong> will operate.  A value of 0
indicates that <strong>hwmultd</strong> will only act as a client, accepting
multicasted data and acting accordingly.  A value of 1 indicates
that it will act only as a server, reading hardware information
and multicasting it.  A value of 2 means that it will act as both.
In other words, not only will <strong>hwmultd</strong> multicast its hardware
information, but it will also pass that information internally to
its client plugin and act accordning.  The default is 0.</p>
</dd>
<dt><strong><a name="user" class="item"><strong>User</strong></a></strong></dt>

<dd>
<p>The user as which <strong>hwmultd</strong> will run after it drops privileges.
The default user is hwmultd, but if it doesn't exist on the system,
then <strong>hwmultd</strong> will run as root.</p>
</dd>
<dt><strong><a name="timing" class="item"><strong>Timing</strong></a></strong></dt>

<dd>
<p>In server mode, the delay in seconds between subsequent reads from
the hardware device and multicastings.  This defaults to its minimum
possible values of 1 which may be too aggressive for some uses.</p>
</dd>
<dt><strong><a name="sourceip" class="item"><strong>SourceIP</strong></a></strong></dt>

<dd>
<p>In server mode, the source IP address for the multicast packets.
This is a useful option on systems with two or network interfaces.
If the multicastings are to only be directed down one subnet,
this option can be used to select the desired interface.  This
defaults to 0.0.0.0, which means &quot;bind to the first available
interface.&quot;</p>
</dd>
<dt><strong><a name="interface" class="item"><strong>Interface</strong></a></strong></dt>

<dd>
<p>In server mode, this is an alternative to using <strong>SourceIP</strong> to
choose the network interface.  One should set either <strong>SourceIP</strong>
or <strong>Interface</strong>, but if both are set, then <strong>SourceIP</strong> is used.
This option has no default value.  If it is missing, then the
<strong>hwmultd</strong> defers to using <strong>SourceIP</strong>.</p>
</dd>
<dt><strong><a name="hwplugin" class="item"><strong>HWPlugin</strong></a></strong></dt>

<dd>
<p>The server plugin to use.  If not set, it will default to
<strong>null_hw.so</strong>.</p>
</dd>
<dt><strong><a name="clplugin" class="item"><strong>CLPlugin</strong></a></strong></dt>

<dd>
<p>The client plugin to use.  If not set, it will default to
<strong>null_cl.so</strong>.</p>
</dd>
</dl>
<p>
</p>
<hr />
<h1><a name="bugs">BUGS</a></h1>
<p>Please report bugs at &lt;http://opensource.dyc.edu/bugzilla3&gt;.</p>
<p>Currently there is no security.  A client can easily be fooled
into acting on falsified multicasted information.  DO NOT USE
ON AN INSECURE NETWORK!</p>
<p>
</p>
<hr />
<h1><a name="author">AUTHOR</a></h1>
<p>Anthony G. Basile &lt;basile at opensource dot dyc dot edu&gt;</p>


