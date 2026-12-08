<!-- ez-banner:start -->
<p align="center">
  <a href="https://edwardzehuazhang.com"><img src=".github/assets/banner.png" alt="Sprig, by Edward Zhang" width="100%"></a>
</p>
<!-- ez-banner:end -->

# Sprig

Sprig is a little mint dragon who lives on your Mac desktop. He wanders around, runs off the edge of the screen, and sometimes drags in a small card, like a reminder to take a break. You can pick him up and throw him.

**Download:** https://edwardzehuazhang.com/getsprig (or grab `Sprig-arm64.dmg` from [Releases](https://github.com/EdwardZehuaZhang/sprig/releases/latest))

Runs on Macs with Apple silicon (M1 and newer) with macOS 13 or later. It is about 114 MB.

## Opening Sprig the first time

This is a test build and it is not notarized by Apple, so macOS blocks it the first time. You only do this once.

1. Open the downloaded `Sprig-arm64.dmg` and drag Sprig into Applications.
2. Open Sprig from Applications. macOS says it could not verify Sprig. Click **Done** (do not choose Move to Trash).
3. Open **System Settings > Privacy & Security** and scroll down to the Security section. You will see "Sprig was blocked to protect your Mac". Click **Open Anyway**, then enter your password or use Touch ID, and confirm.
4. Sprig appears on your desktop. After this he opens normally.

Prefer Terminal? This does the same thing:

```
xattr -dr com.apple.quarantine /Applications/Sprig.app
```

## Using Sprig

Sprig has no Dock icon. Click his face in the menu bar to hide him for a while, turn his sounds off, or choose **Put Sprig to bed** to quit. The camera only turns on after you click **Open camera** on his card.

<!-- ez-footer:start -->
---

<p align="center">
  <a href="https://edwardzehuazhang.com"><img src=".github/assets/footer.png" alt="Edward Zhang, built in Singapore" width="100%"></a>
</p>

<p align="center">
  <a href="https://edwardzehuazhang.com">Website</a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/EdwardZehuaZhang">GitHub</a> &nbsp;&middot;&nbsp;
  <a href="https://www.kelin.studio">Kelin Studio</a>
</p>

<p align="center">
  <sub>Built by <a href="https://edwardzehuazhang.com">Edward Zhang</a> in Singapore.</sub>
</p>
<!-- ez-footer:end -->
