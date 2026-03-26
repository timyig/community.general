# Featur add version pinning

## Refercenses

/workspace/ansible_collections/community/general/tests/integration/targets/flatpak/tasks/test.yml

Get commit:
flatpak info org.gottcode.NovProg --show-commit
90ce746764c708da4ace8a1612ea5f47cc4c99ffc7794fddcc1e21f9c92ca632

flatpak info org.gottcode.NovProg --show-ref
app/org.gottcode.NovProg/x86_64/stable


flatpak install -y flathub org.freedesktop.Platform//23.08
flatpak remote-info --log flathub org.freedesktop.Platform//23.08
flatpak update --commit=<OLD_COMMIT> org.freedesktop.Platform//23.08

flatpak info org.gottcode.NovProg --show-origin
flathub
vagrant@vagrant-ubuntu24:~$ flatpak info org.gottcode.NovProg --show-commit
90ce746764c708da4ace8a1612ea5f47cc4c99ffc7794fddcc1e21f9c92ca632
vagrant@vagrant-ubuntu24:~$ flatpak info org.gottcode.NovProg --show-ref
app/org.gottcode.NovProg/x86_64/stable


flatpak remote-info flathub org.gottcode.NovProg/x86_64/stable
        ID: org.gottcode.NovProg
       Ref: app/org.gottcode.NovProg/x86_64/stable
      Arch: x86_64
    Branch: stable
Collection: org.flathub.Stable
  Download: 287.4 kB
 Installed: 468.5 kB
   Runtime: org.kde.Platform/x86_64/6.10
       Sdk: org.kde.Sdk/x86_64/6.10

    Commit: 90ce746764c708da4ace8a1612ea5f47cc4c99ffc7794fddcc1e21f9c92ca632
    Parent: 1ded0989c19bd966ad2db6320053974431a93d0750a0675435d954aa37f572b7
   Subject: Update to version 3.2.6 (#9) (385d6c7812cd)
      Date: 2026-02-10 17:04:55 +0000

flatpak update --commit=1ded0989c19bd966ad2db6320053974431a93d0750a0675435d954aa37f572b7 flathub org.gottcode.NovProg -y



## Requirements

- The `--commit` option was introduced in `flatpak` version 1.7.3
