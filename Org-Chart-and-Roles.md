## Org Chart
![Org Chart](https://docs.google.com/drawings/d/1HHxwHyFF8uO8gaGS1XkSjR3Vj1dh7diPJ4PYdrlgc2E/edit?usp=sharing)

## Roles
**Stephanie** - _Project Manager_
* Description: Responsible for team member communication and logistics, writing/submitting of weekly reports, and floating assistance with team members that need additional help
* Deliverables: Turn in weekly reports
* Lines of communication: Architect, CPU, MMU, PPU, SDL

**Jared** - _Architect_
* Description: Make high-level design decisions to facilitate the work between the various sub-systems. Be a resource to team members by understanding the various sub-systems, both to help teammates solve problems and to properly review PRs.
* Deliverables: The public interface between sub-systems. Code reviews whenever there isn't another team member to do it.
* Lines of communication: PM (hours + key task reports), all sub-systems (design and additional help as necessary)

**Chris** - _Chief Processing Umpire (CPU)_
* Description: Responsible for understanding and implementing the processor architecture and mechanics, along with parsing and executing assembly
* Deliverables: CPU emulation software that will correctly read in instructions from a ROM and write to the appropriate registers.
* Lines of communication: Project Manager, Architect, MMU, PPU.

**Gage** - _Chief Processor Understander (CPU)_
* Description: Responsible for understanding and implementing the processor architecture and mechanics, along with parsing and executing assembly
* Deliverables: CPU emulation software that will correctly read in instructions from a ROM and write to the appropriate registers.
* Lines of communication: Project Manager, Architect, MMU, PPU.

**Carter** - _Memory Sultan_
* Description: Responsible for Memory Management Unit (MMU), i.e. memory management between RAM, visuals, etc.
* Deliverables: A memory management software that other parts of the system can rely on for memory storage and access.
* Lines of communication: Project Manager, Architect, CPU, PPU, SDL

**Ian** - _Primary Pixel Understander (PPU)_
* Description: Responsible for emulating the picture processing unit, ensuring it integrates well with the MMU, CPU, and graphics rendering. 
* Deliverables: An emulated PPU software which can read from video memory, process pixel data, and send its output to be rendered.
* Lines of communication: Project Manager, Architect, MMU, CPU, SDL

**James** - _Startup and Display Leader (SDL)_
* Description: Responsible for providing a user interface to the emulated GB core - including filesystem access, window management, graphics rendering, and event loop.
* Deliverables: Interactive application window, loading/saving ROMs and save files.
* Lines of communication: Architect, MMU