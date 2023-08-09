1. How is a hardware hack different than a software hack?
    * Hardware hacks involve modifying the physical circuits of a PC
    * Software hacks target applications running in RAM
    * Firmware hacks may be considered both, or in between
1. What are the two ways for spies to alter a computer’s hardware?
    * Hardware modification of the motherboard via a special purpose chip implanted between a processor
    * Keyloggers installed in a keyboard and credentials intercepted at a later time. 
1. Explain how the hack worked.
1. How were investigators able to trace the chips back to the source?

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

