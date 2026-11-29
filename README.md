GorillaGRUB  -  a GRUB2 theme
Made by Scrypto

CONTENTS
  theme.txt          the layout
  background.png     green CRT background (1920x1080)
  minecraft-16.pf2   Minecraft font, converted for GRUB
  minecraft-24.pf2
  minecraft-32.pf2

  2. Point GRUB at it. Edit /etc/default/grub and set:
       GRUB_THEME="/boot/grub/themes/gorillagrub/theme.txt"
     Make sure a graphical mode is set (needed for themes):
       GRUB_GFXMODE=1920x1080
       GRUB_TERMINAL_OUTPUT=gfxterm
     (comment out GRUB_TERMINAL_OUTPUT=console if present)

  3. Regenerate the GRUB config:
       sudo grub-mkconfig -o /boot/grub/grub.cfg
     (Debian/Ubuntu alt: sudo update-grub)
     (Fedora/openSUSE: sudo grub2-mkconfig -o /boot/grub2/grub.cfg)

  4. Reboot. The OS entries come from your real GRUB config and
     show up under the BOOT tab. Arrow keys move, Enter boots.
