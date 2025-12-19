# Java Development Environment Setup Guide

Complete instructions for setting up Java on Windows, Mac, and Linux.

---

## Table of Contents
1. [Windows Setup](#windows-setup)
2. [Mac Setup](#mac-setup)
3. [Linux Setup](#linux-setup)
4. [IDE Installation](#ide-installation)
5. [Verify Installation](#verify-installation)
6. [First Program](#first-program)
7. [Troubleshooting](#troubleshooting)

---

## Windows Setup

### Step 1: Download Java JDK

1. Visit the Oracle Java website: https://www.oracle.com/java/technologies/downloads/
2. Select **Windows** tab
3. Download the **x64 Installer** (e.g., `jdk-21_windows-x64_bin.exe`)
4. Alternative: Download from **Adoptium** (OpenJDK): https://adoptium.net/

### Step 2: Install Java JDK

1. Run the downloaded `.exe` file
2. Click **Next** through the installation wizard
3. Note the installation path (usually `C:\Program Files\Java\jdk-21`)
4. Click **Next** and then **Close** when finished

### Step 3: Set Environment Variables

**Setting JAVA_HOME:**

1. Right-click on **This PC** or **My Computer**
2. Select **Properties**
3. Click **Advanced system settings**
4. Click **Environment Variables**
5. Under **System variables**, click **New**
6. Variable name: `JAVA_HOME`
7. Variable value: `C:\Program Files\Java\jdk-21` (your JDK path)
8. Click **OK**

**Adding to PATH:**

1. Still in **Environment Variables** window
2. Under **System variables**, find and select **Path**
3. Click **Edit**
4. Click **New**
5. Add: `%JAVA_HOME%\bin`
6. Click **OK** on all windows

### Step 4: Verify Installation

1. Open **Command Prompt** (press `Win + R`, type `cmd`, press Enter)
2. Type: `java -version`
3. Type: `javac -version`
4. You should see version information for both

---

## Mac Setup

### Step 1: Check if Java is Already Installed

1. Open **Terminal** (Applications → Utilities → Terminal)
2. Type: `java -version`
3. If Java is not installed, you'll be prompted to install it

### Step 2: Install Java JDK

**Option A: Using Homebrew (Recommended)**

1. Install Homebrew if not already installed:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. Install Java:
   ```bash
   brew install openjdk@21
   ```

3. Create symlink:
   ```bash
   sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk
   ```

**Option B: Manual Installation**

1. Visit: https://www.oracle.com/java/technologies/downloads/
2. Download **macOS** version (ARM64 for M1/M2/M3 or x64 for Intel)
3. Open the downloaded `.dmg` file
4. Follow installation instructions

### Step 3: Set JAVA_HOME (if needed)

1. Open Terminal
2. Edit your shell profile:
   ```bash
   nano ~/.zshrc
   ```
   (or `~/.bash_profile` if using bash)

3. Add these lines:
   ```bash
   export JAVA_HOME=$(/usr/libexec/java_home)
   export PATH=$JAVA_HOME/bin:$PATH
   ```

4. Save (Ctrl + X, then Y, then Enter)
5. Apply changes:
   ```bash
   source ~/.zshrc
   ```

### Step 4: Verify Installation

```bash
java -version
javac -version
echo $JAVA_HOME
```

---

## Linux Setup

### Ubuntu/Debian

**Step 1: Update Package Index**
```bash
sudo apt update
```

**Step 2: Install Java JDK**
```bash
sudo apt install openjdk-21-jdk
```

**Step 3: Verify Installation**
```bash
java -version
javac -version
```

**Step 4: Set JAVA_HOME**
```bash
# Find Java installation path
sudo update-alternatives --config java

# Edit profile
nano ~/.bashrc

# Add at the end:
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH

# Apply changes
source ~/.bashrc
```

### Fedora/RHEL/CentOS

**Step 1: Install Java**
```bash
sudo dnf install java-21-openjdk-devel
```

**Step 2: Set as Default (if multiple versions)**
```bash
sudo alternatives --config java
sudo alternatives --config javac
```

**Step 3: Set JAVA_HOME**
```bash
nano ~/.bashrc

# Add:
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk
export PATH=$JAVA_HOME/bin:$PATH

source ~/.bashrc
```

### Arch Linux

```bash
sudo pacman -S jdk-openjdk
```

---

## IDE Installation

### Option 1: VS Code (Lightweight)

**Windows/Mac/Linux:**

1. Download from: https://code.visualstudio.com/
2. Install the application
3. Open VS Code
4. Click **Extensions** (Ctrl/Cmd + Shift + X)
5. Install these extensions:
   - **Extension Pack for Java** (by Microsoft)
   - **Language Support for Java** (by Red Hat)
   - **Debugger for Java** (by Microsoft)

**Configure VS Code:**

1. Press `Ctrl/Cmd + Shift + P`
2. Type: "Java: Configure Java Runtime"
3. Select your installed JDK

### Option 2: IntelliJ IDEA (Professional)

**All Platforms:**

1. Download from: https://www.jetbrains.com/idea/download/
2. Choose **Community Edition** (free) or **Ultimate** (paid)
3. Run the installer
4. First launch will automatically detect Java JDK

**Configuration:**
- File → Project Structure → SDK → Add SDK → Download JDK
- Or select your existing JDK installation

### Option 3: Eclipse (Traditional)

1. Download from: https://www.eclipse.org/downloads/
2. Choose **Eclipse IDE for Java Developers**
3. Extract and run the installer
4. Select workspace location
5. Eclipse will auto-detect Java installation

### Option 4: NetBeans

1. Download from: https://netbeans.apache.org/download/
2. Run installer
3. Will auto-configure with Java JDK

---

## Verify Installation

### Create Test Directory

**Windows:**
```cmd
mkdir C:\JavaProjects
cd C:\JavaProjects
```

**Mac/Linux:**
```bash
mkdir ~/JavaProjects
cd ~/JavaProjects
```

### Test Compilation

Create a file named `Test.java`:

```java
public class Test {
    public static void main(String[] args) {
        System.out.println("Java is installed correctly!");
        System.out.println("Java version: " + System.getProperty("java.version"));
    }
}
```

**Compile and Run:**

```bash
# Compile
javac Test.java

# Run
java Test
```

**Expected Output:**
```
Java is installed correctly!
Java version: 21.0.1
```

---

## First Program

### Using Command Line

1. Create a file `HelloWorld.java`:

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

2. Compile:
```bash
javac HelloWorld.java
```

3. Run:
```bash
java HelloWorld
```

### Using VS Code

1. Open VS Code
2. Create new file: `HelloWorld.java`
3. Type the code above
4. Right-click in editor → **Run Java**
5. Or click the **Run** button (play icon) at top right

### Using IntelliJ IDEA

1. File → New → Project
2. Select **Java** → Next
3. Name your project → Finish
4. Right-click `src` folder → New → Java Class
5. Name it `HelloWorld`
6. Write the code
7. Right-click in editor → **Run 'HelloWorld.main()'**

---

## Troubleshooting

### Issue 1: "java is not recognized" (Windows)

**Solution:**
- Verify PATH variable includes `%JAVA_HOME%\bin`
- Restart Command Prompt after setting variables
- Check JAVA_HOME points to correct directory

### Issue 2: "command not found: java" (Mac/Linux)

**Solution:**
- Check if Java is installed: `which java`
- Verify JAVA_HOME: `echo $JAVA_HOME`
- Re-source your profile: `source ~/.bashrc` or `source ~/.zshrc`

### Issue 3: Wrong Java Version

**Check all installed versions:**

**Windows:**
```cmd
where java
```

**Mac/Linux:**
```bash
which -a java
/usr/libexec/java_home -V
```

**Set default version:**

**Mac:**
```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
```

**Linux:**
```bash
sudo update-alternatives --config java
```

### Issue 4: Permission Denied (Linux/Mac)

**Solution:**
```bash
sudo chmod +x /path/to/java
```

### Issue 5: IDE Not Detecting JDK

**VS Code:**
- Settings → Extensions → Java → Java: Home
- Manually specify JDK path

**IntelliJ:**
- File → Project Structure → SDKs → Add JDK
- Browse to installation directory

**Eclipse:**
- Window → Preferences → Java → Installed JREs
- Add your JDK manually

### Issue 6: Compilation Errors

**Check:**
- File name matches class name exactly (case-sensitive)
- File has `.java` extension
- Code has no syntax errors
- You're in the correct directory

---

## Additional Tools (Optional)

### 1. Maven (Build Tool)

**Windows:**
```cmd
# Using Chocolatey
choco install maven
```

**Mac:**
```bash
brew install maven
```

**Linux:**
```bash
sudo apt install maven
```

### 2. Gradle (Build Tool)

**All Platforms:**
- Download from: https://gradle.org/install/
- Or use IDE plugins

### 3. Git (Version Control)

**Windows:**
- Download from: https://git-scm.com/

**Mac:**
```bash
brew install git
```

**Linux:**
```bash
sudo apt install git
```

---

## Quick Reference Commands

```bash
# Check Java version
java -version

# Check compiler version
javac -version

# Compile a Java file
javac FileName.java

# Run a Java program
java FileName

# Compile all Java files in directory
javac *.java

# Run with specific classpath
java -cp . FileName

# Check JAVA_HOME
echo $JAVA_HOME          # Mac/Linux
echo %JAVA_HOME%         # Windows
```

---

## Next Steps

After successful installation:

1. ✅ Complete Day 1 of the 28-Day Learning Path
2. ✅ Set up your preferred IDE
3. ✅ Create a practice folder for daily exercises
4. ✅ Bookmark Java documentation: https://docs.oracle.com/en/java/
5. ✅ Join Java communities (Stack Overflow, Reddit r/learnjava)

---

## Useful Resources

- **Official Java Documentation**: https://docs.oracle.com/en/java/
- **Java Tutorials**: https://docs.oracle.com/javase/tutorial/
- **OpenJDK**: https://openjdk.org/
- **Stack Overflow**: https://stackoverflow.com/questions/tagged/java

---

## Support

If you encounter issues:
1. Check the troubleshooting section above
2. Search Stack Overflow for your error message
3. Check if your antivirus is blocking Java
4. Ensure you have admin/sudo privileges during installation

**You're now ready to start coding in Java! 🎉**