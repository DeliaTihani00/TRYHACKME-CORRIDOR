# TryHackMe Writeup: Corridor

## Overview

- **Platform:** TryHackMe[cite: 1]
- **Room:** Corridor ("Can you escape the Corridor?")[cite: 1]
- **Vulnerability:** Insecure Direct Object Reference (IDOR)[cite: 1]

---

## Step 1: Connecting to the TryHackMe Network

Connect Kali Linux (running in VirtualBox) to the TryHackMe VPN using OpenVPN:

```bash
sudo openvpn /home/kali/Desktop/open-vpn.ovpn
```

<!-- TODO: Insert Screenshot 1 (OpenVPN connection output) -->

Verify connectivity to the target machine using `ping`:

```bash
ping -c 4 10.49.152.67
```

<!-- TODO: Insert Screenshot 2 (Ping output showing 0% packet loss) -->

---

## Step 2: Enumeration & Source Inspection

Opening the target IP in the browser displays a corridor with **13 doors**[cite: 1]. Clicking a door leads to an empty room with a URL path containing a random-looking string—these strings are **MD5 hashes**[cite: 1].

<!-- TODO: Insert Screenshot 3 (Corridor with 13 doors) -->
<!-- TODO: Insert Screenshot 4 (Empty room with MD5 hash in URL) -->

Instead of clicking every door manually, view the page source (`view-source:http://<TARGET_IP>/`) to extract all door hashes from the `<map name="image-map">` `<area>` tags[cite: 1]:

- `c4ca4238a0b923820dcc509a6f75849b`[cite: 1]
- `c81e728d9d4c2f636f067f89cc14862c`[cite: 1]
- `eccbc87e4b5ce2fe28308fd9f2a7baf3`[cite: 1]
- `a87ff679a2f3e71d9181a67b7542122c`[cite: 1]
- `e4da3b7fbbce2345d7772b0674a318d5`[cite: 1]
- `1679091c5a880faf6fb5e6087eb1b2dc`[cite: 1]
- `8f14e45fceea167a5a36dedd4bea2543`[cite: 1]
- `c9f0f895fb98ab9159f51fd0297e236d`[cite: 1]
- `45c48cce2e2d7fbdea1afc51c7c6ad26`[cite: 1]
- `d3d9446802a44259755d38e6d163e820`[cite: 1]
- `6512bd43d9caa6e02c990b0a82652dca`[cite: 1]
- `c20ad4d76fe97759aa27a0c99bff6710`[cite: 1]
- `c51ce410c124a10e0db5e4b97fc2af39`[cite: 1]

<!-- TODO: Insert Screenshot 5 (Page source showing <area> href hashes) -->

---

## Step 3: Cracking the Hashes

Using **CrackStation**, all 13 MD5 hashes map cleanly to the numbers `1` through `13`[cite: 1]:

| MD5 Hash | Cracked Value |
| :--- | :---: |
| `c4ca4238a0b923820dcc509a6f75849b` | 1 |
| `c81e728d9d4c2f636f067f89cc14862c` | 2 |
| `eccbc87e4b5ce2fe28308fd9f2a7baf3` | 3 |
| `a87ff679a2f3e71d9181a67b7542122c` | 4 |
| `e4da3b7fbbce2345d7772b0674a318d5` | 5 |
| `1679091c5a880faf6fb5e6087eb1b2dc` | 6 |
| `8f14e45fceea167a5a36dedd4bea2543` | 7 |
| `c9f0f895fb98ab9159f51fd0297e236d` | 8 |
| `45c48cce2e2d7fbdea1afc51c7c6ad26` | 9 |
| `d3d9446802a44259755d38e6d163e820` | 10 |
| `6512bd43d9caa6e02c990b0a82652dca` | 11 |
| `c20ad4d76fe97759aa27a0c99bff6710` | 12 |
| `c51ce410c124a10e0db5e4b97fc2af39` | 13 |

<!-- TODO: Insert Screenshot 6 (CrackStation results for hashes 1-13) -->

---

## Step 4: Exploiting IDOR to Get the Flag

Because the application references room objects directly via predictable MD5-hashed IDs (`1`–`13`) without proper authorization checks, it is vulnerable to **IDOR**[cite: 1].

Testing an unlisted index such as `0` in **CyberChef** with the **MD5** operation gives[cite: 1]:

- **Input:** `0`[cite: 1]
- **MD5 Output:** `cfcd208495d565ef66e7dff9f98764da` *(note: Screenshot 7 shows `d95679752134a2d9eb61dbd7b91c4bcc`, while the flag URL in Screenshot 8 uses `cfcd208495d565ef66e7dff9f98764da`)*[cite: 1]

<!-- TODO: Insert Screenshot 7 (CyberChef MD5 output) -->

Navigating directly to `http://10.49.152.67/cfcd208495d565ef66e7dff9f98764da` reveals the flag[cite: 1]:

```text
flag{2477ef02448ad9156661ac40a6b8862e}
```

<!-- TODO: Insert Screenshot 8 (Flag displayed on page) -->
