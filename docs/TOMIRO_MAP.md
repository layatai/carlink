# Tomiro map sharing

Build the companion with `./gradlew :app:assembleDebug -Pcarlink.debugApplicationIdSuffix=.tomiro` and sign Tomiro Receiver with the same development key. Keep this key private. The companion uses the package com.carlink.app.tomiro and grants its map permission only to apps signed with that key. The stock package keeps its own data.

Under Settings → Display, enable Share live CarPlay map. Reconnect the iPhone. Enable Bản đồ CarPlay in Tomiro Receiver under Điều chỉnh → Chỉ đường Bluetooth. Rebind the navigation widget to the companion if switching from stock CarLink. Keep only the intended receiver active.

The switch defaults to off. Turning it off revokes attached surfaces. A successful service attachment establishes the display connection only. To verify a live map, confirm the secondary stream is rendering and compare a real route update against the iPhone. A local build needs separately authorized CarPlay authentication to perform this test.
