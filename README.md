# Cuaca

![cuaca](assets/cuaca.png)

Cuaca's idea, structure and design is based off [Wttr.in](script/wttr.in) but written in Rust instead of shell script.
The original script had tables that didn't fit on small screens.

## Installation

### Pre-built binaries (GitHub Releases):

1. Download the archive for your platform from the [Releases](https://github.com/ddCeka/cuaca/releases) page:
   - Linux (`x86_64`): `cuaca-linux-x86_64.tar.gz`
   - Linux (`aarch64`): `cuaca-linux-aarch64.tar.gz`
   - Android / Termux (`aarch64`): `cuaca-android-aarch64.tar.gz`
   - Windows (`x86_64`): `cuaca-windows-x86_64.zip`
   - Windows (`aarch64`): `cuaca-windows-aarch64.zip`

2. Extract the binary and place it in a directory in your `PATH`:
   - **Linux / Android (Termux):**
     ```sh
     tar -xzf cuaca-<platform>.tar.gz
     ```
   - **Windows:**
     Extract `cuaca-windows-<arch>.zip` and add `cuaca.exe` to your `PATH`.

### From source:

> **Prerequisites:** Requires **Rust 1.85.0 or newer** (Rust 2024 edition).
>
> **Termux (Android / Bionic) support:** `cuaca` uses `ureq` with `native-tls` linked against Termux's system OpenSSL (`pkg install rust openssl pkg-config`). If building without system OpenSSL headers, pass `--features vendored-tls`.

1. Clone the repository:

   ```sh
   git clone https://github.com/ddCeka/cuaca.git
   cd cuaca
   ```

2. Build the project using Cargo:
   ```sh
   cargo build --release
   ```

## Usage

```sh
cuaca [OPTIONS]
```

- `-c`, `--city <CITY>`: Override the configured city for a single run (e.g., `cuaca --city "Bangkok, TH"` or `cuaca --city "São Paulo"`).
- `-h`, `--help`: Print usage instructions, the active `cuaca.toml` path, and a summary of configuration options.
- `-V`, `--version`: Print version information.

## Configuration

The application reads its configuration file from your system's standard config directory:

- **Linux / Android (Termux):** `~/.config/cuaca/cuaca.toml`
- **Windows:** `%APPDATA%\cuaca\cuaca.toml`

If the configuration file does not exist, a default one will be created automatically. If an existing configuration file is missing any options, `cuaca` automatically fills in the missing fields with default values and updates the file.

### General Options

- `api_key`: Your OpenWeatherMap API key.
- `city`: The city and optional ISO country code for which to fetch weather data (e.g., `"London, GB"`, `"Singapore, SG"`, or `"Bangkok, TH"`).
- `units`: Units for temperature and wind speed (`"metric"` or `"imperial"`).
- `timeplus`: Extra hours to add on top of the city's detected timezone (default: `0`).
- `timeminus`: Extra hours to subtract from the city's detected timezone (default: `0`).
- `showcityname`: Whether to display the city name (`true` or `false`).
- `showdate`: Whether to display the current date (`true` or `false`).
- `timeformat`: Time format for sunrise and sunset times (`"24"` or `"12"`).
- `use_colors`: Enables or disables custom ANSI hex colors (`true` or `false`).

### Color Options (`[color]`)

When `use_colors = true`, every output element can be customized with a `#RRGGBB` hex color code under the `[color]` section (defaults use an eye-comfort adapted Gotham palette). Invalid hex values fall back to uncolored text.

- `city`: City line color (default: `"#34BFA0"`).
- `temp`: Temperature line color (default: `"#E08256"`).
- `wind`: Wind speed line color (default: `"#34BFA0"`).
- `sunrise`: Sunrise line color (default: `"#E08256"`).
- `sunset`: Sunset line color (default: `"#599CAB"`).
- `date_label`: `"Date: "` label color (default: `"#99D1CE"`).
- `date_value`: Formatted date string color (default: `"#99D1CE"`).
- `clear`: Weather status color when clear (default: `"#D3EBE9"`).
- `clouds`: Weather status color when cloudy (default: `"#A0B9D6"`).
- `rain`: Weather status color when rainy (default: `"#599CAB"`).
- `snow`: Weather status color when snowy (default: `"#B8CCE4"`).
- `thunderstorm`: Weather status color during thunderstorms (default: `"#D9544D"`).
- `other`: Weather status color for other conditions (default: `"#9C9FB8"`).

### Example Configuration

```toml
api_key = "your_api_key"
city = "London, GB"
units = "metric"
timeplus = 0
timeminus = 0
showcityname = true
showdate = true
timeformat = "24"
use_colors = true

[color]
city = "#34BFA0"
temp = "#E08256"
wind = "#34BFA0"
sunrise = "#E08256"
sunset = "#599CAB"
date_label = "#99D1CE"
date_value = "#99D1CE"
clear = "#D3EBE9"
clouds = "#A0B9D6"
rain = "#599CAB"
snow = "#B8CCE4"
thunderstorm = "#D9544D"
other = "#9C9FB8"
```
