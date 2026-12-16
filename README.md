# Make It Rane
Re-enable Rane SL2, SL3, SL4, Sixty-One, Sixty-Two, Sixty-Four and Sixty-Eight on Serato 4.x and 5.x

## Who is this for
This project is for owners of legacy Rane DVS soundcards the SL2, SL3 and SL4, and the legacy DVS-enabled mixers the Rane 61, 62, 64 and 68, who want to use those devices with a modern version of Serato (4.x or 5.x) on a modern Mac (running e.g. macOS Golden Gate 27) with an Apple Silicon (M1+ or similar) CPU.

## Why does this project exist
Rane was acquired by InMusic in 2016 and the SL2-SL4 and Rane 61-68 were retired around 2018. Serato officially dropped support for those devices after Serato DJ Pro 2.5.5, back in 2021.

The official Rane drivers for those devices are Intel only Kernel Extensions and do not work after macOS 10.15 Catalina, so Serato removed support for them. They never worked on ARM macOS (M1 etc).

However, the recently released community drivers enable all of those devices to be used as soundcards again on a moden macOS. This project re-enables support for the devices in Serato when you have the community drivers installed.

## Do I actually need this?

**Without** the community drivers, you do not need this if you run macOS 10.15 Catalina (for the SL2-4) or macOS 10.14 Mojave (for the Sixty-series) on an Intel Mac, and are happy using Serato DJ Pro 2.5.5. Neither of those versions of macOS are supported by Apple any longer.

**With** the community drivers, you do not need this if you are happy using Serato DJ Pro 2.5.5 under Rosetta (as it's an Intel only app). However, *Rosetta support is going away in macOS 28*, in late 2027.

If you run a different DJ software than Serato, such as Mixxx, the community drivers are all you need.

If, by the time you read this, Serato DJ Pro has re-added support for these devices using the community drivers, then you do not need this.

## How do I use it

1. **Ensure you have a Serato DJ Pro license on your Serato account.** This project does not unlock Serato DJ Pro.
2. Download and install the latest community drivers for your device:
  * SL2 https://github.com/pepeleedj/Rane-SL2-macOS-ARM-Driver
  * SL3 https://github.com/pepeleedj/Rane-SL3-macOS-ARM-Driver
  * SL4 https://github.com/pepeleedj/Rane-SL4-macOS-ARM-Driver
  * Sixty-One, Sixty-Two, Sixty-Four, Sixty-Eight https://github.com/ben-xo/Rane-SL2-SL3-SL4-Sixty-macOS-ARM-Driver
  * These drivers will also enable your device for use as a soundcard - try it out!
3. Download Make It Rane and unzip it (download from https://github.com/Make-It-Rane/make-it-rane/releases)
4. Move **Make It Rane.app** into Applications, where your **Serato DJ Pro.app** lives.
5. Launch **Make It Rane.app**. The first time, it will ask you to approve the app, as it is an ad-hoc signed app downloaded off the internet. You may need to go to your System Settings and approve it within `System Settings > Privacy & Security`. You only need to do this once.
6. It will launch Serato for you, with the Rane devices enabled for DVS.

## Important notes / How to report bugs

The SL2, SL3 and SL4 community drivers are well tested, but the Sixty-series ones are not. *If you find any features which do not work, I would be most pleased to receive a bug report through a GitHub issue on this project*. It's important to me to make these work well. Issues may include MIDI functionality (such as Flex FX buttons etc) not working as you'd expect.

Please test and feedback - I'd love to know if it works properly for you.

When submitting an issue, please include the log file from your home directory. It will be in `~/Library/Logs/make-it-rane/make-it-rane.log` . You can open this folder from Finder with `⌘G` and pasting `~/Library/Logs/make-it-rane/` 

