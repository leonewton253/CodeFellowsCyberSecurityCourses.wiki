# **Class 01**

Class reading of dubious article from bloomberg: https://archive.li/n3X0v

Titled: The Big Hack: How China Used a Tiny Chip to Infiltrate U.S. Companies

1. How is a hardware hack different than a software hack?
    * Hardware hacks involve modifying the physical circuits of a PC
    * Software hacks target applications running in RAM
    * Firmware hacks may be considered both, or in between
1. What are the two ways for spies to alter a computer’s hardware?
    * Hardware modification of the motherboard via a special purpose chip implanted between a processor
    * Keyloggers installed in a keyboard and credentials intercepted at a later time. 
1. Explain how the hack worked.
    * Article has dubious claims and does not go into technical detail
1. How were investigators able to trace the chips back to the source?
    * ???
1. Further reading and investigation debunks the article. Lack of clear sources and lack of clear technical understanding, along with China byass further discredits it.

https://www.datacenterdynamics.com/en/news/years-later-bloomberg-doubles-down-disputed-supermicro-supply-chain-hack-story/

> "Bloomberg’s story, as they have characterized it to us, is a mishmash of disparate and inaccurate allegations that date back many years," Supermicro said in a statement following the latest article.

"It draws farfetched conclusions that once again don’t withstand scrutiny. Despite Bloomberg’s allegations about supposed cyber or national security investigations that date back 10 years, Supermicro has never been contacted by the US government, or by any of our partners or customers, about these alleged investigations. Bloomberg has produced no conclusions from these alleged investigations. Nor could Bloomberg confirm to us if any alleged investigation was even ongoing. To the contrary, several of the US government agencies Bloomberg claims had initiated investigations continue to use our products and have done so for years."
>


> There are two ways for spies to alter the guts of computer equipment. One, known as interdiction, consists of manipulating devices as 
 they’re in transit from manufacturer to customer. This approach is favored by U.S. spy agencies, according to documents leaked by former ? 
 National Security Agency contractor Edward Snowden. The other method involves seeding changes from the very beginning.
> One country in particular has an advantage executing this kind of attack: China, which by some estimates makes 75 percent of the world’s 
 mobile phones and 90 percent of its PCs. 


Edward Snowden's Book, "Permanent Record" details several intelligence hacks performed by NSA contractors, similar to those in the case study. I read this book back in 2020 and its very eye opening. I lost my notes on it but I will definitely re-read it. Anyone, including the NSA, could have bugged the motherboards. Or even an individual that planned on selling third party intelligence to retired intelligence community members.

> "were connected to the baseboard management controller, a kind of superchip that administrators use to remotely log in to problematic 
>  servers, giving them access to the most sensitive code even on machines that have crashed or are turned off."
>

This is similar to intel management engine (IME). It may be the samething, the authors are just leaving out Intel's name not to damage its reputation. It works by getting artbituray code access to IME, which is a coprocessor that can run even when the main CPU is off and whatever operating system is fully shutdown and inactive. 


https://www.blackhat.com/docs/eu-17/materials/eu-17-Goryachy-How-To-Hack-A-Turned-Off-Computer-Or-Running-Unsigned-Code-In-Intel-Management-Engine.pdf



Further research:
#People’s Liberation Army.

[IMS14] Igor Skochinsky, Intel ME Secrets. Hidden code in your chipset and how to discover what exactly
it does. Hex-Rays. RECON 2014.

[STW17] Dmitry Sklyarov, ME: The Way of the Static Analysis. Troopers 2017.

[FFS17] Dmitry Sklyarov, Intel ME: flash file system explained, Black Hat Europe, 2017.

[IRR09] Alexander Tereshkin, Rafal Wojtczuk, Introducing Ring-3 Rootkits. Black Hat USA, 2009
Las Vegas, NV.

[SMT10] Vassilios Ververis, Security Evaluation of Intel’s Active Management Technology, Sweden 2010
TRITA-ICT-EX-2010:37.

[PSTR14] Xiaoyu Ruan, Platform Embedded Security Technology Revealed: Safeguarding the Future of
Computing with Intel Embedded Security and Management Engine, 2014, Apress, ISBN 978-1-
4302-6572-6.

[ASM17] Dmitriy Evdokimov, Alexander Ermolov, Maksim Malyutin, Intel AMT Stealth Breakthrough, Black
Hat USA, 2017 Las Vegas, NV.

[DMU17] Mark Ermolov, Maxim Goryachy, Disabling Intel ME 11 via undocumented mode,
https://www.ptsecurity.com/upload/corporate/ww-en/analytics/Intel-ME-disable-eng.pdf, 2017

#  **Class 02**

1. Which is better in a CPU, more cores or higher speed? Under which circumstances is that true? How many CPU cores does a computer need?
    * Depends on the intended applications. If your running a gaming PC, where one application at a time is required to have the most power, then single thread performance is key to maximum framerates. But generally modern games recommend at least 4 cores now.
1. What details are you looking for when finding a motherboard which fits your processor?
    * The socket and chipset.
1. What are the tradeoffs you’d evaluate while selecting a storage device?
    * More speed or more storage. HDDs offer the most bang for the buck, while NVmes are the most expensive and offer insane speeds in the GBits per second! 2.5 inch SSDs are in the middle price wise.
1. Think about others with a background similar to yours. How would you explain to them the key parts of a computer, in a way they’d best connect with? 
    * As a gamer I would start the conversation with the GPU. Do you have the latest Nvidia RTX or a budget AMD card? As for talking about the abstract workings of a PC, I would keep it simple. I use geekbench to compare chips performance and would only talk about the brand and type of cpu. I personally only use Apple silicon devices at the moment (AARCH 64) for their performance per watt power. No other personal computers (laptops) have the measured scores apple silcon chips do at the moment. Microsoft is making headways in ARM chips but their security record with their OS and fragmentation, prevent me from buying them for the foreseeable future. 

# Class 03 

1. What is the BIOS?
    * Basic Input Output System. A chip that runs simple tests to make sure the CPU, Memory and a working boot partition are found. In newer systems its called UEFI, and has security features tied to it.
1. Use analogies from your previous background to explain what happens during the booting process?
    * Like for my last in person W2 job, I had a list of subjobs to do before I performed my main job. I did the subjobs in an exact order everyday. I started by taking out the garbage built up in the backroom. Then mop the floor. Then clean the parking lot. Then changed the oil in the deep friers. I had to do all the subjobs before I could change the oil.
1. What is the “Power On Self Test”?
    * This is the phase where the BIOS and CMOS ram (memory for bios chip) are checked. After this check , a test is done to make sure the CPU and memory are installed and powering on.
1. What is the CMOS?
    * Complementary metal–oxide–semiconductor. A special low power circuit used to store setting and logic required in the POST phase of PCs.
1. What is the CMOS battery?
    * Keeps the CMOS powered, so BIOS settings can persist once the PC is shutdown or rebooted.

Sources and Further Reading:

> Today's [UEFI](https://en.wikipedia.org/wiki/UEFI) motherboards use [NVRAM](https://en.wikipedia.org/wiki/NVRAM) to store configuration data (NVRAM is a part of the UEFI flash ROM), but by many [OEMs](https://en.wikipedia.org/wiki/OEM)' design, the UEFI settings are still lost if the CMOS battery fails.
>
Interesting that UEFI still relies on old sub systems tied to BIOS.

> CMOS logic dissipates less power than NMOS logic circuits because CMOS dissipates power only when switching ("dynamic power"). On a typical [ASIC](https://en.wikipedia.org/wiki/Application-specific_integrated_circuit) in a modern [90 nanometer](https://en.wikipedia.org/wiki/90_nanometer) process, switching the output might take 120 picoseconds, and happens once every ten nanoseconds. NMOS logic dissipates power whenever the transistor is on, because there is a current path from Vdd to Vss through the load resistor and the n-type network.

Static CMOS gates are very power efficient because they dissipate nearly zero power when idle. Earlier, the power consumption of CMOS devices was not the major concern while designing chips. Factors like speed and area dominated the design parameters. As the CMOS technology moved below sub-micron levels the power consumption per unit area of the chip has risen tremendously.

>

https://en.wikipedia.org/wiki/Nonvolatile_BIOS_memory
https://www.geeksforgeeks.org/what-happens-when-we-turn-on-computer/
https://en.wikipedia.org/wiki/CMOS

# Class 04

1. What is Ubuntu?
    * Ubuntu is an Operating system composed of the Linux kernel and other GNU open-source components and software.
1. Why would you choose to install the LTS version over regular Ubuntu releases?
    * The LTS version is the "Longterm Support" version. I would choose this version for mission critical applications, such as servers or commercial applications, i.e., in schools or businesses.
1. What is the Ubuntu GNOME Shell?
    * Ubuntu GNOME Shell is the GUI used on desktop Ubuntu installs. It is a slightly tweaked version of GNOME shell. It looks similar to OSX and "borrows" OSX's expose view.
1. How do I install software from the command line?
    * Sudo apt install

# Class 05

1. Explain the terms “shell”, “terminal”, “cli”, and “command prompt”. Why are these still used today, when we have graphical interfaces?
    * Shells: 
      > Simply put, the shell is a program that takes commands from the keyboard and gives them to the operating system to perform.
 
    * Terminal: GUI application used to access a shell
    * CLI: The syntax of programs run using a shell
    * Command Prompt: Windows version of a terminal
1. What are the commands to change directories, list the file’s contents and rename/move files?
    * CD (change directory), ls(list files), mv(move and/or rename)
1. What are relative and absolute paths? What is special about starting with a ~ (tilde) or a ‘/’ character in the path?
    "* ~/" starts in the users home directory. "~" is a shortcut in a way for /home/username
1. Explain what Linux is, using anything except English.
    * Linux es un núcleo, creado y mantenido por Linus Torvalds. Se utiliza en miles de millones de dispositivos en todo el mundo.

Sources:
https://linuxcommand.org/lc3_lts0010.php

# Class 06

Fascinating history: What one home router can do - [The WRT54GL](https://arstechnica.com/information-technology/2016/07/the-wrt54gl-a-54mbps-router-from-2005-still-makes-millions-for-linksys/)

1. What makes the Linksys WRT54GL famous?
    * Its the rock start router that got people in WiFi at home and built up Linksys's brand name.
1. Given it’s age, why do people continue to buy the Linksys WRT54GL?
    * Its initial hype, reliability and continued support. Also, you can run custom firmware on it.
1. What does the “WRT54GL” stand for in the name?
    * "L" is for "Linux." WRT stands for “Wireless RouTer," while 54 indicates the speed in Mbps and G is for 802.11g.
1. What did Linksys sell before routers?
    * Wired router.
1. When did Linksys preview their first consumer router?
    * At COMDEX in 1999.
1. Who suggested to name it a “router”?
    * Bill Gates in 1999
1. What happened when Cisco replaced the Linux-based firmware with the VxWorks platform?
1. Why doesn’t the WRT54GL model need to be modified to abide by the new FCC rules?
    * Its only 2.5 Ghz not 5 GHz
1. Does the WRT54GL model still get updates from Linksys?
   * Yes

# Class 07

[SSH Protocol](https://www.ssh.com/ssh/protocol/)
1. What is the Secure Shell (SSH) Protocol?
    * A secure way to login to another computer, usually through a shell.
1. What are the typical uses of the SSH protocol?
    * Installing software/Updates
    * Editing files
    * sending files
1. How does the SSH protocol work?
![SSH_Protocol](https://www.ssh.com/hs-fs/hubfs/SSH_Client_Server.png?width=1112&name=SSH_Client_Server.png)

1. How is the data kept safe when transmitted between the SSH client and server?
    * Public-Private key based encryption such as RSA 2048.
What is SFTP?
    * Secure File transfer protocol. Sending files via SSH.

[What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)
1. What is Windows Remote Desktop Connection?
    * A GUI program built-in to Windows that allows you to connect to a PC running an RDP server.
1. What is RDP?
    * Remote Desktop Protocol. A protocol used to transmit audio, video and inputs over a network connection. 
1. What is the RDP port number?
    * Port 3389

# Class 08

[What is an ISO file?](https://www.lifewire.com/iso-file-2625923): Only read sections 1.1 - 1.4 inclusively.
[ISO 9660](https://en.wikipedia.org/wiki/ISO_9660)

1. What is an ISO File?
    * A filesystem maintained by the International Organization for Standardization. An .iso file is mountable as a volume. 
1. How do you write an ISO file to a CD, DVD, or removable media (like a thumb drive)?
    * dd if=~/someiso.iso of=/dev/sda2 
1. How do you create an ISO file?
    * dd if=/dev/cdrom of=copyofcd.iso
1. How do you mount an ISO file?
    * mount ~/some.iso

# Class 09

1. What is the Command Prompt?
   * A program used to interact with an operating system's shell.
1. How do I access the Command Prompt?
   * You can open the start menu and search for "command prompt" or type in "cmd" in the run app.
1. What are some of the most commonly used commands?
   * CD: change directory
   * DIR: Lists directories in current directory 
   * DEL: deletes a file
1. What is Windows Power Shell?
   * A newer windows shell with scripting capabilities
1. What is Windows Terminal?
   * A newer application meant to replace the old command prompt app used in Windows to access it's shell