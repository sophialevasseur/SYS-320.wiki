## Course Topics Summary
* How to integrate scripting into operating system management.
* How to automate systems administration functions and connectivity testing.
* PowerShell and Linux shell scripting will be explored to manage and monitor operating system processes and functions.

# Lecture Part-1: Review of Operating Systems and Intro to Bash and PowerShell

<img width="838" height="414" alt="{A9A40C7E-C6F5-4C90-A879-1187150E55D4}" src="https://github.com/user-attachments/assets/f567e344-1012-4ec9-b2c8-fd1a6ff7801e" />

***

### Student Notes: What is an OS
* A program that manages other programs
* First thing that runs on startup
* "Subconscious" mind of a computer.


## Linux
* Linux is a generic term that refers to different open-source operating systems that are based on the Linux kernel.
* The Linux kernel was originally created by Linus Torvalds in 1991, and open sourced in 1996.
* A kernel is a piece of software that is designed to act as an intermediate layer between low-level hardware and high-level software, such as an operating system.
* One of the more well-known Linux distributions
> Ubuntu is based on the Debian distribution family.
> Kali is also based on the Debian distribution family.
* Another prominent Linux distribution
> Fedora, is based on the Red Hat family.
* Other notable distribution families include
> SUSE, Gentoo, and Arch.

### Student Notes: 
* Most generic OS -> Linux
* We will be using Debian-based Linux

## Bash
* The most commonly used shell in Linux systems is the **Bourne-again** shell, or Bash. The Bash shell is based on the Bourne shell, known as sh
* A shell is, in essence, a user interface. Most often, it is used to refer to a text-based interface, also called a **command-line interface (CLI)**.

### Student Notes: 
* Decrease the work that you do

## Shell Script
* A **shell script** is nothing more than multiple Bash commands in sequence.
* Scripts are often used to **automate repetitive tasks**. They can be run interactively or non-interactively (meaning with or without user input) and can be shared with others.

### Student Notes: 
* More general Name is Shell

## Windows
* Windows is a group of user-friendly, mostly graphical operating system families developed by Microsoft.
* Microsoft developed the NT kernel and based its OS on DOS. That is why writing commands for Windows differs from Unix-based systems.

### Student Notes: 
* More graphical but not as powerful

## Windows PowerShell
* PowerShell is a cross-platform task automation and configuration solution that is made up of a command-line shell, a scripting language, and a configuration management framework.
* Windows PowerShell is the new Microsoft shell that combines the old CMD functionality with a new scripting/cmdlet instruction set

### Student Notes: 
* Alternative to Windows
* Gives more power
* Need more control
* Need to be more aware when using PowerShell
* Supposed to replace cmd, but people enjoy using it


# Lecture Part-2: PowerShell Basics
## Integrated Scripting Environment (ISE)
<img width="979" height="430" alt="{6A01BC54-A9D9-42FF-944A-BD07B49DD2D0}" src="https://github.com/user-attachments/assets/03c70780-b1c1-4a86-befd-e396a6d9fead" />

***
<img width="887" height="478" alt="{067584D9-93E0-44FC-BD85-1392F275FBD4}" src="https://github.com/user-attachments/assets/63f2f17e-8fbd-4138-a185-265f476b851d" />

***

## PowerShell Variables
<img width="873" height="379" alt="{FEE4C562-D6D6-4289-8A3B-FB11DD350308}" src="https://github.com/user-attachments/assets/d005fe0a-db1a-48db-a76d-925d951401f2" />

***
<img width="773" height="412" alt="{E291CC09-B9D1-484F-9377-EE8025BAF6F3}" src="https://github.com/user-attachments/assets/70feec4f-ac6e-4669-a5d8-f0d9618755e5" />

***

### Student Notes: 
* Use the dollar sign as variables

## PowerShell Basic Commands
<img width="971" height="447" alt="{E63A05EA-507A-46C1-8561-7AD077D4488C}" src="https://github.com/user-attachments/assets/4315844b-14c5-43af-b3b4-6d653e31d9b0" />

***

### Student Notes: 

## PowerShell and Basic Commands
<img width="781" height="442" alt="{C25BA529-2A04-4763-A9D9-6E6255F8E887}" src="https://github.com/user-attachments/assets/e6141e40-1c39-4cc5-8714-962de4a146e3" />

### Student Notes: 

## Execution and Policies
<img width="884" height="283" alt="{57B73260-D729-46EA-A57C-FFC3E84E8840}" src="https://github.com/user-attachments/assets/2e9a5ac7-ff17-4273-9d0b-831543ed21b2" />

***
* PowerShell's execution policy is a safety feature that controls the conditions under which PowerShell loads configuration files and runs scripts. It helps prevent the execution of malicious scripts.
* AllSigned
> Requires that all scripts and configuration files be signed by a trusted publisher,
> Prompts you before running scripts from publishers that you haven't yet classified as trusted or untrusted.
> Risks running signed, but malicious, scripts.
* Bypass
> Nothing is blocked and there are no warnings or prompts.
RemoteSigned
> Requires a digital signature from a trusted publisher on scripts and configuration.
> Doesn't require digital signatures on scripts that are written on the local computer

### Student Notes: 
* If script is run by a trusted publisher, then run it

## RemoteSigned Execution Policy

### Student Notes: 

## Executing Scripts

### Student Notes: 

