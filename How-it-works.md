# How it works

The backbone of the app is coded in C++, while the modules are coded in scripting languages (for now just python). Web technologies allow the magic to take place.

## Why Did we choose these?

The guy that coded the backbone likes C++ a lot. Making modules with C++ will not be easy or fun for a lot of other people, so a scripting language is the best for that. It's actually what those languages were designed for. While there are many graphical tool-kits that we could use, HTML and CSS are the easiest for us to use, and probably the same for many others.

We want to make it so that it's easy for other people to create their own modules.

## But we didn't make everything from scratch

UiNotes has two major libraries: GTK3+, WebKit2GTK+

You can read more about them below, but these libraries are mainly involved with the backbone of the program. GTK3+ allows us to create windows, and WebKit2GTK+ is what we are filling the windows with. We were going to use WebKit either way, and decided that WebKitGTK was the easiest option for us to use.