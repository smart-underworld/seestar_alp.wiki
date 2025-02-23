Install winget (if not already installed) from Microsoft Store (Listed as "App Installer")

![image](https://github.com/user-attachments/assets/fb3ed2e8-91e2-4dda-9eda-78d1136a6078)

Install Visual Studio Build Tools:

Windows 10:
winget install Microsoft.VisualStudio.2022.BuildTools --force --override "--wait --passive --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.Windows10SDK.22000"

Windows 11:
winget install Microsoft.VisualStudio.2022.BuildTools --force --override "--wait --passive --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.Windows11SDK.22000"

Install GitHub:
winget install Git.Git

Install Python 3.12:
winget install Python.Python.3.12

Use Git to install seestar_alp
git clone https://github.com/smart-underworld/seestar_alp

Install Python requirements:
cd seestar_alp
pip  install -r requirements.txt