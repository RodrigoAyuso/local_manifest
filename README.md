Manifest for TWRP 3.7.0_9
====================================
Project M4|L5 / Project U0|L7 / Project V1|L1II / Project Vee3|L3II

---

To initialize TWRP Repo:

    repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git -b twrp-9.0

---

To initialize Manifest for all devices:

    curl --create-dirs -L -o .repo/local_manifests/local_manifest.xml -O -L https://raw.github.com/RodrigoAyuso/local_manifest/TWRP-9.0/local_manifest.xml

---

Sync the repo:

    repo sync -c --force-sync

---

Initialize the environment:

    source build/envsetup.sh

---

If Jack run out of memory <http://wiki.lineageos.org/mako_build.html#configure-jack>:

    export ANDROID_JACK_VM_ARGS="-Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx4G"

---

To build for L5:

    breakfast e610
    make recoveryimage

---

To build for L7:

    breakfast p700
    make recoveryimage

---

To build for L1II:

    breakfast v1
    make recoveryimage

---

To build for L3II:

    breakfast vee3
    make recoveryimage
