# Tomiro map sharing

Build the companion with `./gradlew :app:assembleDebug -Pcarlink.debugApplicationIdSuffix=.tomiro` and sign Tomiro Receiver with the same development key. Keep this key private. The companion uses the package com.carlink.app.tomiro and grants its map permission only to apps signed with that key. The stock package keeps its own data.

Under Settings → Display, enable Share live CarPlay map. Reconnect the iPhone. Enable Bản đồ CarPlay in Tomiro Receiver under Điều chỉnh → Chỉ đường Bluetooth. Rebind the navigation widget to the companion if switching from stock CarLink. Keep only the intended receiver active.

The switch defaults to off. Turning it off revokes attached surfaces. A successful service attachment establishes the display connection only. To verify a live map, confirm the secondary stream is rendering and compare a real route update against the iPhone. A local build needs separately authorized CarPlay authentication to perform this test.

## Original navigation voice

With launcher sharing enabled, the fork advertises the full CarPlay audio format list even when Android microphone permission is off. This keeps the iPhone navigation output available. Android microphone capture still requires permission. Calls and Siri may select an input that cannot send speech while that permission is off.

In Tomiro, switch off “Đọc chỉ dẫn bằng giọng Android” when using the iPhone voice. Leaving both voices enabled can read a turn twice.

For a stationary check, use Google Maps’ volume test in CarPlay. Check the navigation stream (type 101), the receiver’s sequence gaps and Android playback underruns separately. A zero decoder drop count only covers packets that arrived. On the test phone the clearest run used 5 GHz Wi-Fi Direct with regular Wi-Fi disconnected. Using channel 6 for both connections still lost packets. No network changes are made automatically by this fix.
