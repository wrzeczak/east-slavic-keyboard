# East Slavic Mnemonic Keyboard

<img width="1234" height="430" alt="image" src="https://github.com/user-attachments/assets/cd625afd-a8b7-4f8e-9796-ea4c94b02017" />

<sub>[Image made with this website](https://www.keyboard-layout-editor.com). Grey keys are deadkeys (see below).</sub>

A mnemonic keyboard for typing Russian, Belarusian, and Ukrainian. Expands on the Russian Mnemonic keyboard standard in Windows to enable typing the characters unique in the Belarusian and Ukrainian alphabets, so someone who has to work with all three languages (like me) doesn't need to switch keyboards and retains the convenience of the mnemonic keyboard.

### Changes to the Russian Mnemonic keyboard
**See also the layout screenshots below.**

Added deadkeys for the characters і, ї, ґ, and є in Ukrainian, and the ў of Belarusian:
| Key Combination (on English Keyboard) | Resultant Characters |
|-------|-----|
| `J + I` | `і І` |
| `J + J` | `ї Ї` |
| `J + Z` | `є Є` |
| `J + W` | `ў Ў` |
| `C + G` | `ґ Ґ` |

I did remove the Y deadkeys because they're redundant to the J deadkeys, which I always prefer, and thus are just a nuisance to me. 

The logic behind each deadkey is as follows: 

(these three make sense)
- `I` looks like `і`
- `J` normally types `Й`, so there's a nice parallel (`J : I :: Й : И :: Ї : І `)
- `W` is a typical transliteration of `ў`
  
(these two are bullshit)
- Because `J + E` already types `Э`, I made `Z` (`З`) type its reverse (`Є`), because `З` is the reverse `E`... (of course, they are already reversed, so really it should be `E` typing the Ukrainian version, but I didn't want to mess with the standard keyboard that much because I would inevitably forget and get confused as to which one was Russian and which one Ukrainian). It's `J` because it's a vowel.
- `G` already types `Г`, and since `Ґ` is basically the "hard" version of `Г`, I combined it with another consonant. `C` is already a deadkey, so I used it to avoid adding a new one.

You can also type the hryvnia symbol (`₴`); it's capital-`₽` i.e. `Shift + Ctrl + Alt + 8` (the ruble sign is `Ctrl + Alt + 8`). The Belarusian ruble has its own sign, but it hasn't been added to Unicode yet, so I didn't add it (though a codepoint is already reserved, so I could). 

You can type an apostrophe `’` by Alting the soft sign `ь` (`Ctrl + Alt + '`). The hard sign `ъ` is on the backtick key (which is no longer a deadkey because it's broken).

Other than this, this keyboard functions like the regular Russian Mnemonic keyboard.

### Problems

їіўґ are able to be typed with `Ctrl + Alt` (press the deadkey associated with them, resp. `J I W G`), but for some reason the єЄ doesn't work (should be `Ctrl + Alt + E`). I don't use these shortcuts anyways, since they sometimes conflict with shortcuts in the programs I use and that's annoying. 

I removed the diaresis deadkey because I could never get it to work anyways.
 
Currently, the keyboard is associated with the Russian language; I think you can only have one association. You can use it with the Ukrainian (and presumably, though I didn't test it, the Belarusian) system language, but I don't know whether or not this will affect spellcheck or whatever.

Most keyboards have a little blurb telling you their layout e.g. QWERTY, ЙЦУКЕН, but I don't know how this works because it doesn't seem to be in the .klc file anywhere, so this keyboard doesn't have one.

### Installation

Provided is the source .klc file. The steps for installation are as follows:

0. Install the Windows Keyboard Layout Creator: https://www.microsoft.com/en-us/download/details.aspx?id=102134. You will need .NET 3.5 for this, which is an outdated version that you probably don't have. You could install it through the Visual Studio Installer (I think?), but the easier way to do it this way: https://www.microsoft.com/en-us/download/details.aspx?id=21
1. You won't need to actually use the KLC to install this, but it does need to be on your PATH. If it's not, then `klc-install` will complain and ask you to provide a path for it; either way works.
2. Install [klc-install](https://github.com/TheChilliPL/klc-install), which is a Rust program that automates the process of compiling and installing a keyboard. You will, of course, need to be able to compile Rust, which you can do by following the instructions [here](https://rust-lang.org/tools/install/). Go into the folder and do `cargo build`, or something like that. If you don't want to do this, then go to `klc-install`'s page and follow the manual instructions (skip step 3).
3. Open Powershell with Administrator privileges (this is necessary because to add a keyboard you have to modify the Registry). Do `./klc-install.exe install east_slavic_mnemonic.klc`.
4. Go to language and keyboard settings (**Settings** > **Time and Language** > **Language**), and under **Preferred Languages**, add Russian/Ukrainian/Belarusian (if not already present). Once it's done taking for fucking ever to install (it's incredibly slow for no discernible reason), click on the language, and then click on **Options**. Under **Keyboards**, hit **Add a keyboard**, and you should see somewhere in that list the East Slavic Mnemonic keyboard. If it doesn't show up, try restarting.

### Things I Could Add
- The Belarusian ruble sign (mentioned above).
- `J + Y` typing `И`. This would complete the set between Ukrainian and Russian: `J : I : Y :: Й : И : Ы :: Ї : І : И`. But I didn't think about it until I wrote the README since it's redundant.
- I could try harder to fix the `Є` Alt-combination not working.
- Hookers and blow.
- `J + U` also tying `Ў`. I originally had this, but I removed it because I thought the redundancy unnecessary.
- Symbols from other Cyrillic scripts (Old Church Slavonic? Bulgarian? Serbian? Aleut?); I limited myself to Ukrainian and Belarusian because they're the only Cyrillic scripts besides Russian that I personally have to work with; it'd be an interesting experiment. The diaresis deadkey on the standard Russian Mnemonic keyboard allegedly can type a whole bunch of stuff, but I've never been able to get it to work.
- I could further modify the Russian Mnemonic to make the non-letter keys i.e. `;` align with the regular English keyboard.

### Full Key Combination List

Note that for letters, pressing shift will you get a capital form (e.g. `Ctrl + Alt + W` gives `ў`, and `Shift + Ctrl + Alt + W` gives `Ў`).

| Key Combination (on English Keyboard) | Resultant Characters |
|---------------------------------------|----------------------|
| `J + A` | `Я` |
| `J + E` | `Э` |
| `J + O` | `Ё` |
| `J + U` | `Ю` |
| `J + I` | `І` |
| `J + W` | `Ў` |
| `J + J` | `Ї` |
| `J + Z` | `Є` |
| `S + H` | `Ш` |
| `S + C` | `Щ` |
| `C + H` | `Ч` |
| `C + G` | `Ґ` |
| `Ctrl + Alt + 8` | `₽` |
| `Shift + Ctrl + Alt + 8` | `₴` |
| `Ctrl + Alt + I` | `І` |
| `Ctrl + Alt + J` | `Ї` |
| `Ctrl + Alt + W` | `Ў` |
| `Ctrl + Alt + E` | `Є` (**BROKEN!**) |
| `Ctrl + Alt + G` | `Ґ` |
| `Ctrl + Alt + '` | `’` |
