# **Performance Guide**
## **Optimizing RAM Allocation**
**Enhance your Minecraft performance by adjusting RAM settings.**

Minecraft, especially with mods, is memory-intensive. Allocating more RAM can greatly improve gameplay.

**Check Your Available RAM:**

1. Open **Task Manager** (Ctrl + Shift + Escape).
2. Click the **Performance** tab.
3. Look at the number under **Memory** (e.g., 5.8/7.9GB means you have 8GB, 7.4/15.9GB means you have 16GB).

**Recommended RAM Allocation:**

* For **12GB or more**, set Minecraft to use **8000MB**.
* For **8GB**, allocate between **5000MB and 5500MB**.

To learn how to allocate RAM using CurseForge, watch [this tutorial](https://www.youtube.com/watch?v=P3hd9MKWvXw&t=130s). For other launchers, search online or ask in Discord.

If considering more than **8000MB**, cap it at **12000MB**. Allocating excessive RAM can decrease performance. Always reserve **3-4GB** for your system.

## **Installing Java for Better Performance (Optional)**
For optimal performance, use **Eclipse Adoptium/Temurin** Java versions. Different Minecraft versions need specific Java versions:

* **1.16.5**: Java 11 (or Java 8 as fallback)
* **1.18.2 and 1.19.2**: Java 18 (or Java 17 as fallback)

**Java Installation Steps:**
1. Download and run the 64-bit **.msi** file.
2. Ensure **Add to PATH** is selected during installation.

**Setting Java Path in ATLauncher:**
1. Open **Settings**, then **Java/Minecraft**.
2. Uncheck "Use Java Provided by Minecraft".
3. Click **Browse** next to **Java Path**.
4. Navigate to **Program Files** > **Eclipse Adoptium**, and select **javaw.exe**.

## **Choosing the Right Launcher**
We recommend **ATLauncher** for its reliability. CurseForge can cause issues with modpack installations and includes the resource-heavy **Overwolf**.

**Setting Up [ATLauncher](https://atlauncher.com/downloads):**
1. Download from **ATLauncher**.
2. Install and run the setup.
3. Log in with your Microsoft account in the **Accounts** tab.
4. In the **Packs** tab, select **Curseforge** and search for the desired modpack.
5. Create a new instance and follow the prompts to download mods.
6. Start the game from the **Instances** tab.

## **Tweaking Video Settings**

Adjust these settings for better FPS:
* **Render Distance**: Lower to 8 or below.
* **Simulation Distance**: Set to the minimum.
* **Particles**: Switch to **Decreased**.
* **Entity Distance**: Reduce to 75% or 50%.
* **Performance**: Increase chunk update threads to 3-4 and enable deferred chunk updates.

## **Enhancing with Extra Mods**

**For Forge:**
1. Install **ModernFix**.
2. Replace the old version in the mods folder and adjust the **modernfix-mixins.properties** file for better performance.

**For Fabric:**
Install **ModernFix** and adjust the **modernfix-mixins.properties** file.

## **Optimizing with Task Manager**
If memory usage is high, close non-essential apps but avoid important ones like **OpenJDK Platform Binary**. Set Minecraft to high priority to potentially boost FPS.

## **Removing Mods for Performance (Last Resort)**
As a last resort, removing certain mods can help, though it may affect gameplay:

* **Dynamic Lights, Simple Discord Rich Presence, Illuminations, Dynamic Surroundings, Ambient Sounds 5, Presence Footsteps, and Ambient Environment** can be removed to improve FPS.

**Fabric Only**: Remove **Nicer Skies** and **Sound Physics Remastered** if needed.

**Forge Only**: Enable **Force Threaded Chunk Rendering** in the mod settings.

## **Adjusting Video Settings**
Fine-tuning these settings can also help:

* **Render Distance**: Lower for better FPS.
* **Simulation Distance**: Set to the minimum.
* **Particles**: Switch to Decreased.
* **Entity Distance**: Reduce to 75% or 50%.
* **Chunk Updates**: Increase threads and enable deferred updates.

By following these steps, you can optimize Minecraft's performance and enjoy a smoother, more enjoyable gaming experience.