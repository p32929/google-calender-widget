# google-calender-widget

An unofficial Google Calendar widget for your desktop, on Windows, macOS and Linux. Google has no desktop app for Calendar, so checking your day usually means finding the right browser tab. This widget keeps your real calendar in a small window of its own, so your next meeting is always one glance away.

### Want Week and Month view too?

![Calperch showing Month view in light and dark modes](calperch-month.png)

[Calperch](https://p32929.gumroad.com/l/calperch?utm_source=github&utm_medium=readme&utm_campaign=google_calender_widget) is a $9 one-time desktop app for Windows and Mac. It adds Week and Month views, a light look, keep-on-top and see-through options, placement at either screen edge, and support for a second Google account. This free widget stays free.

## Screenshots

### Agenda view in dark mode

![Agenda view in dark mode](https://github.com/p32929/google-calender-widget/assets/6418354/43f8074d-2d81-47d8-aba6-982c9bf637f3)

### Tray menu

![Tray menu](https://github.com/user-attachments/assets/056e36ab-a86e-4987-b73d-dd58974313fa)

## Features

1. **Your own Google Calendar.** You sign in with your Google account and see your real events. Nothing goes through anyone else's server.
2. **A clean, compact look.** The calendar page is restyled to fit a small widget window, with a dark look that stays easy to read.
3. **Pick your view from the tray:** Agenda, Day or Year. The widget opens on the view you used last.
4. **Stays out of the way.** It lives in the tray instead of the taskbar, and remembers where you put it and how big it was.
5. **Tray menu** to switch views, reload, log out or quit.
6. **Windows, macOS and Linux** installers from the same code.

## Install

1. Open the [latest release](https://github.com/p32929/google-calender-widget/releases/latest).
2. Download the file for your computer: the `.exe` for Windows, the `.dmg` for macOS (Apple Silicon) or the `.AppImage` for Linux.
3. Install it and open it.

## How to use

1. Open the app.
2. Sign in with your Google account.
3. That's it. Use the tray icon to switch between Agenda, Day and Year, reload the calendar, or log out.

## Build from source

You need Node.js.

```bash
git clone https://github.com/p32929/google-calender-widget.git
cd google-calender-widget
npm install
npm start          # run it with auto reload

npm run dist:win   # build a Windows installer
npm run dist:mac   # build for macOS
npm run dist:linux # build for Linux
```

## Good to know

1. This is an unofficial app. It is not made or supported by Google.
2. It shows Google's own Calendar web page inside the widget, so if Google changes that page, the widget's styling may need an update.
3. The macOS build in the releases is for Apple Silicon Macs.

## License

MIT License — Copyright (c) 2023 Fayaz Bin Salam. See [LICENSE](LICENSE) for the full text.

## Contributing

Contributions are very welcome, thank you! Before you start on a pull request, please open an issue and tell me what you would like to add or change. That way we can agree on it first, and your time is not wasted on something that might not fit. Thanks for helping make google-calender-widget better.

## You might also like

<p><a href="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/0"><picture><source media="(prefers-color-scheme: dark)" srcset="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/0-dark.svg"><img src="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/0-light.svg" width="50%" align="top" alt="More apps by p32929 on OpenStore (1)"></picture></a><a href="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/1"><picture><source media="(prefers-color-scheme: dark)" srcset="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/1-dark.svg"><img src="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/1-light.svg" width="50%" align="top" alt="More apps by p32929 on OpenStore (2)"></picture></a><br><a href="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/2"><picture><source media="(prefers-color-scheme: dark)" srcset="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/2-dark.svg"><img src="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/2-light.svg" width="50%" align="top" alt="More apps by p32929 on OpenStore (3)"></picture></a><a href="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/3"><picture><source media="(prefers-color-scheme: dark)" srcset="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/3-dark.svg"><img src="https://openstore.cc.cd/more/p32929/google-calender-widget/personal/3-light.svg" width="50%" align="top" alt="More apps by p32929 on OpenStore (4)"></picture></a></p>

<p><a href="https://p32929.github.io/share/?repo=google-calender-widget"><picture><source media="(prefers-color-scheme: dark)" srcset="https://p32929.github.io/readme/footer-share-dark.svg"><img src="https://p32929.github.io/readme/footer-share-light.svg" width="50%" align="top" alt="Share this project with your friends in one click"></picture></a><a href="https://p32929.github.io/support/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://p32929.github.io/readme/footer-support-dark.svg"><img src="https://p32929.github.io/readme/footer-support-light.svg" width="50%" align="top" alt="If you like my work and want to support me, feel free to support"></picture></a><br><a href="https://openstore.cc.cd/add"><picture><source media="(prefers-color-scheme: dark)" srcset="https://p32929.github.io/readme/footer-join-dark.svg"><img src="https://p32929.github.io/readme/footer-join-light.svg" width="100%" align="top" alt="Put your own apps on OpenStore: free, your listing lives in your own repo"></picture></a></p>
