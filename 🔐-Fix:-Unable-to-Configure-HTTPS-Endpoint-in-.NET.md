# **🔐 Fix: Unable to Configure HTTPS Endpoint in .NET**

**The "Digital Passport" Error**
If you are staring at a System.InvalidOperationException: Unable to configure HTTPS endpoint, don't panic.

Think of this error like trying to board an international flight without a passport. Your computer is trying to launch the API securely (**HTTPS**), but it cannot find **the Digital Passport (Certificate)** that proves your computer is safe to talk to.

This is a mandatory requirement for .NET when running on HTTPS. To fix it, we simply need to print a new passport and tell your computer to trust it.

**🛠️ The Fix (2 Steps)**
Follow these steps to generate and sign your local development certificate.


**1. Open Terminal as Administrator**
You need elevated privileges to modify system trust settings.

Press Windows Key and type cmd.

Right-click Command Prompt.

Select Run as administrator.


**2. Reset and Trust**
Run these two commands exactly (copy and paste one by one):

**Step A: Clean up old/broken certificates**

dotnet dev-certs https --clean

**Step B: Create and Trust the new certificate**

dotnet dev-certs https --trust

**⚠️ Important**: A Windows popup will appear asking "Do you want to install this certificate?"

You **MUST **click **YES**.


**🚀 Restart the API**
Go back to your API project folder in your terminal and run the project again using the HTTPS profile:

dotnet run --launch-profile https

If successful, your console will greet you with:

Now listening on: ---------


**⚡ Alternative: "I just need it to work NOW"**
(The HTTP-Only Workaround)

If the certificate commands are failing, or you are stuck in "Dependency Hell" and just want to see your app running on the phone immediately, you can force the API to run in **HTTP-only mode** (Insecure).


Run this command instead:

dotnet run --launch-profile http

