## Simple CNTK Installation

Microsoft Cognitive Toolkit (CNTK) is easy to install on Windows (for Linux, keep reading the rest of this page). 

If you have a previously installed Anaconda3 Python 3.5 that is listed before any other pythons in your PATH, then to install CNTK (for CPU only) all you need to simply type the following in your command shell: 
```
pip install https://cntk.ai/PythonWheel/CPU-Only/cntk-2.0.beta12.0-cp35-cp35m-win_amd64.whl
```
You can easily fine tune your PIP installation, including information about configuring information and the easy installation of tutorials, sample and Jupyter notebooks. The details are [here](./Setup-Windows-Python).

For all the other ways to install CNTK or setup the CNTK development environment, see the links to the install options below.

### Install CNTK for the first time or update to a new version
-------------------------------
The Microsoft Cognitive Toolkit (CNTK) supports both 64-bit Windows and 64-bit Linux platforms.

You can install the complete source code of CNTK and build the binaries on your machine, but we 
also provide regular binary drops of the CNTK executables, including sample data and sample models.

#### Binary Installation (or Update) of CNTK

If you just want to download and install the latest precompiled binaries to your machine, follow the instructions here:

|Windows                  | Linux                   |
|:------------------------|:------------------------|
|[Python-only installation](./Setup-Windows-Python) |
|[Script-driven installation](./Setup-Windows-Binary-Script) | [Script-driven installation](./Setup-Linux-Binary-Script) 
|[Manual installation](./Setup-Windows-Binary-Manual) | [Manual installation](./Setup-Linux-Binary-Manual)
|                                                     | [Docker installation](./CNTK-Docker-Containers)
#### Installation and building of the CNTK codebase

If you want to take a look at the CNTK source code, compile CNTK yourself, make changes to the CNTK codebase, and contribute these changes back to the community, these are the pages for you:

|Windows                  | Linux                   |
|:------------------------|:------------------------|
|[Script-driven development setup](./Setup-CNTK-with-script-on-Windows) |
|[Manual development Setup](./Setup-CNTK-on-Windows) | [Manual Development Environment Setup](./Setup-CNTK-on-Linux) 
|[Migration from VS13 to VS15](./Setup-Migrate-VS13-to-VS15) | 
 

* [[Enabling 1bit SGD]]
* [[Developing and Testing]]
* [CNTK Production Test Configurations](./Test-Configurations)

#### Installation as Azure Virtual Machine or Linux Docker container

You may use CNTK via Microsoft Azure Virtual Machine offering (Windows and Linux) or install it as a Docker container (Linux). See the corresponding sections:

* [[CNTK on Azure]]
* [[CNTK Docker Containers]]

#### Usage and Samples

If you want to learn more about CNTK usage and how to execute the provided samples, you find more information on the following pages

* [[CNTK usage overview]]
* [[Examples]]