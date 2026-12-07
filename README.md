<table border="0">
  <tr>
    <td>
      <!-- VERSION -->v6.05.10<br>
      <!-- DATE -->10-May-2026<br>
      Win & macOS<br>
      <a href="https://landenlabs.com">Home</a>
    </td>
    <td>
      <a href="https://landenlabs.com">
        <img src="screens/landen_labs_300.webp" width="300" alt="LanDen Labs">
      </a>
    </td>
  </tr>
</table>

# llpeak
OSX / Linux / DOS  Image blend/dump/palette/shade program.

[![Build status](https://github.com/landenlabs/llpeak/actions/workflows/build.yml/badge.svg)](https://github.com/landenlabs/llpeak/actions/workflows/build.yml)

llpeak parses a json configuration file and processes recursive directories of images applying different image actions:
* -blend
* -dump
* -shade1 (or -shade2)
* -blur
* -colorlapse
* -montage
* -toGray


This input json file:

<pre>
{
    // Temperature config
    // https://ssds-catalogui-useast1.qa.ssds.weather.com/v2/catalogui/tilepaletter/palettes/temp
    "in-palette" : {
        "transparent" : "0,0,0,0",

        "rain-1" : "99,235,99",       //  1  green
        "rain-2" : "60,198,60",      //  2  green
        "rain-3" : "28,157,52",      //  3  green
        "rain-4" : "14,104,26",      //  4  FColor
        "rain-5" : "0,63,0",         //  5  green

        "rain-6" : "251,235,2",      //  6  yellow
        "rain-7" : "238,109,2",      //  7  orange

        "rain-8" : "210,11,6",       //  8  red
        "rain-9" : "189,8,4",        //  9  red
        "rain-10" : "169,5,3",       // 10  red
        "rain-11" : "148,2,1",       // 11  red
        "rain-12" : "128,0,0",       // 12  red

        // Freeze
        "freeze-1" : "188,165,240",    // purple
        "freeze-3" : "161,137,214",    // purple
        "freeze-6" : "130,104,186",    // purple
        "freeze-9" : "98,70,155",      // purple
        "freeze-12" : "82,53,140",     // purple

        // Mixed
        "mixed-1" : "255,160,207",    // red
        "mixed-3" : "224,120,172",    // red
        "mixed-6" : "192,77,134",     // red
        "mixed-9" : "155,25,90",      // red
        "mixed-12" : "146,13,79",     // red

        // Snow
        "snow-1" : "138,248,255",    // blue
        "snow-3" : "96,181,191",     // blue
        "snow-6" : "40,93,106",      // blue
        "snow-9" : "13,49,64",       // blue
        "snow-12" : "13,49,64",      // blue

        "black" : "0,0,0,255",
        "white" : "255,255,255,255"
    },
    "out-palette" : {
        "transparent" : "0,0,0,0",

        "rain-1" : "99,235,99",       //  1  green
        "rain-2" : "60,198,60",      //  2  green
        "rain-3" : "28,157,52",      //  3  green
        "rain-4" : "14,104,26",      //  4  FColor
        "rain-5" : "0,63,0",         //  5  green

        "rain-6" : "251,235,2",      //  6  yellow
        "rain-7" : "238,109,2",      //  7  orange

        "rain-8" : "210,11,6",       //  8  red
        "rain-9" : "189,8,4",        //  9  red
        "rain-10" : "169,5,3",       // 10  red
        "rain-11" : "148,2,1",       // 11  red
        "rain-12" : "128,0,0",       // 12  red

        // Freeze
        "freeze-1" : "188,165,240",    // purple
        "freeze-3" : "161,137,214",    // purple
        "freeze-6" : "130,104,186",    // purple
        "freeze-9" : "98,70,155",      // purple
        "freeze-12" : "82,53,140",     // purple

        // Mixed
        "mixed-1" : "255,160,207",    // red
        "mixed-3" : "224,120,172",    // red
        "mixed-6" : "192,77,134",     // red
        "mixed-9" : "155,25,90",      // red
        "mixed-12" : "146,13,79",     // red

        // Snow
        "snow-1" : "138,248,255",    // blue
        "snow-3" : "96,181,191",     // blue
        "snow-6" : "40,93,106",      // blue
        "snow-9" : "13,49,64",       // blue
        "snow-12" : "13,49,64",      // blue

        "black" : "0,0,0,0",
        "white" : "1,1,1,0"
    },
    "overlay-palette" : {
        "transparent" : "0,0,0,0",

        "rain-1" : "0,0,0,0",       //  1  green
        "rain-2" : "0,0,0,0",       //  2  green
        "rain-3" : "0,0,0,0",       //  3  green
        "rain-4" : "0,0,0,0",       //  4  FColor
        "rain-5" : "0,0,0,0",       //  5  green

        "rain-6" : "darken1",       //  6  yellow
        "rain-7" : "darken1",       //  7  orange

        "rain-8" : "darken1",       //  8  red
        "rain-9" : "darken1",       //  9  red
        "rain-10" : "darken1",      // 10  red
        "rain-11" : "darken1",      // 11  red
        "rain-12" : "darken1",      // 12  red

        // Freeze
        "freeze-1" : "0,0,0,0",     // purple
        "freeze-2" : "0,0,0,0",     // purple
        "freeze-3" : "0,0,0,0",     // purple
        "freeze-4" : "darken1",     // purple
        "freeze-5" : "darken1",     // purple

        // Mixed
        "mixed-1" : "0,0,0,0",      // red
        "mixed-2" : "0,0,0,0",      // red
        "mixed-3" : "0,0,0,0",      // red
        "mixed-4" : "darken1",      // red
        "mixed-5" : "darken1",      // red

        // Snow
        "snow-1" : "0,0,0,0",       // blue
        "snow-2" : "0,0,0,0",       // blue
        "snow-3" : "0,0,0,0",       // blue
        "snow-4" : "darken1",       // blue
        "snow-5" : "darken1",       // blue

        "black" : "0,0,0,0",
        "white" : "1,1,1,0"
    },
    "overlay-filters" : {
        "darken1" : {
            "rate" : 90,
            "alpha": 100
        },
        "darken2" : {
            "rate" : 80,
            "alpha": 90
        }
    },
    "overlay" : {
        "alpha-multiple" : 99.0,
        "alpha-minimum": 20
    },
    "bottom" : {
        "rgba" : "128,128,128,32"
    }
}
</pre>



Help Banner:
<pre>
llpeak  Dennis Lang v6.05.05 (landenlabs.com) Jan  3 2022

Des: 'Image Manipulation
Use: llpeak [options] directories...   or  files

 Options (only first unique characters required, options can be repeated):

   -blend   ; Sequenced image blend
   -dump    ; Dump image info, palette, create palette legends
   -shade1  ; Apply shade (2+D) look to image (equation #1)
   -shade2  ; Apply shade (2+D) look to image (equation #2)
   -blur    ; Blur (smooth) image
   -colorlapse ; Timelapse color blend
   -montage ; Merge image tiles together
   -toGray  ; Convert 32bit gray to 8bit gray

   -config[=]&lt;config.json&gt;   ; Image palette and manipulation configuration

 Generic commands: (all directories recursively scanned)
   -includefile=&lt;filePattern&gt;
   -excludefile=&lt;filePattern&gt;
   -config &lt;filecfg.json&gt;
   -verbose

 Example:
   llpeak -include=\*.png -exclude=Wind\*png -config radar.json ~/data/
   llpeak -config shade.json ~/datapath1/ ~/datapath2/ foo.png car.jpg
   llpeak -dump foo.png
   llpeak -montage=4x3 -include=\*.png -output=bigImage.png ~/tiles

</pre>

### Install on Windows (signed release)

Download `llpeak-<version>-x64.zip` from the [release](https://github.com/landenlabs/llpeak/releases),
unblock it, extract it, and run `powershell -ExecutionPolicy Bypass -File .\install-msix.ps1`.
`llpeak.exe` and its MSIX package are signed with a self-signed `CN=LanDen Labs` certificate, which
the script trusts with one UAC prompt. The package puts the `llpeak` command on your PATH.
`uninstall-msix.ps1` removes it again. See [how-to-install.md](how-to-install.md);
`scripts\build-dist.ps1` builds the signed zip locally.
