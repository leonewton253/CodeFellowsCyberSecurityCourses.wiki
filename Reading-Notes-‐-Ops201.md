# **Class 01**

1. What is the purpose of the Windows System Restore tool?
    * To create restore points and rollback system changes using restore points.
1. How long does it usually take to use the System Restore tool in Windows?
    * 10 mins to 30 mins.
1. How do you start a System Restore from the command prompt?
    * Use rstrui.exe utility by typing "rstrui.exe" in command prompt.
1. What options are available if System Restore did not fix the problem?
    * You can do a fresh install of windows with a bootable USB drive.

https://www.lifewire.com/how-to-use-system-restore-in-windows-2626131
https://www.lifewire.com/how-to-start-system-restore-from-the-command-prompt-2624522

# **Class 02**

1. What is the primary function of a shell in a computer’s operating system?
    * To allow the user to interact with computer via text 
1. How does Bash locate and execute commands on a Linux or Unix system?
    * By looking in a default directory such as /bin or /usr/bin
1. How can you determine if your system is running a Bash shell?
    * "echo $0"
1. What makes Bash scripting powerful and why is it considered scriptable?
    * Scripting allows automation.
1. Bash scripting allows for customization, automation, and efficiency. Discuss methods or practices from your previous work experience or cultural background that aim to achieve similar goals in daily tasks.
    * From previous experience as a janitor. Systematic Approach: Just like in data processing where tasks are approached systematically,   cleaning and maintenance routines should be systematized. This could mean having a specific schedule for different types of cleaning, such as daily sweeping, weekly deep cleaning, or monthly maintenance checks.Checklists and Standard Operating Procedures (SOPs): In my world, following algorithms and procedures ensures accuracy and consistency. Similarly, using checklists and SOPs for routine tasks can ensure no step is missed and standards are consistently met. Use of Technology for Efficiency: Leveraging technology, such as automated cleaning equipment or digital tools for tracking inventory of cleaning supplies, can save time and reduce manual labor, much like how automation is used in computing to streamline processes.

https://opensource.com/resources/what-bash

# **Class 03**


1.  What role does the help desk professional play within an organization, particularly in relation to customers?
    * The help-desk is seen as the face of an IT company to customers.
1.  The article differentiates between hard and soft skills. In your culture or community, are there specific skills that are highly valued?   How do they compare to the skills mentioned in the article?
    * Compassion and Empathy are very valuable soft skills in my community.
1.  Why have security skills become more important in recent years for help desk technicians?
    * The frequency and sophistication of cyberattacks, such as phishing, ransomware, and data breaches, have escalated. Help desk technicians often serve as the first line of defense in identifying and responding to these threats. They need to recognize potential security incidents and take appropriate actions to prevent or mitigate damage.
1.  How do writing skills and critical thinking skills play a vital role in the work of help desk technicians?
    * Writing skills are critical in keeping detailed and readable accounts of customer issues. Also, since communication is vital in help-desks, having a clear understanding of English is important to understanding the customers problem and helping the customer work through a problem. Critical thinking skill help speed up the solution process and instill a sense of confidence in the customer and thus the image of the organization. 

https://www.pearsonitcertification.com/articles/article.aspx?p=2260779&seqNum=5

# **Class 04**

1.  What should you do if multiple issues are happening simultaneously during troubleshooting?
    * When multiple issues occur simultaneously during troubleshooting, it is recommended to break them up into individual problems and troubleshoot each one separately.
1.  What should be done once a successful solution has been identified during the troubleshooting process?
    * Once a successful solution is identified, it should be implemented carefully, considering the impact on production systems and preparing contingency plans.
1.  What are the benefits of documenting the entire troubleshooting process in a knowledge base?
    * Documenting the entire troubleshooting process in a knowledge base is beneficial as it helps in resolving similar issues in the future, aids in training, and improves organizational knowledge sharing.
1.  Think about a technological device particularly popular in your culture or community. Imagine a scenario where issues arise: how would you apply CompTIA A+ troubleshooting methodology to help, while considering the end-user’s cultural background?
    * I would make sure to ask if something I said or do was offensive.

# **Class 05**


1. How can you list the files in the current directory using the command prompt?
    * dir
1. How might the “sfc” command and the “gpupdate” command help in troubleshooting on Windows?
    * Sfc will scan through all of those important files, locate any that may be damaged, and repair any of those damaged files. There may be times when the system administrator would like to force a particular set of updates on a computer, perhaps in the middle of the day after someone has already logged in. To be able to do that, they can use the gpupdate command, which will force a group policy update to a computer.
1. What advantages does the “robocopy” command offer over the “xcopy” command, and why is it useful for file transfers in certain situations?
    * Robocopy can resume copying after network disruptions, making it reliable for transferring large files over unstable networks. It can copy files in parallel using multiple threads, speeding up the transfer process.
1. Think about any real-life scenarios from your cultural context where the use of command line tools could be beneficial. Describe one such scenario and explain how a specific command line tool would help address the situation.
    * In a rural area where internet access is limited, farmers could use command line tools for efficient data management. For instance, a farmer maintaining records of crop yields, weather patterns, and market prices might use the "grep" command to quickly search through large text files.

https://www.professormesser.com/professor-messer-archives/220-1002/microsoft-command-line-tools/

# **Class 06**

1.  What are the five main sections included in the Windows Defender Security Center, and what functionalities do they offer?
    *    Virus & threat protection: Functionality: This section provides settings and reports on the status of your antivirus protection. It includes the scanning options for Windows Defender Antivirus or any third-party antivirus software you have installed. Users can run different types of scans, view the results of a scan, and get updates on the latest protection from viruses, malware, and other threats. Account protection: Functionality: Account protection focuses on user account security. It provides recommendations and settings for improving the security of your account details and sign-in options. This may include managing dynamic lock features, setting up Windows Hello for faster and more secure sign-ins, and monitoring account privileges and user access. Firewall & network protection: App & browser control: Functionality: This section deals with the settings for Windows Defender SmartScreen, which helps protect your device from potentially dangerous apps, files, websites, and downloads. It offers control over reputation-based protection settings, helping to check apps and files, block potentially unwanted apps, and manage Edge browser protections. Device security: Functionality: Device security provides status reporting and settings for hardware-based security features. This might include core isolation details, secure boot, and other security features that help protect the core parts of your device from attacks. This section is particularly focused on offering options that utilize hardware capabilities to enhance security.
1.  What information does the “Device performance & health” section provide, and how can you access it?
    *The "Device performance & health" section typically provides information about the overall health and performance of your computer or device. This feature is commonly found in Windows operating systems, and it can help you identify and address issues that may affect your device's performance. You can access it in settings.
1.  How does the Windows Defender Security Center notify you of issues that require your attention?
    * In the Defender Security Center and via notifications.
1.  What features are managed under the “Firewall & network protection” section in the Windows Defender Security Center?
    * Firewall status, private network, firewall history, firewall notifications settings.
1.  How does the concept of “security” in Windows Defender Security Center relate to your own experiences in keeping your personal belongings safe? Share some strategies you use to protect your belongings and how they might parallel the security measures used in the digital world.
    * Windows allows you to limit access to certain folders and files. In the real world this is analogous to hiding items in non visible area like box or safe.

https://www.thewindowsclub.com/windows-defender-security-center

# **Class 07**

1.  What is the difference between Bash and PowerShell?
    * Bash is open-source software and used under Linux. PowerShell is proprietary and used as a shell under Windows. Each has completly different syntax but commands and functionality do overlap.
1.  In what scenarios or environments can you use PowerShell? Name some major platforms where PowerShell is supported.
    * Windows 10, Windows XP, Windows Server.
1.  List at least three reasons why learning PowerShell could be beneficial for your career and environment.
    * PowerShell can increase productivity. It can help you land jobs where it is needed.
1.  How can PowerShell’s automation capabilities improve efficiency and reduce manual errors?
    * PowerShell allows administrators to write scripts to automate routine and repetitive tasks. This means complex sequences of commands can be executed with a single script run. Automating these tasks reduces the time and effort required to perform them and eliminates the possibility of human error in executing each step correctly.
1.  Think about a situation where you might use PowerShell in your everyday life or job. How could PowerShell help you accomplish a specific task or solve a problem?
    * You could write a PowerShell script that connects to each computer on the network, checks for pending updates, and applies them if necessary. This script could be run on a regular schedule, ensuring that all machines are always up-to-date without requiring manual intervention.


