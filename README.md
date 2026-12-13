# kdeconnect-otp

Copies verification codes from your phone's notifications to the clipboard on KDE Plasma, through KDE Connect.

Messages often contain several numbers. `kdeconnect-otp` ignores amounts, dates, times, phone numbers, card
endings, and order or reference numbers, then picks the number closest to words such as "code", "OTP",
"kod" or "şifre".

| Message | Result |
|---|---|
| `1234 ile biten kartınızla 1.250,00 TL tutarındaki işlem için şifreniz 847261. Ref: 99887766` | copies `847261` |
| `G-735201 is your Google verification code.` | copies `735201` |
| `Giriş kodunuz: 123456, ödeme kodunuz: 654321` | asks, with one button per code |
| `Saat 1500 gibi buluşalım` | does nothing |

It understands Turkish and English messages. Its own notifications are in Turkish.

## Requirements

KDE Plasma on Wayland, a phone paired with KDE Connect (notification sync enabled), Python 3 with PyGObject,
`wl-clipboard` with `--sensitive` support, and `notify-send` with `--action` support.

On Arch: `sudo pacman -S kdeconnect python-gobject wl-clipboard libnotify`

## Install

```sh
install -Dm755 kdeconnect-otp ~/.local/bin/kdeconnect-otp
install -Dm644 kdeconnect-otp.service ~/.config/systemd/user/kdeconnect-otp.service
systemctl --user daemon-reload
systemctl --user enable --now kdeconnect-otp
```

Uninstall with `systemctl --user disable --now kdeconnect-otp`, then delete the two files.

## Try it

```sh
kdeconnect-otp --text "Your code is 4821. Try again before 15:30"   # show what would be picked
kdeconnect-otp --test                                               # run the self-check
```

## Good to know

- Everything runs locally. The program makes no network requests and stores no messages.
- Codes are marked as sensitive, so Klipper keeps them out of the clipboard history.
- A new code replaces whatever is on the clipboard.
- Codes made only of letters are not recognised.
- Some Android versions hide verification codes from apps that read notifications. Those codes never reach the computer.

## License

[MIT](LICENSE)
