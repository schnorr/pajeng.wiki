PajeNG (Paje Next Generation) is a re-implementation (in C++) and
direct heir of the well-known [Paje visualization
tool](http://paje.sf.net) for the analysis of execution traces (in the
[Paje File
Format](http://paje.sourceforge.net/download/publication/lang-paje.pdf))
through trace visualization (space/time view).  The tool is released
under the [GNU General Public Licence
3](http://www.gnu.org/licenses/gpl.html).

### Getting started

* How to [[Install]] the full PajeNG package (start here)
* How to [[Install only libpaje.so]] (for developers of new tools using the [[libpaje.so API]])

### Documentation

* [[pajeng]] (space-time visualization interface)
* [[pj_dump]] (CSV-like output description)
* [[pj_validate]] (Validates input correctness and prints trace type hierarchy)
* [Paje File Format](http://paje.sourceforge.net/download/publication/lang-paje.pdf) (Complete description of the Paje file format)

### Diving in

* Developing a new tool with the [[libpaje.so API]]
* Using [[libpajeutils.so classes]] (Qt-based) in your tool
* [[Disable strict check]] when reading a trace file (faster reading time)

## External tools, tracers, et cetera

There is a [comprehensive list of available
tracers/converters](http://paje.sf.net/tracers.html) that generate
Paje trace files. The [old Paje website](http://paje.sf.net)
aggregates a bunch of information on the Paje approach, such as
publications and so on. If you have traces in
[Rastro](https://github.com/schnorr/akypuera/tree/master/librastro),
[TAU](http://www.cs.uoregon.edu/Research/tau/home.php),
[OTF2](http://score-p.org/), and
[OTF](http://www.tu-dresden.de/zih/otf/) trace file formats, keep in
mind that there is a converter [from each of these formats (using
Akypuera tools)](http://github.com/schnorr/akypuera) to Paje. If you
need to create your own Paje trace file generator, we strongly
encourage you to use [libpoti](http://github.com/schnorr/poti), since
all future evolutions of the Paje file format will be firstly
available through poti.
