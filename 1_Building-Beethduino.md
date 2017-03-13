## BUILDING BEETHDUINO

Build Beethduino is very easy. The process can be divided in two major milestones: first, assembly a functional prototype -using a protoboard- and then, create a definitive product, with a carcase, battery connection, and so on.
Prototype -using a protoboard, with all components "on air" or a final product, with a future

### PROTOTYPE
To build a fully functional prototype of Beethduino:
- Acquire the components listed in the [list_of_components.txt](https://github.com/amcajal/beethduino/blob/master/Hardware/Beethduino_List_of_materials.txt). While they can be purchased individually, one option is to [obtain a starter pack from an official provider.](https://www.sunfounder.com/)
- Install the [IDE of Arduino](https://www.arduino.cc/en/main/software) and ensure it works (make a simple circuit and compile it).
- Build the prototype following the [schematics](https://github.com/amcajal/beethduino/tree/master/Hardware): either the graphic diagram, or the electronic one (the easier for you). [Fritzing](http://fritzing.org/home/) can be helpfull in this step.
- Load the [Beethduino code](https://github.com/amcajal/beethduino/tree/master/Software/3_Implementation) in the board.
- Check the basic functionality of Beethduino:
    - User shall be able to mute or unmute the buzzer pressing the mute button.
    - User shall be able to increase the BPM up to 300, and decrease down to 1 bpm.
    - User shall be able to modify by 1 or by 10 the bpm.
    - User shall be able to modify the mode of the bpm (increase or decrease) pressing mod button.
    - User shall be able to restart the system to its default state: 60 bpm, muted, increase mode.
    - User shall be able to check the system state in the LCD: mute state, increase/decrease state, bpm value.

If something fails, run all tests inside the [Test folder](https://github.com/amcajal/beethduino/tree/master/Software/4_Tests) to discover -and potentially- fix the problem. To fully test Beethduino, [check the wiki page dedicated to the topic](https://github.com/amcajal/beethduino/wiki/Testing-Beethduino).

![Beethduino Protoype](https://github.com/amcajal/beethduino/blob/master/Software/5_Support/beethduino_prototype.jpg)


### FINAL PRODUCT
Once the prototype is fully functional, you can:
- Create A PCB with the design (you can get it printed in several companies). [Fritzing](http://fritzing.org/home/) can help you in this step -it includes an option to automatically send the PCB to a certain company-.
- Welding the components (as with the PCB, you can get this done by several companies).
- Include a power supply or a battery supply to provide power to the metronome.
- FLash the code inside the board -or the micro-controller, if you dont want to use a whole board-.
- Add a case (In the [README](https://github.com/amcajal/beethduino/blob/master/README.md), you can see an artistic impresion of a possible case.)
