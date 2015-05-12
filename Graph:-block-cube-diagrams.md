# RTL

## Available tools

### Meant for HDL

 + [VisualHDL](http://visualhdl.sysprogs.org/) uses [THDL++](http://visualhdl.sysprogs.org/thdlpp/) | SVN LGPL
 + [ngDesign](https://www.synflow.com/download) uses [Cx](http://cx-lang.org/) | [GitHub](https://github.com/synflow/ngDesign) EPL & BSD
 + [Signs](http://signs.sourceforge.net/) uses VHDL | BSD
 + [Sigasi Premium Doc](http://www.sigasi.com/sigasi-premium-doc) uses VHDL | Closed
 + [Simplifide](https://marketplace.eclipse.org/content/simplifide) | EPL
 + [RTLvision](http://www.concept.de/RTLvision.html) uses VHDL, Verilog and SystemVerilog | Closed
 + [HDL Designer](http://s3.mentor.com/public_documents/datasheet/products/fpga/hdl_design/hdl_designer_series/hds_datasheet.pdf) uses VHDL, Verilog and SystemVerilog | Closed
 + [Active-HDL Block Diagram Editor](https://www.aldec.com/en/support/resources/multimedia/presentations/1487) | Closed
 + [Vivado IP Integrator](http://www.xilinx.com/training/vivado/creating-ip-subsystems-with-vivado-ip-integrator.htm) | Closed
 + [ISE Schematic Design](http://www.xilinx.com/itp/xilinx10/isehelp/ise_c_schematic_overview.htm) | Closed
 + [Simulink](http://mathworks.com/products/simulink/) and [System Generator](http://mathworks.com/solutions/fpga-design/simulink-with-xilinx-system-generator-for-dsp.html)| Closed
 + [Labview](http://www.ni.com/fpga/) | Closed
 + [DVT Eclipse IDE](http://www.dvteclipse.com/) | Closed
 + [VHDLVisualizer](http://www2.fiit.stuba.sk/~macko/VHDLVisualizer/) | Academia

### Not meant for HDL

 + [Fritzing](http://fritzing.org/) uses C | [GitHub](https://github.com/fritzing) GPL & CC-by-sa
 + [Diagramming software list at Wikipedia](http://en.wikipedia.org/wiki/Diagramming_software)
  + [Dia Diagram Editor](http://dia-installer.de/) | GPL
  + [yFiles](http://www.yworks.com/en/products_yfiles_practicalinfo_gallery.html) | [Closed](http://www.yworks.com/en/products_yfiles_commercialinfo_prices.html)
 + [Pencil](http://pencil.evolus.vn/) uses JavaScript, XUL and SVG | GPL
 + [draw.io](https://www.draw.io) uses JavaScript | [Closed](https://jgraph.github.io/mxgraph/)
 + Discrete digital part circuit simulators available online:
  + [logic-lab](http://www.neuroproductions.be/logic-lab/) uses Flash
  + [PartSim](http://www.partsim.com/)
  + [CircuitLab](https://www.circuitlab.com/)
  + [DoCircuits](http://www.docircuits.com)
  + [DC/AC Virtual Lab](https://www.dcaclab.com/)

***

## Desired features

<p align="center">
<a href="https://raw.githubusercontent.com/FreeJaus/elide/master/block/img/elide_blocksketch.png"><img src="https://raw.githubusercontent.com/FreeJaus/elide/master/block/img/elide_blocksketch.png" width="400"/></a>
</p>

 + Orthogonal layout (optional).
 + Visual settings configuration templates (optional): main colors, rounded edges, splines, label fonts (size, decoration, etc.)...
 + Built-in parts:
  + Libraries as in [HDL Designer](https://www.youtube.com/watch?v=H9ktcisPaDo).
  + AND, OR, NOT, XOR, NAND, NOR, XNOR
  + FF: rising, falling, (not) en, (not) rst,  (not) D, (not) Q
  + Incrementer/decrementer
  + Mux
  + Constant (implicit/explicit)
  + Comparators: eq, geq, neq
  + Resize, shift left, shift right
  + Adder, multiplier... Full specification of how the arithmetic operations are performed: casting of word-lengths, truncation/rounding mode, etc. A good reference is the [Fixed-Point Designer](http://es.mathworks.com/products/fixed-point-designer/) in MATLAB, or the [FPHDL](http://www.eda.org/fphdl/) library.
  + Bit-level split (range) and merge (concatenate)
  + RAM/ROM
  + Glue, a virtual module to represent the complex descriptions which are not directly parsed.
 + Declaration and graphication of entities/blocks even without declared architecture.
 + Highlighting of the code when a signal or block is selected, if the source has been previously opened.
 + Bus signal type, which groups a set of actually defined ports.
 + Collapse and expande nodes, buses and modules as in VisualHDL and [RTLvision](http://www.concept.de/flash/RTL_basic.swf).
 + Make/modify connections between modules/components graphically with (optional) valid connection checking as in [Vivado IP Integrator](http://www.xilinx.com/training/vivado/creating-ip-subsystems-with-vivado-ip-integrator.htm).
 + Move boxes and wires graphically (multipoint paths).
 + Select the location of pins as in [Active-HDL Block Diagram Editor](https://www.aldec.com/en/support/resources/multimedia/presentations/1487).
 + Automatic arrangement as in [Vivado IP Integrator](http://www.xilinx.com/training/vivado/creating-ip-subsystems-with-vivado-ip-integrator.htm).
 + Create a level of hierarchy (module/component/entity) with a selected group of blocks as in [Vivado IP Integrator](http://www.xilinx.com/training/vivado/creating-ip-subsystems-with-vivado-ip-integrator.htm).
 + Multiple libreries for enhanced reusability.
 + Adding notes and explanatory graphical elements (as a different tool subset, to aid in the documentation). 
 + Compact/verbose realizations (conversion from graph to HDL).
 + Configurable mouse controls and shortcuts.
 + Scaling of modules, selective zoom. Besides the general zoom, increase the size of the selected component.
 + Export to PNG, PDF, SVG...
 + Shortcut to clean unconnected wires.
 + Animate simulations (smart blocks) as in [logic-lab](http://www.neuroproductions.be/logic-lab/).
 + Option and shortkey to disable the automatic tracking code/graph/hierarchy, to improve performance.
 + Multiple windows of the graph, with different zoom and positions as in [RTLvision](http://www.concept.de/flash/RTL_basic.swf).
 + 3D view.
 + Highlight a path, given a wire in it as in [RTLvision](http://www.concept.de/flash/RTL_basic.swf).
 + Configurable grid (optional).

***

 + [Sigasi Premium Doc: Generate Block Diagrams](http://www.sigasi.com/sigasi-premium-doc) shows in a video:
  + Diagrams get updated as you write (structural level, not the architectures).
  + If a module or wire is selected, the corresponding code is highlighted.
  + No further integration between the diagram view and the code.