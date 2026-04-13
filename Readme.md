## APT Multi-Mirror Fallback Implementation

Here is the exact configuration for **Debian Testing**:

### Step 1: Create the Mirror Pool

Create the file that defines your priority. The top URL is the one APT will always try first.

```Bash
sudo nano /etc/apt/mirrors.list
```

Find Best mirror for your country
Link for Debian Mirror List: https://www.debian.org/mirror/list
- Don't Use My mirror blindly. It may responds very slow.

Paste these two lines: (These are mirror links, U can use more than two) 

```
https://mirror.limda.net/debian/
https://mirror.xeonbd.com/debian/
```

### Step 2: Create the `sources.list`

Now, update your main sources file to use that pool. This syntax allows APT to failover silently.

```
sudo nano /etc/apt/sources.list
```
Replace the contents with this: 

```
# Local Mirror Pool (Limda primary, XeonBD fallback)
deb mirror+file:/etc/apt/mirrors.list testing main contrib non-free non-free-firmware
deb mirror+file:/etc/apt/mirrors.list testing-updates main contrib non-free non-free-firmware

# Security updates (Always use the official security repo)
deb https://security.debian.org/debian-security testing-security main contrib non-free non-free-firmware
```
### Step 3: Update and Verify

Run the update. APT will now attempt to hit 1st Mirror(Limbda my case), and if it's slow or down, it will immediately jump to Mirror2 (XeonBD).

```
sudo apt update
```
### Why this setup?

-   **Top-Down Priority:** It will always try to download apps from Limda first.
    
-   **Zero Errors:** If Limda fails, it moves to XeonBD without showing the red "Failed to fetch" text that usually breaks scripts.
    
-   **Security:** I added the `debian-security` path to your security line, as `testing-security` usually requires the `/debian-security` suffix on the official servers.
    

**Note:** Since we're using `https`, ensure you have the transport package installed: `sudo apt install apt-transport-https ca-certificates`
