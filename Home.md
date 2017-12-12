OUTDATED SEE 1138-4EB/elide

# Welcome to the **elide** wiki!

This is a shared knowledge-base to put together references about modern, feature-rich and free development tools for embedded logic design. The main aim is to provide a standard open-source framework so that a user can set up a collection of modules, and further configure them to eventually be really productive (either working or learning how to design better). Certainly, _embedded design_ is a very wide target, so let us specify: we are students willing to learn about software and reconfigurable logic engineering, focusing on the adoption of good design practices and getting a big picture of the EDA industry. Taking low-cost and preferredly free or [open source platforms](http://freedomdefined.org/OSHW) as a base, we want to integrate tools to work with embedded processors, microcontrollers and reconfigurable devices. Since we agree with both Nicolas Bize when he claims that "_tools are only as sharp as you decide them to be_” [[0](http://www.nicolasbize.com/blog/the-best-ide-in-the-world/)], and with Reiner Hartenstein on the need of a "paradigm switch" [[1](http://scholar.google.com/citations?view_op=view_citation&hl=en&user=S1NtbkYAAAAJ&sortby=pubdate&citation_for_view=S1NtbkYAAAAJ:tOudhMTPpwUC)] [[2](http://scholar.google.com/citations?view_op=view_citation&hl=en&user=S1NtbkYAAAAJ&sortby=pubdate&citation_for_view=S1NtbkYAAAAJ:kh2fBNsKQNwC)] [[3](http://www.fpl.uni-kl.de/staff/hartenstein/lot/Invent_something.htm)] we try to provide a framework which is modular enough so that the user can use both familiar workflows and state-of-the-art solutions that better map to the target device.

Some of our targets are Arduino/megaAVR [[4](http://www.arduino.cc/)] [[5](http://www.atmel.com/products/microcontrollers/avr/megaavr.aspx)], PIC [[6](http://www.microchip.com/pagehandler/en-us/products/picmicrocontrollers)], Beaglebone [[7](http://beagleboard.org/)], Raspberry Pi [[8](https://www.raspberrypi.org/)], CHIP [[9](https://www.kickstarter.com/projects/1598272670/chip-the-worlds-first-9-computer)], Mojo/LogiFPGA/Spartan6 [[10](https://www.kickstarter.com/projects/1106670630/mojo-digital-design-for-the-hobbyist/description)] [[11](https://www.kickstarter.com/projects/1575992013/logi-fpga-development-board-for-raspberry-pi-beagl/description)] [[12](http://www.xilinx.com/products/silicon-devices/fpga/spartan-6.html)] [[13](https://hackaday.io/project/38-arduino-compatible-fpga-shield)] [[14](http://www.freerangefactory.org/site/pmwiki.php/Main/Hardware)] and Zynq [[15](http://www.fpgadeveloper.com/2014/03/comparison-of-zynq-boards.html)] [[16](http://www.xilinx.com/products/silicon-devices/soc/zynq-7000.html)]. Consequently, some of the languages in the scope are [Arduino](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#arduino), [C/C++](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#cc), [ASM](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#asm), [Python](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#python), [Ruby](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#ruby), [Java](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#java) and [VHDL](https://github.com/FreeJaus/elide/wiki/Learn-how-to-code:-languages#vhdl). However, the mainstream workflows for all of the aforementioned resources are quite different, and multiple alternatives exist for all of them. The main objective is to try multiple freely available tools and summarize the most important features that we'd like the framework to cover. On top of that, if the available features/tools are free/libre [[17](http://en.wikipedia.org/wiki/Gratis_versus_libre)], the resources to help installing/configuring are given. Otherwise, references to commercial tools which provide them are linked.

***

# Base

## [[Integrated Development Environment (IDE)|Integrated-Development-Environment-(IDE)]]

<p align="center">
<a href="https://eclipse.org/"><img src="http://www.eclipse.org/downloads/packages/sites/all/themes/solstice/_themes/solstice_packages/logo.png" width="350"/></a>
</p>

## [[Source Code Management (SCM)|Source-Code-Management-(SCM)]]

<p align="center">
<a href="http://git-scm.com/"><img src="http://git-scm.com/images/logo@2x.png" width="275"/></a>
</p>

## [[Continuous Integration (CI)|Continuous-Integration-(CI)]]

<p align="center">
<a href="https://jenkins-ci.org/"><img src="https://jenkins-ci.org/sites/default/files/jenkins_logo.png" width="350"/></a>
</p>

***

# References

 + [[0] http://www.nicolasbize.com/blog/the-best-ide-in-the-world/](http://www.nicolasbize.com/blog/the-best-ide-in-the-world/)
 + [[1] http://scholar.google.com/citations?view_op=view_citation&hl=en&user=S1NtbkYAAAAJ&sortby=pubdate&citation_for_view=S1NtbkYAAAAJ:tOudhMTPpwUC](http://scholar.google.com/citations?view_op=view_citation&hl=en&user=S1NtbkYAAAAJ&sortby=pubdate&citation_for_view=S1NtbkYAAAAJ:tOudhMTPpwUC)
 + [[2] http://scholar.google.com/citations?view_op=view_citation&hl=en&user=S1NtbkYAAAAJ&sortby=pubdate&citation_for_view=S1NtbkYAAAAJ:kh2fBNsKQNwC](http://scholar.google.com/citations?view_op=view_citation&hl=en&user=S1NtbkYAAAAJ&sortby=pubdate&citation_for_view=S1NtbkYAAAAJ:kh2fBNsKQNwC)
 + [[3] http://www.fpl.uni-kl.de/staff/hartenstein/lot/Invent_something.htm](http://www.fpl.uni-kl.de/staff/hartenstein/lot/Invent_something.htm)
 + [[4] http://www.arduino.cc/](http://www.arduino.cc/)
 + [[5] http://www.atmel.com/products/microcontrollers/avr/megaavr.aspx](http://www.atmel.com/products/microcontrollers/avr/megaavr.aspx)
 + [[6] http://www.microchip.com/pagehandler/en-us/products/picmicrocontrollers](http://www.microchip.com/pagehandler/en-us/products/picmicrocontrollers)
 + [[7] http://beagleboard.org/](http://beagleboard.org/)
 + [[8] https://www.raspberrypi.org/](https://www.raspberrypi.org/)
 + [[9] https://www.kickstarter.com/projects/1598272670/chip-the-worlds-first-9-computer](https://www.kickstarter.com/projects/1598272670/chip-the-worlds-first-9-computer)
 + [[10] https://www.kickstarter.com/projects/1106670630/mojo-digital-design-for-the-hobbyist/description](https://www.kickstarter.com/projects/1106670630/mojo-digital-design-for-the-hobbyist/description)
 + [[11] https://www.kickstarter.com/projects/1575992013/logi-fpga-development-board-for-raspberry-pi-beagl/description](https://www.kickstarter.com/projects/1575992013/logi-fpga-development-board-for-raspberry-pi-beagl/description)
 + [[12] http://www.xilinx.com/products/silicon-devices/fpga/spartan-6.html](http://www.xilinx.com/products/silicon-devices/fpga/spartan-6.html)
 + [[13] https://hackaday.io/project/38-arduino-compatible-fpga-shield](https://hackaday.io/project/38-arduino-compatible-fpga-shield)
 + [[14] http://www.freerangefactory.org/site/pmwiki.php/Main/Hardware](http://www.freerangefactory.org/site/pmwiki.php/Main/Hardware)
 + [[15] http://www.fpgadeveloper.com/2014/03/comparison-of-zynq-boards.html](http://www.fpgadeveloper.com/2014/03/comparison-of-zynq-boards.html)
 + [[16] http://www.xilinx.com/products/silicon-devices/soc/zynq-7000.html](http://www.xilinx.com/products/silicon-devices/soc/zynq-7000.html)
 + [[17] http://en.wikipedia.org/wiki/Gratis_versus_libre](http://en.wikipedia.org/wiki/Gratis_versus_libre)